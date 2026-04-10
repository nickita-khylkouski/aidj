

# Findings

## 1. USB Kernel Driver Detach Not Handled

**Severity:** High

**Evidence:** `scripts/djm900ctl.py`, `get_device()` returns the raw `usb.core` device and immediately issues `ctrl_transfer` calls in `set_usb_output_route`, `set_usb_output_level`, and `read_input_switches`.

**Why it fails:** On macOS, the Pioneer kernel extension or `AppleUSBCDC` driver typically claims the device interface. `pyusb` requires either `dev.detach_kernel_driver(interface)` or setting a configuration before issuing vendor control transfers. Without this, `ctrl_transfer` will raise `USBError: [Errno 13] Access denied` or `[Errno 16] Resource busy` depending on whether another process (including the official Pioneer Setting Utility) has the interface claimed. The code has zero interface management — no `set_configuration()`, no `claim_interface()`, no `detach_kernel_driver()`. This works only by accident when the macOS driver hasn't bound, which is not guaranteed after a USB re-enumeration or sleep/wake cycle.

**Recommended fix direction:** After `usb.core.find()`, check `dev.is_kernel_driver_active(0)` and detach if needed, then `usb.util.claim_interface(dev, 0)`. Release on exit. Handle `USBError` from the detach path explicitly.

---

## 2. No Mutual Exclusion on USB Control Transfers

**Severity:** High

**Evidence:** `scripts/djm900ctl.py` — each CLI invocation calls `get_device()` independently. `scripts/dj_tools.py` orchestrates multiple operations (route + level changes) and can also call `djm900ctl.py` from separate subprocesses.

**Why it fails:** Two concurrent invocations (e.g., `set-usb-output-route` for pair 1 and pair 3 fired in rapid succession from the orchestrator) will both open the USB device and issue control transfers without any locking. The DJM-900NXS USB endpoint processes vendor requests sequentially, but interleaved `ctrl_transfer` calls from two `pyusb` handles on the same device can cause `USBError: [Errno 16] Resource busy` or silently corrupt the wValue if the USB backend multiplexes. There is no file lock, no PID-based guard, and no retry logic.

**Recommended fix direction:** Use a file lock (e.g., `fcntl.flock` on a known path) around all USB control transfer sequences, or funnel all USB commands through a single long-lived daemon.

---

## 3. DJM-900NXS Product ID Hardcoded — Silent Failure on NXS2 or Other Models

**Severity:** Medium

**Evidence:** `scripts/djm900ctl.py:17-18` — `VENDOR_ID = 0x08E4`, `PRODUCT_ID = 0x0158`.

**Why it fails:** The DJM-900NXS2 has a different USB product ID (`0x0170`). The DJM-A9, DJM-V10, and DJM-750MK2 all have different PIDs and different vendor request layouts (different `wIndex` values, different `bRequest` semantics). If the user plugs in any other Pioneer mixer, `get_device()` returns `None` and the error message says "DJM-900NXS not found" — correct, but the `PAIR_ROUTE_OPTIONS` table and the vendor request constants are silently model-specific. The `djm_router.py` uses `TARGET_DEVICE = "DJM-900nexus"` (a CoreAudio string match), which also won't match NXS2's CoreAudio name `"DJM-900NXS2"`.

**Recommended fix direction:** Document the exact hardware model scope. If multi-model support is desired, key the route table and request constants off the detected product ID.

---

## 4. `wValue` Encoding for Route Command Puts Pair in High Byte, Route in Low Byte — Unverified for All Routes

**Severity:** Medium

**Evidence:** `scripts/djm900ctl.py`, `set_usb_output_route`:
```python
w_value = ((pair & 0xFF) << 8) | route_value
```

**Why it fails:** The Pioneer Setting Utility's `__convTable` maps pair indices starting at 0, not 1. This code receives `pair` as 1-4 from the CLI (`argparse` choices) and packs it directly into the high byte. If the firmware expects 0-indexed pair numbers (0-3), every route command targets the wrong pair: pair 1 hits firmware-pair-1 (which is USB3/4), pair 2 hits firmware-pair-2 (USB5/6), etc. The result is audio routed to the wrong USB output pair — a silent, hard-to-diagnose routing error during a live set. Without a protocol capture from the official utility to confirm the indexing, this is a ticking bomb.

**Recommended fix direction:** Capture USB traffic from the official Pioneer Setting Utility (e.g., via Wireshark USBPcap or macOS USB trace) for all four pair assignments and verify whether `pair` should be 0-indexed or 1-indexed in `wValue`.

---

## 5. Router Process Termination Race in `start_router_process`

**Severity:** Medium

**Evidence:** `scripts/dj_tools.py:2066-2068`:
```python
if router_running(pid):
    os.kill(pid, signal.SIGTERM)
    time.sleep(0.2)
```

**Why it fails:** A 200ms sleep is a hope, not a guarantee. The `djm_router.py` process holds an open `sd.Stream` (PortAudio stream) which may take longer to tear down, especially with `latency="high"` and `blocksize=1024` at 48kHz (~21ms per block, but PortAudio's close can block for multiple buffer periods). If the old process hasn't released the CoreAudio device before the new one calls `sd.Stream(...)`, the new stream will either fail to open or get a different device handle. There's no check that the old PID actually exited — `router_running(pid)` is never re-checked after the kill. The new process is spawned unconditionally.

**Recommended fix direction:** After `SIGTERM`, poll `router_running(pid)` with a bounded timeout (e.g., 2s), escalate to `SIGKILL` if needed, and confirm the process is gone before spawning the replacement.

---

## 6. `maybe_reload_control` Called Inside Audio Callback — Filesystem I/O on Real-Time Thread

**Severity:** High

**Evidence:** `scripts/djm_router.py`, `callback` function calls `maybe_reload_control()`, which does `control_path.stat()`, `control_path.read_text()`, and `json.loads()`.

**Why it fails:** The PortAudio callback runs on a real-time audio thread. Filesystem `stat()` and `read()` can block on disk I/O, especially if the filesystem cache is cold or the disk is busy (common during a live set with recording). A single stall of >21ms (one buffer period at 48kHz/1024) causes an audio dropout — an audible glitch. The `time.monotonic()` throttle to 0.5s reduces frequency but doesn't prevent the I/O from blocking when it does fire. JSON parse errors are caught but the `stat()` and `read_text()` calls themselves can raise `PermissionError` or `OSError` that would crash the callback and kill the stream.

**Recommended fix direction:** Move control file polling to a separate thread. Have the thread update an `threading.Event`-guarded shared structure that the callback reads atomically. Or use `mmap` / a lock-free ring for parameter updates.

---

## 7. MIDI Port Auto-Resolution Picks Arbitrary Port When No Pioneer Device Present

**Severity:** Low

**Evidence:** `scripts/pioneer_midi_monitor.py`, `resolve_port`:
```python
preferred = [port for port in inputs if "Pioneer" in port or "CDJ" in port or "DJM" in port]
return preferred[0] if preferred else inputs[0]
```

**Why it fails:** If no Pioneer hardware is connected but other MIDI devices are (e.g., a keyboard controller), the monitor silently attaches to the first available input and dumps its messages. This is confusing rather than dangerous, but during a live debugging session it wastes time and could mislead the user into thinking Pioneer hardware is communicating when it isn't.

**Recommended fix direction:** When no `--port` is specified and no preferred device is found, print a warning or require explicit `--port` selection.

---

## 8. `read_input_switches` Assumes Exactly 5 Response Bytes and 4 Channels

**Severity:** Medium

**Evidence:** `scripts/djm900ctl.py`, `read_input_switches` requests `length=5`, then `print_status` iterates `raw[1:]` assuming 4 channel values at indices 1-4.

**Why it fails:** If the DJM firmware returns fewer than 5 bytes (e.g., during a firmware update, or on a different firmware version), `raw[1:]` silently produces a shorter list and channels are missing from the output with no error. If it returns more (some NXS firmware revisions return 6 bytes with a status flag), the extra byte is discarded. Neither case is detected. More critically, if the USB transfer itself fails mid-way (timeout, stall), `ctrl_transfer` may return a partial buffer that `list()` happily converts.

**Recommended fix direction:** Assert `len(response) == 5` after the transfer and fail explicitly if the response length is unexpected.

---

## 9. `StereoFx` Filter State Divergence Between `lfilter` and Manual Paths

**Severity:** Low

**Evidence:** `scripts/djm_router.py`, `StereoFx.process` — when `scipy` is available, the code uses `lfilter` with `zi` state arrays of shape `(1, 2)`. When `scipy` is unavailable, it uses a manual per-sample loop with `self.low_state` / `self.high_lp_state` as 1D arrays of shape `(2,)`.

**Why it fails:** The `lfilter` path updates `self.low_state = low[-1].copy()` but this value is never used by the `lfilter` path itself (it uses `self.low_zi`). The manual path uses `self.low_state` directly. If the system starts with `scipy` available and then `scipy` becomes unimportable mid-process (unlikely but possible with dynamic imports), the filter states are incompatible. More practically, the two paths produce slightly different audio because the `lfilter` path applies gain *before* filtering (`x = stereo * self.gain`) while the manual path does the same — but the `lfilter` `zi` state carries the scaled values whereas the manual path's `low_state` carries scaled values too, so they should converge. However, the `mid` band computation (`x - low - high`) can accumulate differently due to floating-point ordering, producing audible EQ differences between scipy and non-scipy hosts.

**Recommended fix direction:** Pick one path. If `scipy` is a required dependency, remove the manual fallback. If it's optional, test that both paths produce bit-identical output for a reference signal, or document the divergence.

---

## 10. `play_test_sound` Sets System Volume to 100% Unconditionally

**Severity:** Medium (safety/ergonomic)

**Evidence:** `scripts/djm900ctl.py`, `play_test_sound`:
```python
subprocess.run(["osascript", "-e", "set volume output volume 100"], check=True)
```

**Why it fails:** This sets the *macOS system output volume* to maximum before playing the test sound. If the current audio output is routed to headphones or studio monitors (not the DJM), this blasts audio at full volume with no warning. In a studio environment with active monitors, this can damage speakers or hearing. The volume is never restored to its previous level.

**Recommended fix direction:** Either remove the volume override entirely (let the user control volume), or save/restore the previous volume, or at minimum require a `--force` flag.

---

# Residual Risks

1. **USB enumeration order instability.** CoreAudio device names and `pyusb` device ordering can change across USB bus resets, sleep/wake cycles, or when other USB audio devices are connected. Both `djm900ctl.py` (USB VID/PID match) and `djm_router.py` (substring match on CoreAudio name) would benefit from a stable device identifier (e.g., USB serial number or CoreAudio UID).

2. **Sample rate mismatch.** The `djm_router.py` defaults to 48kHz but the DJM-900NXS can be set to 44.1kHz or 96kHz via its hardware menu. If there's a mismatch, PortAudio may silently resample (introducing latency and artifacts) or fail to open the stream, depending on the CoreAudio driver's behavior.

3. **No heartbeat or watchdog on router processes.** The orchestrator (`dj_tools.py`) spawns `djm_router.py` as a detached background process and writes its PID to a file. If the router crashes (e.g., USB disconnect during a set), nothing detects it or restarts it. The PID file becomes stale, and `router_running()` returns `False`, but no alert is raised. Audio silently stops flowing through the routed path.

4. **Control file atomicity.** `write_router_control` and the callback's `read_text()` are not atomic. A partial JSON write (e.g., process killed mid-write, or filesystem buffering) will cause a parse failure in the callback, which is caught but means the parameter update is silently dropped.

5. **No MIDI ↔ USB coordination.** The MIDI monitor and USB control scripts operate independently. There's no mechanism to correlate a MIDI fader movement with the USB routing state, meaning automated workflows that react to hardware controls (e.g., "when CH3 fader goes to 0, reroute USB5/6") would need an external coordinator that doesn't exist yet.
