I now have a comprehensive understanding of all the files. Let me produce the audit report.

---

# Technical Audit: DJ Tooling Stack — Pioneer DJM/CDJ Integration Lens

## Findings

### F-01: Race condition in `djm_router.py` audio callback reading control file via filesystem polling

**Severity:** High

**Evidence:** `djm_router.py:272-279` — the `callback()` function invoked by PortAudio calls `maybe_reload_control()`, which reads and parses a JSON file from disk (`control_path.read_text()` at line 261). This happens inside the PortAudio audio callback, which runs on a real-time audio thread.

**Why it fails:** PortAudio callbacks must complete within the audio buffer deadline (blocksize/samplerate — at defaults that's ~21ms). `Path.stat()` and `Path.read_text()` perform syscalls that may block on filesystem I/O, especially if the NVMe is under load or the file is being written to concurrently. On macOS, the PortAudio callback runs on a high-priority CoreAudio I/O thread; any blocking stall causes an output underrun, producing an audible click/pop during a live set. The `time.monotonic()` guard (0.5s debounce at line 249-251) limits frequency but does not prevent the blocking call itself from stalling the callback when it fires.

Additionally, `write_router_control()` in `dj_tools.py:1861-1883` performs a non-atomic read-modify-write (`read_text()` then `write_text()`). If the audio callback reads the file mid-write, it will see a truncated or empty JSON string, triggering the `except Exception` at line 262 and silently skipping the parameter update — or, depending on OS write ordering, returning stale bytes.

**Recommended fix direction:** Move parameter updates to a thread-safe shared structure (e.g., a `threading.Lock`-guarded dataclass or `multiprocessing.Value`). Poll the control file in the main sleep loop (line 291-293) and push new values to the shared structure. Keep all I/O out of the audio callback.

---

### F-02: `StereoBuffer` in `djm_blend.py` silently drops audio when overrun, causing sync drift

**Severity:** High

**Evidence:** `djm_blend.py:86-94` — `StereoBuffer.push()` drops oldest chunks when `len(self._chunks) > self.max_chunks` and resets `self._offset = 0` (line 94). `StereoBuffer.read()` at line 96 returns zero-filled audio when the buffer is empty.

**Why it fails:** If the input stream produces chunks faster than the output stream consumes them (e.g., because samplerate mismatch, scheduling jitter, or one stream temporarily stalls), old chunks are silently dropped. This means the output hears a discontinuity — a skip in the audio — with no notification. Worse, the `djm_autofade.py` tempo estimation (`RollingCapture`) and the crossfade envelope both assume continuous audio; dropped chunks cause the fade envelope's `time.monotonic()`-based progress to diverge from the actual audio position, so the fade completes at the wrong musical moment.

The `read()` method also returns silence when the buffer underruns (line 97), with no status callback, so the output stream appears healthy while emitting dead air.

**Recommended fix direction:** Track cumulative frame count on both push and read sides. Log overruns and underruns. Consider a ring buffer with a fixed latency offset instead of an unbounded deque that silently drops.

---

### F-03: `djm900ctl.py` sends USB control transfers without claiming the interface, relying on implicit kernel detach

**Severity:** High

**Evidence:** `djm900ctl.py:116-119` — `get_device()` calls `usb.core.find()` and returns the device directly. All subsequent `ctrl_transfer` calls (lines 124-131, 139, 152) operate on the device without calling `dev.set_configuration()`, `dev.detach_kernel_driver()`, or `usb.util.claim_interface()`.

**Why it fails:** On macOS, the Pioneer DJM-900NXS kernel extension (`com.pioneer.driver.PioneerUSBDJM900nexus`) claims the interface at enumeration time. `pyusb` on macOS uses `libusb`, which cannot send vendor control transfers to an interface claimed by a kernel driver unless the kernel driver is explicitly detached first. This means `ctrl_transfer` will raise `USBError: [Errno 13] Access denied` or `USBError: Resource busy` on any macOS system where the official Pioneer driver is loaded — which is the typical production DJ setup.

Additionally, the DJM-900NXS Setting Utility sends specific `SET_CONFIGURATION` and `CLAIM_INTERFACE` sequences before control transfers. Omitting these means the device may not be in the expected USB state, and the `wValue`/`wIndex` encodings at lines 137, 150 may hit the wrong endpoint.

**Recommended fix direction:** Add `dev.detach_kernel_driver(interface)` (wrapped in a try/except for Linux where it may not be needed), call `dev.set_configuration()`, and `usb.util.claim_interface()`. Document that the official Pioneer driver must be unloaded for this script to work, or switch to the HID approach if available.

---

### F-04: `djm900ctl.py` `play_test_sound()` sets macOS system volume to 100% unconditionally

**Severity:** Medium (potential hearing damage / speaker damage)

**Evidence:** `djm900ctl.py:171-173` — `subprocess.run(["osascript", "-e", "set volume output volume 100"])` followed by `afplay`.

**Why it fails:** This is a utility for a DJM setup. If the current macOS audio output is routed to studio monitors, PA system, or headphones (not the DJM), this command blasts system audio at full volume with no warning and no restoration of the prior level. In a DJ booth with powered monitors on the main output, this can cause a sudden full-volume burst. The function doesn't check what the current output device is, doesn't save/restore the prior volume, and doesn't limit itself to the DJM output.

**Recommended fix direction:** Save the current volume before changing it, restore it after playback, or at minimum constrain the output to the DJM device rather than the system default.

---

### F-05: `djm_autofade.py` tempo estimator produces unreliable BPM from autocorrelation, leading to wrong fade timing

**Severity:** Medium

**Evidence:** `djm_autofade.py:53-98` — `estimate_tempo()` uses a simple onset-envelope autocorrelation over 24 seconds of captured audio. The confidence metric at line 78 is `corr[best_index] / max(second, 1e-9)` — ratio of best to second-best peak.

**Why it fails:** Autocorrelation over onset envelopes is highly susceptible to octave errors (detecting half or double the true BPM). For a 128 BPM track, the autocorrelation will show strong peaks at both lag=93.75 (128 BPM) and lag=187.5 (64 BPM). The confidence metric only measures peak dominance, not octave correctness. The 80-170 BPM range at line 58-59 filters some octave errors but not all — a 130 BPM track has a strong subharmonic at 65 BPM (outside range, OK) but also at 97.5 BPM (3/4 harmonic, inside range).

The `next_beat_delay` calculation at lines 92-97 compounds the problem: if BPM is wrong by even 5%, the predicted beat alignment drifts noticeably over a 16-beat phrase, causing the fade to start off-beat.

The function also computes `desired_rate = tempo_a.bpm / tempo_b.bpm` at line 244 and applies it as a Chrome `playbackRate` adjustment. An octave error would set the playback rate to ~0.5x or ~2.0x, drastically altering the incoming track.

**Recommended fix direction:** Add octave disambiguation by checking harmonics of the best lag. Cross-reference with the `metric_bpm()` from the playlist index when available. Clamp `desired_rate` more aggressively (the current `max_rate_adjust=0.05` at line 243-245 helps, but only if the estimation error is small).

---

### F-06: `chrome_audio_split.py` CDP WebSocket connection is never reused and has no timeout

**Severity:** Medium

**Evidence:** `chrome_audio_split.py:74-101` — `ChromeCDP.eval()` creates a new WebSocket connection per call via `create_connection(target.websocket_debugger_url)`, sends one message, then loops on `ws.recv()` until it gets the matching response.

**Why it fails:** During a live transition, `dj_tools.py` makes dozens of sequential CDP calls (e.g., `run_bass_swap_transition` at line 1697 calls `set_role_volume`, `write_router_control`, `sample_role_rms` in a tight loop). Each opens a new TCP+WebSocket connection. WebSocket establishment latency (~5-15ms each on localhost) accumulates to hundreds of milliseconds of overhead during a time-critical transition.

More critically, the `while True: ws.recv()` loop at line 92 has no timeout. If Chrome hangs (tab crash, GPU process stall, debugger protocol desync), this blocks forever, stalling the entire transition mid-fade — leaving audio in a partial crossfade state with no recovery.

**Recommended fix direction:** Reuse a single WebSocket per target (connection pooling). Add a recv timeout (e.g., 5 seconds) so failed evaluations raise instead of hanging. Consider using the CDP session-based approach instead of per-call WebSocket creation.

---

### F-07: `djm_router.py` `StereoFx` filter state is incorrect for stereo when using `lfilter` path

**Severity:** Medium

**Evidence:** `djm_router.py:101-102` — `self.low_zi` and `self.high_lp_zi` are initialized as `np.zeros((1, 2), dtype=np.float32)`. At lines 161-174, these are passed to `scipy.signal.lfilter()` as the `zi` parameter.

**Why it fails:** `lfilter` with a 1st-order filter (`[alpha], [1, -pole]`) expects `zi` to have shape `(max(len(a), len(b)) - 1, ncols)` = `(1, 2)` for stereo input. This happens to match the initialization. However, lines 177-178 then do `self.low_state = low[-1].copy()` and `self.high_lp_state = high_lp[-1].copy()`, storing the last *output sample* (shape `(2,)`) — but these `low_state`/`high_lp_state` values are only used in the fallback sample-by-sample path (line 187-200), not in the `lfilter` path. So the `lfilter` path and fallback path maintain divergent filter states. If `scipy` is unloaded or becomes unavailable mid-session (unlikely but possible with dynamic imports), switching from the `lfilter` path to the fallback path produces a filter discontinuity — an audible pop.

**Recommended fix direction:** Keep a single authoritative filter state. Either always use `lfilter` with `zi`/`zo`, or always use the manual path. Remove the dead state synchronization code.

---

### F-08: `dj_tools.py` `write_router_control()` is not atomic — concurrent writers corrupt the control file

**Severity:** Medium

**Evidence:** `dj_tools.py:1861-1883` — reads the existing file, merges keys, writes the full file back. The bass-swap transition at lines 1732-1785 calls `write_router_control()` twice per loop iteration (lines 1748 and 1766), and `sample_role_rms()` at line 1754 triggers CDP calls that take variable time.

**Why it fails:** If two `dj_tools.py` processes run concurrently (e.g., one running a transition, another adjusting EQ via `routed-set-fx`), both will read-modify-write the same `/tmp/dj_tools_routed_control.json`. The second writer overwrites the first writer's changes. Since the router process polls this file every 0.5 seconds (F-01), the overwritten values take effect briefly before being clobbered — causing audible gain jumps during a transition.

Even within a single process, the non-atomic write means the `djm_router.py` callback can read a partially-written file (e.g., `{"gain": 1.` — truncated JSON).

**Recommended fix direction:** Write to a temporary file and `os.rename()` atomically (atomic on POSIX for same-filesystem). Or use `fcntl.flock()` for cooperative locking.

---

### F-09: `djm_autofade.py` uses `time.monotonic()` for fade envelope in output callback, but audio time and wall time diverge

**Severity:** Medium

**Evidence:** `djm_autofade.py:198-214` — `output_callback` computes fade progress as `(now - fade_state.start_time) / fade_state.duration` using `time.monotonic()`. The fade envelope is then applied as gain multipliers on the output audio.

**Why it fails:** `time.monotonic()` measures wall-clock time, but the audio callback fires at intervals determined by the audio hardware clock. If the audio device clock drifts relative to the system clock (common with USB audio interfaces — the DJM-900NXS uses its own crystal oscillator for USB audio), the fade envelope's temporal progression doesn't match the actual audio sample count. Over a 20-second fade, even 50ppm clock drift produces ~1ms of envelope misalignment per second, meaning the fade ends ~20ms early or late in audio time. For beat-aligned fades, this shifts the final crossover point off the beat grid.

**Recommended fix direction:** Track fade progress using cumulative sample count (frames processed) rather than wall clock. The callback receives `frames` — accumulate it and divide by samplerate.

---

### F-10: `pioneer_midi_monitor.py` `resolve_port()` silently falls back to the first available MIDI port

**Severity:** Low

**Evidence:** `pioneer_midi_monitor.py:31-40` — if no `--port` is specified and no port name contains "Pioneer", "CDJ", or "DJM", the function returns `inputs[0]` — the first enumerated MIDI port.

**Why it fails:** On a typical DJ setup, MIDI ports include virtual ports (IAC Driver), control surfaces, and other devices. Monitoring a random non-Pioneer MIDI port produces confusing output and wastes time during reverse-engineering sessions. The silent fallback gives no indication that no Pioneer device was found.

**Recommended fix direction:** Print a warning when falling back to a non-Pioneer port, or require explicit `--port` when no Pioneer device is detected.

---

### F-11: `dj_tools.py` `start_router_process()` sends SIGTERM to old process but doesn't wait for it to die before starting the new one

**Severity:** Medium

**Evidence:** `dj_tools.py:2065-2068` — kills the old router PID with SIGTERM, sleeps 200ms, then starts a new router process without confirming the old one released the audio device.

**Why it fails:** The old `djm_router.py` process holds an exclusive PortAudio stream on the DJM output device. SIGTERM triggers Python's signal handler, which must unwind the `sd.Stream` context manager. If the old process doesn't fully release the device within 200ms (plausible under CPU load or if the callback is blocked), the new process's `sd.Stream()` open call will either fail with `PortAudioError: Device unavailable` or open a second stream that conflicts with the first, producing garbled output on the DJM channels.

**Recommended fix direction:** After SIGTERM, poll `os.kill(pid, 0)` in a loop with a timeout (e.g., 2 seconds) before starting the replacement. If the old process doesn't die, escalate to SIGKILL.

---

### F-12: `djm900ctl.py` `read_input_switches()` assumes exactly 5 bytes and 4 channels from the USB response

**Severity:** Low

**Evidence:** `djm900ctl.py:122-131` — requests 5 bytes, then `print_status()` at line 158 iterates `raw[1:]` assuming bytes 1-4 correspond to CH1-CH4.

**Why it fails:** The DJM-900NXS2 (a newer revision) returns a different byte layout for the same vendor request. If this script is used against a NXS2 (same vendor ID `0x08E4`, different product ID), the channel mapping will be wrong — CH1's switch will be reported as CH2's value, etc. Even on the NXS1, firmware updates could change the response length. The product ID check at line 20 (`0x0158`) helps but won't catch a user who modifies the constant for a different model.

**Recommended fix direction:** Validate response length before parsing. Add a note documenting the exact firmware version this was reverse-engineered against. Consider querying the USB device descriptor string to confirm the exact model.

---

### F-13: `dj_tools.py` `sample_role_rms()` makes synchronous CDP calls mid-transition, adding uncontrolled latency to the fade loop

**Severity:** Medium

**Evidence:** `dj_tools.py:2020-2028` — called inside `run_bass_swap_transition()` at lines 1754-1755, once per step, for both roles. Each call goes through `role_page_and_status()` (which calls `resolve_roles()` → `select_music_pages()` → multiple CDP eval calls), then runs `analyze_media_script()` which itself takes `seconds` (0.18s) of real time in the browser.

**Why it fails:** Each step of the bass-swap transition is supposed to take `step_seconds` (typically ~0.3-0.6s). But `sample_role_rms()` alone takes ~0.18s of sampling + ~0.15s of CDP overhead per call, and it's called twice per step. That's ~0.66s of measurement overhead *per step*, nearly doubling the transition duration. The fade envelope runs on wall-clock time via `set_role_volume()`, so the actual perceived transition is twice as slow as `--seconds` specifies. This makes the transition sound sluggish and the gain compensation feedback loop too slow to respond to energy changes.

**Recommended fix direction:** Either sample one role per step (alternating), reduce the sampling window, or run the sampling in a background thread that feeds values to the fade loop.

---

### F-14: `djm_blend.py` and `djm_router.py` duplicate `DeviceInfo`, `iter_devices()`, `find_device()`, `parse_pair()` — behavioral divergence risk

**Severity:** Low

**Evidence:** `djm_blend.py:23-69` and `djm_router.py:29-77` contain identical class/function definitions. `djm_autofade.py:23` imports from `djm_blend.py`.

**Why it fails:** If a bug fix is applied to one copy and not the other (e.g., fixing the substring device match to handle multiple matches), the two routing scripts will behave differently. The `TARGET_DEVICE` constant is `"DJM-900nexus"` in both, but `djm_router.py` defines it at line 24 while `djm_blend.py` at line 20 — a rename in one file but not the other would silently break the import chain.

**Recommended fix direction:** Extract shared device utilities into a common module imported by all three scripts.

---

### F-15: `chrome_audio_split.py` `set_sink_script()` uses fragile string replacement on generated JavaScript

**Severity:** Low

**Evidence:** `chrome_audio_split.py:222-235` — `set_sink_script()` generates the sink-routing script by calling `persistent_audio_control_script()` and then using `.replace("return {", ..., 1)` to inject additional JavaScript before the first `return {`.

**Why it fails:** The `persistent_audio_control_script()` template contains multiple `return {` patterns (e.g., the error return at line 151: `return { ok: false, error: 'device-not-found'...`). The `.replace(..., 1)` targets only the first occurrence, but if the template is refactored so the error return appears before the success return, the injected code would execute on the error path instead of the success path, causing `window.__codexDesiredSink` to be set even when the device wasn't found.

**Recommended fix direction:** Use a dedicated insertion marker in the template string (e.g., `/* __SINK_HOOK__ */`) instead of matching on JavaScript syntax.

---

## Residual Risks

1. **USB device hotplug during operation**: None of the scripts handle USB disconnect/reconnect of the DJM-900NXS. If the USB cable is briefly disconnected (common on DJ booth cable runs), `djm_router.py` will crash with a PortAudio error, `djm900ctl.py` will get `USBError`, and there's no automatic recovery or reconnection logic. In a live set, this means manual restart.

2. **Chrome CDP port assumption**: All scripts hardcode port 9333. If Chrome's remote debugging port changes (due to another Chrome instance claiming it, or a Chrome update changing defaults), the entire toolchain silently fails to connect. There's no Chrome process health check.

3. **macOS audio permission model**: `sounddevice` (PortAudio) requires microphone permissions on macOS for input streams. If the app's TCC permission is revoked or not granted, `sd.InputStream` will silently receive zero samples rather than raising an error, making the routing appear to work while producing silence.

4. **DJM samplerate mismatch**: The scripts default to 48000 Hz, but the DJM-900NXS can be configured to 44100, 48000, or 96000 Hz via its hardware settings panel. If the DJM is set to 96000 Hz and the scripts open at 48000 Hz, PortAudio will resample — adding latency and potentially introducing artifacts — without any warning.

5. **Pioneer firmware version coupling**: The USB control transfer constants in `djm900ctl.py` were reverse-engineered from a specific firmware version. Pioneer firmware updates can change the vendor request behavior without changing the USB product ID, potentially bricking the script's ability to control routing.

6. **Non-idempotent transition state**: If a transition (`command_assist`, `run_bass_swap_transition`) is interrupted (Ctrl+C, process kill), the system is left in a partial state: one role may be at volume 0.0 with `muted=True`, the router control file may have `low_gain=0.18`, and the queue lock state may be wrong. There's no cleanup handler or state recovery mechanism.
