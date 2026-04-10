

# DJ Tooling Stack — Audio Architecture Audit

## Findings

### 1. Race condition: control file read/write is not atomic

**Severity:** High — can cause audible glitches or parameter jumps during live performance

**Evidence:** `dj_tools.py:write_router_control` does `read_text()` then `write_text()` with no locking. `djm_router.py:maybe_reload_control` reads the same file from the PortAudio callback thread (via `json.loads(control_path.read_text())`).

**Why it fails:** `write_router_control` can be called rapidly during `run_bass_swap_transition` (every step). If the router's `maybe_reload_control` reads mid-write, it gets a truncated JSON string, hits the `except` branch, and silently skips the update — meaning one or more bass-swap steps apply to the browser volume but not to the router EQ. The outgoing track drops in volume while the incoming track's low-gain stays stale. On a dance floor, this is a momentary bass dropout.

**Recommended fix direction:** Write to a temp file and `os.rename()` (atomic on the same filesystem), or use `fcntl.flock`.

---

### 2. `maybe_reload_control` called inside the real-time audio callback

**Severity:** High — can cause audio underruns (xruns)

**Evidence:** `djm_router.py:callback` calls `maybe_reload_control()`, which calls `control_path.stat()`, `control_path.read_text()`, and `json.loads()` — all of which do filesystem I/O and heap allocation.

**Why it fails:** PortAudio callbacks run on a real-time audio thread. Any syscall that can block (file stat, file read) or trigger GC (JSON parsing, dict allocation) risks missing the deadline. With `blocksize=1024` at 48kHz, the deadline is ~21ms. A disk flush or spotlight indexing spike can exceed this, producing an audible click/dropout. The 0.5s polling throttle reduces frequency but doesn't eliminate the risk.

**Recommended fix direction:** Poll the control file on a separate thread and communicate parameter changes to the callback via a lock-free mechanism (e.g., a single `threading.Event` + shared dataclass, or `queue.SimpleQueue`).

---

### 3. Blocksize mismatch between `djm_router.py` (1024) and `djm_blend.py`/`djm_autofade.py` (256)

**Severity:** Medium — creates asymmetric latency between the two audio paths

**Evidence:** `djm_router.py` default blocksize is 1024; `djm_blend.py` and `djm_autofade.py` default to 256. When both are active (e.g., direct relay via router + blend for the incoming track), or when the bass-swap transition controls the router while also doing browser-level volume ramps, the two paths have different buffering latencies.

**Why it fails:** At 48kHz, 1024 frames = ~21ms, 256 frames = ~5ms. The routed path is ~16ms behind the direct/blend path. During a crossfade where both paths are audible simultaneously, this time offset causes comb filtering (phasing artifacts). The `--delay-seconds` parameter on the router exists to compensate, but nothing in the orchestration layer (`dj_tools.py`) automatically calculates or applies the correct compensation.

**Recommended fix direction:** Either standardize blocksize across all components, or have the orchestrator compute and pass `--delay-seconds` as `(router_blocksize - blend_blocksize) / samplerate` when both paths are active.

---

### 4. `StereoBuffer` in `djm_blend.py` silently drops audio when the output callback is slower than input

**Severity:** Medium — can cause audio discontinuities during crossfade

**Evidence:** `StereoBuffer.push` drops oldest chunks when `len(self._chunks) > self.max_chunks`. `StereoBuffer.read` returns zero-padded output when the buffer is empty.

**Why it fails:** If the input stream runs slightly faster than the output stream (clock drift between different CoreAudio devices — BlackHole vs DJM USB), the buffer either grows unboundedly (capped by `max_chunks`, causing a hard skip when old data is dropped) or drains to zero (causing silence insertion). There is no drift compensation, sample-rate conversion, or adaptive resampling. Over a 20-second fade, even 1 ppm clock drift accumulates ~1ms of offset, and real USB audio devices can drift 10-50 ppm.

**Recommended fix direction:** Implement adaptive resampling or a feedback-driven buffer level controller that adjusts the effective sample rate to keep the buffer at a target fill level.

---

### 5. `estimate_tempo` in `djm_autofade.py` assumes single-tempo, non-harmonic content

**Severity:** Medium — can trigger incorrect playback rate adjustment or fail to initiate fade

**Evidence:** `estimate_tempo` uses autocorrelation of an onset envelope with a fixed 80–170 BPM range. Confidence is computed as `best_peak / second_best_peak`.

**Why it fails:** (a) Tracks at 140 BPM will have a strong autocorrelation peak at both lag=140 and lag=70 (half-time). The function may lock onto 70 BPM (outside range, filtered) or 140 BPM correctly, but the confidence ratio between the fundamental and its harmonic is typically close to 1.0, making the confidence metric meaningless. (b) If both tracks are at similar BPM, `desired_rate = tempo_a.bpm / tempo_b.bpm ≈ 1.0`, but if one locks onto half-time, the rate becomes ~0.5 or ~2.0, clamped to `1.0 ± max_rate_adjust` (5%), masking the problem entirely — the tracks will be 2x out of sync while the system reports success. (c) The `next_beat_delay` calculation uses the onset envelope phase, which is noisy for electronic music with syncopation.

**Recommended fix direction:** Check for octave errors by testing both `best_lag` and `best_lag*2` (and `best_lag/2`). Use the confidence metric to gate the fade rather than just logging it.

---

### 6. `fade_state` mutation from main thread, read from audio callback without synchronization

**Severity:** Medium — can cause fade timing glitch

**Evidence:** `djm_autofade.py:route_and_fade` sets `fade_state.start_time` and `fade_state.duration` from the main thread. `output_callback` reads them from the PortAudio callback thread. `FadeState` is a plain dataclass with no locking or atomic access.

**Why it fails:** Python's GIL makes individual attribute reads/writes atomic for simple types, so this won't corrupt memory. However, the two assignments (`start_time` then `duration`) are not atomic together. The callback can observe `start_time != None` while `duration` is still `0.0`, hitting the `duration <= 0` branch and outputting `gain_a=1, gain_b=0` for one buffer cycle even though the fade should have started. At 256 frames / 48kHz, this is a 5ms glitch — potentially audible as a brief dropout of the incoming track right at fade start.

**Recommended fix direction:** Set `duration` before `start_time`, or use a single atomic reference swap (e.g., replace the dataclass instance rather than mutating fields).

---

### 7. `start_router_process` SIGTERM-then-sleep race

**Severity:** Medium — can leave orphaned router processes or fail to start new one

**Evidence:** `dj_tools.py:start_router_process` sends `SIGTERM` to an existing router then `time.sleep(0.2)` before spawning the replacement.

**Why it fails:** 200ms may not be enough for the old process to release the PortAudio device. If the old router is blocked in a PortAudio callback or waiting for a USB transfer to the DJM, it may still hold the device when the new router tries to open it, causing the new router to crash with a PortAudio device-busy error. The crash goes to the log file and is never checked — `start_router_process` returns `{"ok": True}` unconditionally based on `Popen` succeeding, not on the router actually starting audio.

**Recommended fix direction:** After spawning the new process, poll its PID (or read its log) to confirm it printed the "Routing..." banner. Use `os.waitpid` with `WNOHANG` or check `/proc/{pid}/status` to detect early exit.

---

### 8. `volume_ramp_script` uses `requestAnimationFrame` — invisible tabs get 0-1 fps

**Severity:** Medium — volume ramp stalls when tab is not focused

**Evidence:** `dj_tools.py:volume_ramp_script` uses `requestAnimationFrame(tick)` for the volume envelope.

**Why it fails:** Chrome throttles `requestAnimationFrame` to ~1 fps (or 0 fps) for background/invisible tabs. During a bass-swap transition, the "from" role's tab may not be focused. The browser-side volume ramp will execute in ~1000 discrete steps over its duration when focused, but only ~N steps (where N = duration_seconds) when backgrounded. This creates a staircase volume curve instead of a smooth fade, potentially audible as volume pumping.

**Recommended fix direction:** Use `setTimeout` with a fixed interval (e.g., 16ms) or a Web Audio API `GainNode` with `linearRampToValueAtTime`, which runs on the audio thread regardless of tab visibility.

---

### 9. `run_bass_swap_transition` measures RMS via CDP round-trip, not from the audio stream

**Severity:** Low-Medium — RMS feedback loop has >100ms latency, making gain correction reactive rather than predictive

**Evidence:** `sample_role_rms` calls `cdp.eval(page, analyze_media_script(...))` — a WebSocket round-trip to Chrome, JS execution, and return. This is used in every step of the bass-swap loop to adjust `router_gain`.

**Why it fails:** The round-trip latency (typically 50-200ms) means the RMS measurement reflects audio state from 2-4 steps ago. The correction factor `baseline_rms / smoothed_combined` is applied to a gain that affects audio arriving now, not the audio that was measured. With 6+ steps and step durations around 200-500ms, this creates a delayed feedback loop that can oscillate — overcorrecting then undercorrecting — causing audible gain pumping.

**Recommended fix direction:** Either measure RMS from the PortAudio stream directly (the `RollingCapture` in `djm_autofade.py` shows this is feasible), or accept the CDP measurement but apply a damping factor to the correction to prevent oscillation.

---

### 10. `command_routed_stop` deletes control file while router may still be reading it

**Severity:** Low — can cause a spurious warning in the router's stderr before it exits

**Evidence:** `command_routed_stop` calls `SIGTERM` then immediately `ROUTER_CONTROL.unlink(missing_ok=True)`. The router's `maybe_reload_control` could be mid-read.

**Why it fails:** Minor — the router is about to exit anyway. But if the signal handler doesn't fire immediately (e.g., blocked in a PortAudio callback), the router may try to read a now-deleted file, print a warning to the log, and then exit. No audio impact, but it pollutes logs and could confuse debugging.

**Recommended fix direction:** Unlink after confirming the process has exited, or just let the router clean up its own control file on shutdown.

---

## Residual Risks

1. **CoreAudio device enumeration is non-deterministic.** `find_device` does a substring match on device names. If two devices share a substring (e.g., "BlackHole 2ch" and "BlackHole 2ch-2"), the first match wins. Device indices can change across reboots or USB reconnections.

2. **No sample rate verification.** The code assumes all devices (BlackHole, DJM) are running at the same sample rate (48kHz). CoreAudio may silently resample if the DJM is set to 44.1kHz in its firmware, introducing an additional ~1ms of latency and potential quality degradation that the system cannot detect.

3. **No watchdog for the background router process.** If the router crashes (PortAudio error, USB disconnect), nothing restarts it or alerts the orchestrator. The `dj_tools.py` commands check PID liveness but only on explicit status queries, not proactively.

4. **`preserve_sPitch = true` combined with rate adjustment.** `djm_autofade.py:set_tab_rate` sets `preservesPitch = true` and adjusts playback rate. Chrome's pitch-preservation algorithm introduces its own latency (typically 20-50ms of lookahead), which is unaccounted for in the beat-alignment calculation. The `next_beat_delay` from tempo estimation does not compensate for this.

5. **Single-threaded CDP communication.** All Chrome DevTools Protocol calls go through a single `ChromeCDP` instance per operation. During `run_bass_swap_transition`, multiple rapid `cdp.eval` calls (volume set, RMS sample, sink reapply) serialize on the WebSocket. Under load, this can cause step timing to drift, making the fade non-uniform.
