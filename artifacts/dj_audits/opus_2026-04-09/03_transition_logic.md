Now I have a thorough understanding of the codebase. Let me produce the audit report.

---

# DJ Tooling Stack — Technical Audit

**Scope:** `scripts/dj_tools.py`, `scripts/chrome_audio_split.py`, `scripts/djm_router.py`, `scripts/djm900ctl.py`, `scripts/pioneer_midi_monitor.py`, `scripts/djm_autofade.py`, `scripts/djm_blend.py`, `artifacts/dj/house_playlist_index.json`

**Lens:** Transition execution, preset selection, fade behavior, effect timing, state machine mistakes, and failure modes that cause transitions to skip, jump, or feel wrong.

---

## Findings

### F-01: Bass-swap low EQ is held flat for 45% of the transition, then released abruptly

**Severity:** High (audible artifact on every bass-swap transition)

**Evidence:** `dj_tools.py:1738–1745`, `run_bass_swap_transition`. The bass low-gain curve is:
- `progress < 0.45`: held at `incoming_low_start` (default `0.18`)
- `0.45–0.80`: ramps linearly from `0.18` to `0.95`
- `0.80–1.00`: ramps from `0.95` to `1.0`

**Why it fails:** The incoming track's bass is nearly silent for almost half the transition, then jumps from 18% to 95% over 35% of the duration. At a typical 10-second fade this means bass goes from barely audible to nearly full in ~3.5 seconds. Meanwhile the outgoing equal-power crossfade is smoothly decaying the outgoing channel. There is no coordinated handoff — the outgoing bass has already lost significant energy before the incoming bass arrives. The result is a ~1–2 second "bass hole" around 45% progress on every bass-swap. The gain-correction loop (lines 1760–1766) adjusts overall router gain but cannot compensate for frequency-band-specific dips because it measures broadband RMS.

**Recommended fix direction:** Replace the piecewise-linear low-EQ curve with a shape that begins ramping earlier (e.g., starting at 20% progress) and whose inflection point coincides with the outgoing bass falling below a threshold. Alternatively, delay the outgoing EQ fade to match.

---

### F-02: `run_fade` fires two independent `requestAnimationFrame` ramp scripts with no shared clock

**Severity:** High (skewed transitions)

**Evidence:** `dj_tools.py:1617–1620`, `volume_ramp_script` at line 1808. Two separate `cdp.eval()` calls inject independent `requestAnimationFrame` loops into two different browser tabs, each using `performance.now()` relative to their own start time.

**Why it fails:** The two `cdp.eval()` calls are sequential — the second script starts some tens of milliseconds after the first. Each ramp uses its own `start = performance.now()` captured at injection time. This means the "from" tab's volume is already decaying before the "to" tab's ramp has begun. On a 4-second crossfade, a 50ms skew means the outgoing track has already dropped ~1.2% before any incoming signal appears. Additionally, if either tab's main thread is busy (YouTube Music renders are heavy), `requestAnimationFrame` stalls and the two ramps drift further apart. There is no heartbeat, sync token, or shared wall-clock reference between the two tabs.

**Recommended fix direction:** Either (a) use a single orchestration tab with Web Audio API routing both sources, or (b) use an absolute wall-clock reference (e.g., `Date.now()` offset) injected into both scripts simultaneously, or (c) pre-start the "to" ramp at volume 0 before starting the "from" ramp, so both are live when the fade begins.

---

### F-03: `StereoBuffer.read()` silently returns zeros when input starves — no underrun detection

**Severity:** High (silent drops during transitions)

**Evidence:** `djm_blend.py:96–110`. `read()` pre-allocates a zeroed output buffer and fills what it can from the deque. If the input stream hasn't pushed enough chunks, the remainder is silence. There is no counter, callback, or flag for buffer underruns.

**Why it fails:** During a crossfade (`djm_blend.py:192–194` or `djm_autofade.py:200–214`), the output callback requests `frames` samples from both buffers. If either input is late (thread scheduling, USB contention, CoreAudio glitch), the output contains partial silence blended with the other signal. Since equal-power gains are applied (e.g., `gain_a = cos(θ)`), a few hundred zero-filled samples in one channel cause a momentary level dip that is clearly audible as a "hiccup." The system has no way to report or compensate for this.

**Recommended fix direction:** Track an underrun counter in `StereoBuffer`. In the output callback, if an underrun is detected, either hold the last valid frame (sample-and-hold) or interpolate. Log underruns to stderr so the operator knows.

---

### F-04: `djm_autofade.py` tempo estimator averages two tempos after rate-matching, masking a failed match

**Severity:** Medium-High (fade duration computed from wrong BPM)

**Evidence:** `djm_autofade.py:251–254`. After adjusting the incoming track's playback rate, the code re-estimates both tempos and then does `matched_bpm = (tempo_a.bpm + tempo_b.bpm) / 2.0`. The fade duration is then `fade_beats * 60.0 / matched_bpm`.

**Why it fails:** If the rate adjustment didn't fully converge (e.g., the browser rate change hasn't propagated, or the tempo estimator picks up a harmonic), the two BPMs could still differ by 5–10 BPM. Averaging them yields a BPM that matches neither track, producing a fade duration that doesn't align with beat boundaries of either source. The `next_beat_delay` used to start the fade (line 255) comes only from `tempo_a`, so the fade start may not align with track B's beat grid at all. The 4-second sleep on line 250 is arbitrary and may be too short for the browser's rate change to settle.

**Recommended fix direction:** After rate adjustment, verify convergence: re-estimate both tempos and assert the delta is below a threshold (e.g., 2 BPM). If not converged, adjust again or warn. Compute fade duration from the more reliable estimate (higher confidence), not the average.

---

### F-05: `FadeState` in `djm_autofade.py` is a bare dataclass accessed from multiple threads without synchronization

**Severity:** Medium-High (torn reads during fade)

**Evidence:** `djm_autofade.py:123–125`. `FadeState` has `start_time` and `duration` fields. The output callback (line 198–214) reads these fields from the audio thread, while the main thread writes them at line 262–263.

**Why it fails:** Python's GIL provides some protection for simple attribute assignments, but `start_time` and `duration` are written on separate lines. Between lines 262 and 263, the output callback could read `start_time != None` and `duration == 0.0`, which triggers the `gain_a, gain_b = 1.0, 0.0` branch (line 205–206). This means one output block could snap to full-A/zero-B at the exact moment the fade is supposed to start, producing a single-block glitch. At 256 samples / 48kHz this is a ~5ms pop.

**Recommended fix direction:** Use a `threading.Lock` or set both fields atomically (e.g., write a single tuple that the callback destructures). Alternatively, use a `threading.Event` and have the callback poll it.

---

### F-06: `chrome_audio_split.py` crossfade loop calls `cdp.eval()` twice per step, creating timing jitter

**Severity:** Medium (audibly uneven fade)

**Evidence:** `chrome_audio_split.py:700–711`, `command_crossfade`. The loop runs `steps + 1` iterations. Each iteration opens a WebSocket to `page_from`, evaluates JS, closes it, then opens a WebSocket to `page_to`, evaluates JS, closes it, then sleeps `duration / steps`.

**Why it fails:** Each `cdp.eval()` opens a new WebSocket connection, sends a message, waits for the response, and closes. This takes 10–40ms per call (DNS, TCP, WS handshake). Two calls = 20–80ms of variable overhead per step. With 60 steps over 8 seconds, the actual elapsed time is `8s + (60 * ~50ms) = ~11s`, making the fade 37% longer than requested. The jitter between steps also means volume changes are unevenly spaced, audible as a "stepping" artifact.

**Recommended fix direction:** Keep persistent WebSocket connections for both pages across the loop. Or better, inject the entire fade as a single `requestAnimationFrame` loop (as `volume_ramp_script` already does in `dj_tools.py`) instead of driving it from Python.

---

### F-07: `djm_router.py` callback reads and writes `StereoFx` state from both the audio thread and the main thread via `maybe_reload_control()`

**Severity:** Medium (EQ parameter tearing)

**Evidence:** `djm_router.py:272–279`. The `callback` function calls `maybe_reload_control()` which calls `fx.update_params()`. Both `process()` and `update_params()` mutate `self.gain`, `self.low_gain`, etc. The audio callback runs on PortAudio's real-time thread.

**Why it fails:** If a control-file update arrives during a `process()` call, the gain values could change mid-block. For instance, `self.gain` might be the old value for the first half of the block and the new value for the second half, producing a discontinuity (click/pop). The `lfilter` path (lines 160–182) uses `self.low_alpha` and `self.low_zi` — if `update_params` changed alpha mid-computation, the filter state would be inconsistent. Currently `update_params` doesn't update alpha (only gain values), but the architecture makes it easy to introduce this bug.

**Recommended fix direction:** Buffer parameter changes and apply them atomically at block boundaries. A simple approach: have `update_params` write to a staging dict protected by a lock, and have `process()` copy the staged values at the start of each block.

---

### F-08: `djm_router.py` `StereoFx.process()` fallback path (no scipy) applies delay sample-by-sample inside the EQ loop, but the `lfilter` path applies delay on the entire block output — different latency behavior

**Severity:** Medium (inconsistent delay between environments)

**Evidence:** `djm_router.py:154–201`. When `lfilter is not None`, delay is applied via `self._apply_delay(shaped)` on the entire output (line 182). When `lfilter is None`, delay is applied inside the per-sample loop (lines 194–198).

**Why it fails:** Both paths produce the same steady-state delay, but they differ in how the delay interacts with the EQ. In the `lfilter` path, the EQ sees the un-delayed signal and delay is post-EQ. In the fallback path, each sample is EQ'd and then delayed individually. This means the `lfilter` path has the delay *after* the full block of EQ processing, while the fallback path interleaves delay with EQ on a sample-by-sample basis. If the gain parameters change mid-block (see F-07), the fallback path applies the change to delayed samples differently than the `lfilter` path would. More practically: if someone develops on a machine without scipy and tests on one with scipy, the audio behavior differs.

**Recommended fix direction:** Move delay application to a consistent position (always post-EQ, applied to the full block output) in both paths.

---

### F-09: `run_bass_swap_transition` samples RMS via CDP WebSocket round-trips in the real-time control loop

**Severity:** Medium (feedback loop too slow for its gain-correction assumptions)

**Evidence:** `dj_tools.py:1754–1755`. Each step calls `sample_role_rms()` which calls `cdp.eval()` (WebSocket round-trip + `analyze_media_script` which runs for `0.18` seconds). This is done twice per step (once for each role).

**Why it fails:** Each RMS sample takes at minimum `0.18s + ~50ms WebSocket overhead = ~230ms`. Two samples = ~460ms. The step interval is `total_seconds / total_steps` — with defaults of 8 seconds / 20 steps = 400ms per step. The sampling alone takes longer than the step. The `time.sleep(settle)` at line 1752 adds `step_seconds * 0.55 = 220ms`. Total per step: `220ms settle + 460ms sampling + remainder sleep = 680ms+`. This means the actual transition takes `680ms * 20 = ~13.6 seconds` instead of the requested 8 seconds. The gain correction computed from these samples is applied to the *next* step, but by then the crossfade has moved on — the correction is always one step behind.

**Recommended fix direction:** Decouple the gain-correction feedback from the step loop. Run RMS sampling in a parallel thread with a moving average, and let the main loop read the latest value. Or accept the timing overshoot and adjust `total_steps` to account for the overhead.

---

### F-10: `infer_simple_transition_roles` uses volume/muted heuristic that fails for bass-swap initial state

**Severity:** Medium (transition direction reversal)

**Evidence:** `dj_tools.py:1640–1659`. Infers which role is "from" by checking which has higher volume. `run_bass_swap_transition` begins by setting from=1.0 and to=0.0/muted (line 1719–1720). But `infer_simple_transition_roles` is called *before* `run_bass_swap_transition` in the `command_simple_transition` path (line 1662–1666).

**Why it fails:** If the previous transition left both roles at intermediate volumes (e.g., a cancelled or interrupted bass-swap where the "from" role is at 0.3 and the "to" is at 0.7), the inference will pick the wrong direction. The function compares `float(volumes[0])` — but this is the browser-side `element.volume`, which may not reflect the router's EQ gain. A "routed" track at browser volume 0.5 through a router with gain 1.35 is louder than a "direct" track at browser volume 0.8 with no router. The comparison is level-blind to the actual output power.

**Recommended fix direction:** Either always require explicit `--from-role` / `--to-role` for transitions, or incorporate router gain into the comparison (read the control file and multiply).

---

### F-11: `staged_mix_levels` in `chrome_audio_split.py` has a level dip at the 0.65 boundary

**Severity:** Medium (audible dip mid-transition)

**Evidence:** `chrome_audio_split.py:726–740`. At `progress = 0.65`:
- `out_vol = 1.0 - 0.38 * 1.0 = 0.62`
- `in_vol = 0.28 + 0.47 * 1.0 = 0.75`
- Combined power: `sqrt(0.62² + 0.75²) ≈ 0.973`

At `progress = 0.64`:
- `local = (0.64 - 0.25) / 0.40 = 0.975`
- `out_vol = 1.0 - 0.38 * 0.975 = 0.6295`
- `in_vol = 0.28 + 0.47 * 0.975 = 0.7383`
- Combined: `sqrt(0.6295² + 0.7383²) ≈ 0.970`

At `progress = 0.66`:
- `local = (0.66 - 0.65) / 0.35 = 0.0286`
- `out_vol = 0.62 * (1.0 - 0.0286) = 0.602`
- `in_vol = 0.75 + 0.25 * 0.0286 = 0.757`
- Combined: `sqrt(0.602² + 0.757²) ≈ 0.967`

**Why it fails:** The piecewise function transitions between three separate linear segments. At each boundary, the combined power level dips briefly because the derivative of `out_vol` changes slope but `in_vol` doesn't perfectly compensate. This is by design (it's a "staged mix," not equal-power), but the combined level never exceeds 0.97 in the middle — a ~3% dip that is perceptible on high-energy tracks on club monitors.

**Recommended fix direction:** If constant loudness matters, compute the curve as a smooth spline or use a lookup table that has been power-normalized. If the dip is intentional (to feel like a DJ pulling back before committing), document it.

---

### F-12: `volume_ramp_script` "staged" mode has asymmetric timing — "from" holds at 1.0 for 35% while "to" is already at 0.65

**Severity:** Medium (unexpected combined level boost)

**Evidence:** `dj_tools.py:1836–1843`. In "staged" mode:
- `side === 'from'`: holds at 1.0 until 35% progress, then decays linearly
- `side === 'to'`: reaches 0.65 by 20% progress, reaches 1.0 by 55% progress

At 20% progress: `from=1.0, to=0.65`. Combined equal-power equivalent: `sqrt(1.0² + 0.65²) ≈ 1.19`. This is 19% above unity — enough to clip if either source is already near 0dBFS.

**Why it fails:** The staged ramp is designed for "DJ feel" but there is no gain compensation for the overlap period. Between 0% and 35%, both tracks are at high levels simultaneously. If the sources are normalized to -1dBFS (common for YouTube Music), the combined signal exceeds 0dBFS. The browser's audio element clipping behavior is unspecified (Chrome typically hard-clips). This manifests as distortion during the first third of the fade.

**Recommended fix direction:** Apply a normalization factor during the overlap region. Or reduce the "to" side's initial ramp target (e.g., 0.45 instead of 0.65) to keep combined power below 1.0.

---

### F-13: Playlist index BPM data has low-confidence entries that flow into transition scoring

**Severity:** Medium (bad transition recommendations)

**Evidence:** `artifacts/dj/house_playlist_index.json`, record at index 0 (Firework Alesco Remix): `"status": "low-confidence"`, `"match_score": 0.336`, `"bpm": 124`. The `local_scan` reports BPM as `109.09`. Meanwhile `metric_bpm()` at `dj_tools.py:769–790` returns the online BPM *only* if `status == "ok"`, falling through to `local_scan.bpm` for low-confidence entries.

**Why it fails:** For low-confidence records, the local scan BPM (109 BPM from a 2-second analysis) is used. A 2-second window is too short for reliable autocorrelation at dance music tempos — it's likely detecting half-tempo or a harmonic. This propagates into `score_candidate()` and `detect_transition_windows_between()`, causing the system to recommend or reject pairings based on a garbage BPM value. The Firework remix is almost certainly ~124 BPM, not 109.

**Recommended fix direction:** Require a minimum confidence threshold on `local_scan.bpm.confidence`. The current confidence of `1.09` is barely above the "best/second-best ratio" baseline of 1.0. Consider requiring `confidence >= 2.0` before trusting local BPM, and falling back to a manual/estimated value.

---

### F-14: `djm900ctl.py` `play_test_sound` sets macOS system volume to 100% unconditionally

**Severity:** Medium (physical safety / equipment risk)

**Evidence:** `djm900ctl.py:171–173`. Calls `osascript -e "set volume output volume 100"` before playing a test sound.

**Why it fails:** If the macOS audio output is routed to the DJM's USB input (which it is in this setup), and the DJM's USB channels are live on the master output feeding club monitors, this blasts a system sound at maximum volume through the PA. The function is reachable from CLI (`play-test-sound` subcommand) with no confirmation prompt.

**Recommended fix direction:** Remove the volume override, or at minimum prompt for confirmation. The test tone function in `djm_router.py` (line 297) already plays at 0.18 amplitude — use the same approach.

---

### F-15: `ChromeCDP.eval()` opens a new WebSocket per call and has no timeout

**Severity:** Medium (hangs on stale/dead tab)

**Evidence:** `chrome_audio_split.py:74–101`. Every `eval()` call does `create_connection(target.websocket_debugger_url)` and then loops `ws.recv()` with no timeout until a matching response arrives.

**Why it fails:** If a Chrome tab crashes or navigates away, the WebSocket URL becomes stale. `create_connection` may hang on TCP connect, or `ws.recv()` may block forever waiting for a response that will never come. During a live transition (where `run_fade` calls `cdp.eval()` on both tabs), a hung eval blocks the entire transition — the outgoing track's volume has already started dropping via `requestAnimationFrame` but the incoming track never starts its ramp. The result is a fade to silence.

**Recommended fix direction:** Add a `timeout` parameter to `create_connection()` and wrap `ws.recv()` in a timeout loop. Consider reusing connections.

---

### F-16: `RollingCapture` in `djm_autofade.py` can grow unbounded if `push()` rate exceeds expectations

**Severity:** Low-Medium

**Evidence:** `djm_autofade.py:101–119`. The buffer is capped at `max_frames` by truncation in `push()`. However, each `push()` call concatenates a new chunk via `np.concatenate`, which allocates a new array every time.

**Why it fails:** At 48kHz with 256-sample blocks, `push()` is called ~187 times/second per input. Each call allocates a new numpy array. Over the 10-second settle period, this is ~1870 allocations with increasing array sizes. The truncation (`buffer[-self.max_frames:]`) also allocates. This creates GC pressure that can cause audio thread stalls if the GC runs during the output callback (PortAudio callbacks are real-time). While CPython's GIL limits true parallelism, the `_lock` doesn't prevent GC collection from interrupting the audio thread.

**Recommended fix direction:** Use a pre-allocated ring buffer with fixed memory, writing into a circular index rather than concatenating.

---

### F-17: `normalize_bpm_pair` can select a 0.5x or 2x multiplier that distorts the transition recommendation

**Severity:** Low-Medium

**Evidence:** `dj_tools.py:2246–2261`. The function tries multipliers `(0.5, 1.0, 2.0)` for both source and target, selecting the combination with the smallest delta within 70–180 BPM.

**Why it fails:** For a source at 95 BPM and target at 128 BPM: the raw delta is 33. But `95*2 = 190` (out of range), `95*1 = 95` (in range), `128*0.5 = 64` (out of range), `128*1 = 128` (in range). The only valid pair is (95, 128) with delta 33. However, for source=140 BPM and target=95 BPM: `140*0.5=70` (in range), `95*1=95` → delta=25. And `140*1=140`, `95*1=95` → delta=45. The function picks (70, 95) with delta=25, suggesting 140 BPM should be played at half speed. This is musically nonsensical for house/techno. The function doesn't distinguish between "this tempo relationship is mixable" and "halving the track makes it mixable."

**Recommended fix direction:** Add a preference for the `1.0` multiplier. Only allow 0.5x/2x when both sides are clearly in the same tempo family (e.g., 87 BPM as half of 174 BPM drum & bass).

---

## Residual Risks

1. **No abort mechanism for in-flight transitions.** Once `run_bass_swap_transition` or `run_fade` starts, there is no way to cancel. A Ctrl-C will kill the Python process but the browser-side `requestAnimationFrame` ramps continue running. The outgoing track will fade to zero and the incoming track will fade to full regardless of whether the Python side is still orchestrating. There is no "emergency stop" that snaps both tracks to a known state.

2. **PID-file race conditions.** `read_router_pid` / `router_running` / `start_router_process` have a TOCTOU race: the process could die between the check and the SIGTERM, or a new process could claim the same PID. The pidfile is in `/tmp` which is world-writable.

3. **No clock synchronization between DJM hardware routing and browser playback.** The `djm_router.py` audio stream and the browser's `<audio>` element operate on independent clock domains. Over a long session (hours), the browser's audio clock and the DJM's USB audio clock will drift apart. There is no mechanism to detect or correct this drift.

4. **WebSocket CDP protocol is fragile against Chrome updates.** The DOM selectors for YouTube Music (`ytmusic-player-bar`, `tp-yt-paper-icon-button.play-pause-button`, etc.) are internal class names that YouTube can change at any time. A YouTube Music frontend update would silently break track selection, transport controls, and queue locking — likely mid-set.

5. **The entire fade telemetry/gain-correction system assumes stationarity.** The baseline RMS is sampled over 5 × 0.18s windows from the outgoing track. If the outgoing track is in a breakdown or build, the baseline is wrong for the rest of the transition. The correction factor will either under-correct (if the baseline was taken during a quiet section) or over-correct (if during a drop).

6. **No protection against overlapping transitions.** If `run_bass_swap_transition` is called twice in quick succession (e.g., via a script or accidental double-invocation), the second call will start while the first is still running. Both will mutate the same router control file, browser volumes, and role states simultaneously.
