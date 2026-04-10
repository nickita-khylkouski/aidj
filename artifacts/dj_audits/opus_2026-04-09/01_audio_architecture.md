I've read enough of the codebase now. Here is the audit report:

---

# DJ Tooling Stack — Technical Audit

## Findings

### F-01: Race condition between `StereoBuffer` producer and consumer across independent stream clocks

**Severity:** High

**Evidence:** `scripts/djm_blend.py:78-110` — `StereoBuffer` is written by an `InputStream` callback and read by an `OutputStream` callback. The two streams are opened independently (`open_stereo_input` at `:113-134`, `sd.OutputStream` at `:205-212`). There is no shared clock reference, no sample-rate conversion, and no adaptive resampling.

**Why it fails:** PortAudio opens separate streams against separate CoreAudio devices (e.g. "BlackHole 2ch" input, "DJM-900nexus" output). Each device has its own crystal oscillator. Over time, the output will consume samples faster or slower than the input produces them. The `StereoBuffer.read()` at `:96-110` returns zero-fill when data is exhausted, causing periodic micro-dropouts; or the buffer silently grows until chunks are dropped by the `max_chunks` cap at `:92-93`, causing audible glitches (an entire `blocksize`-worth of audio deleted at once).

The same pattern is replicated in `scripts/djm_autofade.py:179-196` and `:223-230` with the same structural flaw — three independent streams (two inputs, one output) with no drift compensation.

**Recommended fix direction:** Implement adaptive resampling (e.g., a PLL-style rate adjustment or a small FIFO with fullness-driven rate correction) between the producer and consumer side of `StereoBuffer`. Alternatively, use a single `sd.Stream` (duplex) so both directions share a single clock, though this constrains the topology to the same physical device.

---

### F-02: Audio callback performs blocking I/O and Python-level locking

**Severity:** High

**Evidence:** `scripts/djm_router.py:272-279` — the `callback` function calls `maybe_reload_control()` at `:275`, which calls `control_path.stat()` at `:254` (a syscall), `control_path.read_text()` at `:261` (file I/O), and `json.loads()` at `:261` (parsing). All inside the PortAudio real-time callback.

Similarly, `djm_blend.py:96-110` — `StereoBuffer.read()` acquires a `threading.Lock` at `:99` inside the output callback. `djm_autofade.py:108-119` — `RollingCapture.push()` acquires a lock and does `np.concatenate` (allocation + copy) inside the input callback at `:113`.

**Why it fails:** CoreAudio real-time audio callbacks run on a high-priority thread that must never block. `stat()`, `read_text()`, `json.loads()`, `threading.Lock.acquire()`, and `np.concatenate` (heap allocation) are all blocking operations that can cause priority inversion and buffer underruns. At blocksize=256 / 48 kHz the callback budget is ~5.3 ms. A single page fault from `read_text()` or GC pause from `np.concatenate` will bust this budget, producing audible clicks.

**Recommended fix direction:** Move file polling to a separate thread that writes parameters into a lock-free structure (e.g., an `array.array` shared via `ctypes` or a single-producer/single-consumer ring buffer). Replace `threading.Lock` in `StereoBuffer` with a lock-free ring buffer. Replace `np.concatenate` in `RollingCapture.push()` with a pre-allocated circular buffer.

---

### F-03: Crossfade in `chrome_audio_split.py` runs volume ramps via sequential CDP WebSocket round-trips

**Severity:** High

**Evidence:** `scripts/chrome_audio_split.py:693-723` — `command_crossfade` loops over `steps`, calling `cdp.eval(page_from, ...)` then `cdp.eval(page_to, ...)` sequentially each iteration. Each `cdp.eval` at `:74-101` opens a new WebSocket, sends a message, waits for a response, and closes the WebSocket.

**Why it fails:** Each CDP round-trip involves TCP handshake + WebSocket handshake + JS evaluation + response. At best this is ~10-30 ms per call, and there are 2 calls per step. With the default step count, the actual crossfade timing drifts significantly from the intended `duration / steps` sleep. Worse, the two tabs are updated sequentially, not atomically — the "from" tab volume changes before the "to" tab, creating momentary level asymmetry on every step. During a 50-step crossfade this produces an audible pumping effect.

The same pattern appears in `command_staged_mix` at `:743-768`.

**Recommended fix direction:** Use the `volume_ramp_script` approach already implemented at `dj_tools.py:1808-1858` which runs the ramp inside the browser via `requestAnimationFrame`. Inject both ramp scripts at once rather than stepping from Python. This eliminates round-trip latency from the timing loop entirely.

---

### F-04: `djm_autofade.py` tempo estimation uses stale audio and fires the fade on an inaccurate beat prediction

**Severity:** Medium-High

**Evidence:** `scripts/djm_autofade.py:231-261` — After `settle_seconds` (default 10 s), `estimate_tempo` is called on `capture_a.snapshot()`. Then a playback rate adjustment is applied at `:247`, `time.sleep(4.0)` at `:250`, and tempo is re-estimated. The `next_beat_delay` from `TempoEstimate` (`:97-98`) is computed relative to the end of the snapshot buffer, but by the time `time.sleep(wait_delay)` finishes at `:261`, at least one full sleep-quantization interval has passed. The accumulated error from `time.sleep()` granularity (typically ±1-15 ms on macOS) plus the age of the snapshot data means the fade start at `:262` lands anywhere within a ~50-100 ms window relative to the actual beat.

Additionally, after adjusting the playback rate of the incoming tab at `:247`, the 4-second sleep at `:250` is a fixed value, but the rate adjustment changes how quickly the audio evolves — the re-estimation at `:251-252` feeds on audio that is partially at the old rate and partially at the new rate, corrupting the autocorrelation.

**Why it fails:** For beat-aligned fades in a DJ context, 50-100 ms of beat-phase error is audible. The corrupted re-estimation can produce a wrong BPM estimate, leading to a fade duration that doesn't align with musical phrases.

**Recommended fix direction:** Use a real-time onset detector in the audio callback to trigger the fade on an actual beat transient rather than a predicted one. If prediction is kept, account for the sleep budget and snapshot staleness in the `next_beat_delay` calculation.

---

### F-05: `StereoFx` has two divergent processing paths with different filter behavior

**Severity:** Medium

**Evidence:** `scripts/djm_router.py:154-201` — `StereoFx.process()` has three code paths: (1) flat EQ bypass at `:155-157`, (2) `scipy.signal.lfilter` path at `:159-182`, (3) manual sample-by-sample fallback at `:184-201`. The `lfilter` path maintains `self.low_zi` / `self.high_lp_zi` filter state via `lfilter(..., zi=...)`, while the fallback path uses `self.low_state` / `self.high_lp_state` (simple one-pole IIR state). The `lfilter` path also updates `self.low_state` at `:177` and `self.high_lp_state` at `:178`, but these are never read by the `lfilter` path — they're only used by the fallback path.

**Why it fails:** If `scipy` is available at startup but then somehow the `lfilter` reference is invalidated, or if a future refactor switches between paths, the filter state vectors are not interchangeable. The `zi` arrays have shape `(1, 2)` while `low_state`/`high_lp_state` are shape `(2,)`. More practically, the fallback path applies delay sample-by-sample at `:194-198` while the `lfilter` path applies delay as a block via `_apply_delay()` at `:182`. If the fallback path is active, the delay interleaves with per-sample EQ, while the `lfilter` path applies EQ-then-delay. This produces audibly different phase relationships between the EQ bands and the delayed output.

**Recommended fix direction:** Consolidate to a single processing path. If `scipy` is optional, make the fallback match the `lfilter` path exactly (block EQ, then block delay). Consider removing the sample-by-sample fallback entirely since `scipy` is already a hard dependency of `djm_autofade.py`.

---

### F-06: `set_sink_script` uses fragile string replacement on generated JavaScript

**Severity:** Medium

**Evidence:** `scripts/chrome_audio_split.py:222-235` — `set_sink_script` calls `persistent_audio_control_script(sink_label=label)` and then does `.replace("return {", ..., 1)` on the resulting JavaScript string.

**Why it fails:** This assumes the first occurrence of `"return {"` in the generated JS is the one at the end of the function that returns the result object. If `persistent_audio_control_script` is ever refactored to include an early return, a `return {` in a conditional path, or even a comment containing `return {`, the replacement will target the wrong location, injecting code into the wrong scope. The replacement also concatenates unescaped strings into JavaScript, though `window.__codexDesiredSink` is constructed from `window.__codexAudioControlState` state which is already set.

**Recommended fix direction:** Use a sentinel placeholder in the script template (e.g., `/* __INJECT_SINK_HOOK__ */`) and replace that instead. Better: refactor `persistent_audio_control_script` to accept a post-apply hook as a parameter.

---

### F-07: `write_router_control` and `read_router_control` are not atomic — control file TOCTOU race

**Severity:** Medium

**Evidence:** `scripts/dj_tools.py:1861-1895` — `write_router_control` reads the existing file at `:1871`, modifies the dict in memory at `:1875-1882`, and writes back at `:1883`. `read_router_control` at `:1886-1895` reads the file independently. The `maybe_reload_control` in `djm_router.py:245-270` polls the file from the audio callback thread.

**Why it fails:** If `bass_swap_transition` (`:1697`) calls `write_router_control` rapidly (it does — multiple calls per fade step at `:1721`, `:1748`, `:1766`, `:1789`), a concurrent `read_router_control` or `maybe_reload_control` can see a partially-written JSON file. `Path.write_text()` is not atomic on macOS — it truncates and writes, creating a window where the file is empty or truncated. The audio callback's `json.loads()` at `:261` will raise an exception, which is caught, but it means the parameter update is silently dropped for that cycle.

**Recommended fix direction:** Write to a temporary file and `os.rename()` atomically into place. Or use a named pipe / shared memory segment instead of a filesystem control file.

---

### F-08: `play_test_sound` in `djm900ctl.py` silently overrides system volume to 100%

**Severity:** Medium

**Evidence:** `scripts/djm900ctl.py:171-173` — `subprocess.run(["osascript", "-e", "set volume output volume 100"], check=True)` before playing a test sound.

**Why it fails:** This sets the macOS system output volume to maximum regardless of the user's current setting. If the user's audio output is routed to studio monitors or headphones, this produces an unexpected full-volume blast. The function is called by the `play-test-sound` CLI subcommand — a user testing their setup will get max volume with no warning and no way to restore the previous level.

**Recommended fix direction:** Remove the volume override, or save/restore the previous volume level. At minimum, warn the user in the `--help` text.

---

### F-09: `bass_swap_transition` feedback loop samples RMS through CDP round-trips

**Severity:** Medium

**Evidence:** `scripts/dj_tools.py:1754-1755` — Inside the bass-swap loop, `sample_role_rms` is called twice per step. Each call at `:2020-2028` opens a CDP connection, evaluates `analyze_media_script(seconds=0.18)`, waits 180 ms for the analysis to complete in the browser, and returns. The correction factor computed at `:1761` is applied at `:1766`.

**Why it fails:** The RMS measurement has ~200+ ms latency (180 ms capture + CDP round-trip). The correction is applied to the router gain which affects the next step. With `total_steps` defaulting to reasonable values and `step_seconds` being a fraction of `total_seconds`, the feedback loop has at least one full step of delay. This is a classic control-system instability risk: high-latency feedback with proportional correction can oscillate, causing the gain to pump up and down rather than smoothly tracking the target. The `combined_history` median filter (5 samples) mitigates this but doesn't eliminate it.

**Recommended fix direction:** Either sample at a much higher rate using the audio callback path (not CDP), or use the RMS measurements purely for telemetry/logging and pre-compute the gain curve from the equal-power crossfade shape.

---

### F-10: Asymmetric latency between "direct" and "routed" paths creates phase offset during transitions

**Severity:** Medium

**Evidence:** The "direct" role sends Chrome audio to `DIRECT_LABEL` ("DJM-900nexus") or through a relay via `DIRECT_RELAY_LABEL` ("BlackHole 16ch") into `djm_router.py`. The "routed" role sends Chrome audio to `ROUTED_LABEL` ("BlackHole 2ch") through a separate `djm_router.py` instance. The router adds configurable delay (`:104-110`), blocksize-dependent buffering latency, and a StereoFx processing pipeline. The direct path (when no relay is active) has zero additional processing latency — audio goes straight from Chrome's `setSinkId` to the DJM USB driver.

During a bass-swap or crossfade transition between roles (`run_bass_swap_transition` at `:1697`, `run_fade` at `:1602`), both paths are audible simultaneously. If the relay is not active for the direct role, the direct path has ~0 ms additional latency while the routed path has `blocksize/samplerate` + processing time (at default blocksize=1024/48000 = ~21 ms per buffer, plus double-buffering = ~42 ms).

**Why it fails:** A 42 ms phase offset between two instances of related musical content produces comb filtering and perceived "flamming" on transients. This is particularly destructive during a bass swap where both bass frequencies overlap.

**Recommended fix direction:** Always run the direct role through its relay (`direct-relay-start`) during transitions so both paths have symmetric latency. Or inject a compensating delay into the direct path equal to the measured routed-path latency.

---

### F-11: WebSocket connections in `ChromeCDP.eval` are never reused and have no timeout

**Severity:** Low-Medium

**Evidence:** `scripts/chrome_audio_split.py:74-101` — Every `eval()` call creates a new `create_connection(target.websocket_debugger_url)` and enters `while True: message = json.loads(ws.recv())`. There is no timeout on `ws.recv()`, no connection pooling, and no retry logic.

**Why it fails:** If Chrome's DevTools protocol stalls (common during GC pauses or heavy tab rendering), `ws.recv()` blocks indefinitely, hanging the entire Python process — including any active audio callbacks that depend on control updates. During a live transition, this hangs the fade mid-progress. The constant WebSocket open/close churn also adds ~5-15 ms overhead per call, which compounds in loops like the crossfade stepper.

**Recommended fix direction:** Implement a persistent WebSocket connection per target with a configurable recv timeout. Reuse connections across calls. Add a timeout to `ws.recv()` and raise on expiry.

---

### F-12: `StereoBuffer` chunk drop discards audio discontinuously

**Severity:** Low-Medium

**Evidence:** `scripts/djm_blend.py:91-94` — When the deque exceeds `max_chunks`, entire chunks are `popleft()`'d and `_offset` is reset to 0.

**Why it fails:** This doesn't just skip ahead smoothly — it causes an instantaneous time-jump in the audio. If the consumer is slow (e.g., because the output device momentarily stalled), the next `read()` call will get audio from a later point in time with no crossfade or overlap. This produces a hard discontinuity (pop/click) rather than a gradual skip.

**Recommended fix direction:** When the buffer overflows, discard from the head but apply a short crossfade ramp on the boundary to avoid a discontinuity.

---

### F-13: `house_playlist_index.json` BPM data is unreliable — local and online BPM sources frequently disagree

**Severity:** Low

**Evidence:** `artifacts/dj/house_playlist_index.json` — Record 0 has online BPM of 124 but local_scan BPM of 109.09. The `metric_bpm` function at `dj_tools.py:769-790` prefers `online` BPM when `status == "ok"`, falls back to `local_scan`, then to `structure_analysis`. Record 0's online status is `"low-confidence"` (match_score=0.336), so `metric_bpm` will fall through to `local_scan` which gives 109 — a 15 BPM discrepancy from the likely-correct 124 BPM.

**Why it fails:** The transition recommendation engine (`score_candidate` at `:1500`) and bass-swap alignment (`detect_transition_windows_between` at `:1202`) both depend on `metric_bpm` returning a correct value. A 15 BPM error means the system will reject valid transition candidates and approve bad ones. The BPM normalization at `:2246-2261` tries half/double correction, but 109 doesn't halve or double into 124's neighborhood.

**Recommended fix direction:** Add a consistency check: if online and local BPM estimates disagree by more than a threshold and neither has high confidence, flag the record for manual review or use `structure_analysis` BPM as the tiebreaker.

---

## Residual Risks

1. **CoreAudio device enumeration instability.** `find_device()` uses substring matching on device names (`djm_router.py:51-60`, `djm_blend.py:45-54`). If macOS assigns a suffix (e.g., "DJM-900nexus (2)") after a USB replug, all routing silently breaks. There is no retry or re-enumeration after initial setup.

2. **No graceful degradation on USB disconnect.** `djm900ctl.py` talks to the DJM over USB vendor control transfers. If the DJM is unplugged mid-session, the `usb.core.USBError` is caught at the CLI level (`:233-235`) but there is no mechanism for `djm_router.py` or `djm_blend.py` to detect that the output device disappeared. PortAudio may deliver silent errors via the `status` parameter that are logged but not acted upon.

3. **Chrome DevTools port is unauthenticated.** All CDP communication goes to `http://127.0.0.1:9333` with no auth. Any local process can inject JavaScript into the browser tabs, modify audio routing, or exfiltrate page content. This is standard for Chrome debugging but worth noting for a production DJ rig.

4. **`SIGHUP` is ignored globally.** Multiple scripts call `signal.signal(signal.SIGHUP, signal.SIG_IGN)` to survive shell exit. This means the processes cannot be cleanly terminated via `SIGHUP` from a process manager — only `SIGTERM` or `SIGKILL` work. The PID file cleanup in `command_routed_stop` relies on the process honoring `SIGTERM`, which it will (Python default), but any custom signal handlers would need to account for this.

5. **The crossfade feedback telemetry graph generation can fail silently.** `save_transition_graph` at `dj_tools.py:1930-2017` tries to import matplotlib, and on failure shells out to a subprocess running an inline Python script. Both failure modes are silently swallowed, so the user may never know telemetry was lost.

6. **No sample-rate negotiation.** All scripts hardcode or default to 48000 Hz. If the DJM is configured for 96 kHz in its utility, or BlackHole is at 44100, the `sd.Stream` call will either resample silently (introducing latency and artifacts) or fail at open time. There is no detection or warning.
