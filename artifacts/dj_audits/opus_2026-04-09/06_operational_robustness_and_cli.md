I've now read all files in scope. Here is the audit report.

---

# DJ Tooling Stack Audit Report

## Findings

### F-01: PID file race condition — stale PID can kill unrelated process

**Severity:** High

**Evidence:** `dj_tools.py:start_router_process` (line 2065–2068) reads a PID from a file, checks if it's alive, and if so SIGTERMs it. The PID file is never validated to belong to a `djm_router.py` process. After a reboot or a crash, PID recycling means the stored PID could now belong to an arbitrary unrelated process.

```python
pid = read_router_pid(pidfile)
if router_running(pid):
    os.kill(pid, signal.SIGTERM)
    time.sleep(0.2)
```

**Why it fails:** On macOS, PIDs wrap around after ~99999. If the router crashes without cleaning up its pidfile, the next `routed-start` invocation kills whatever process inherited that PID. During a live set, this could kill the audio daemon, the Chrome instance, or another critical service.

**Recommended fix direction:** Verify the PID's process name (via `ps -p <pid> -o comm=`) or store the process start time alongside the PID. Alternatively, use an advisory lock on the pidfile instead of PID-based kill.

---

### F-02: `write_router_control` is not atomic — readers can see truncated JSON

**Severity:** High

**Evidence:** `dj_tools.py:write_router_control` (line 1861–1883) does `control_path.write_text(json.dumps(payload))`. The reader is `djm_router.py:maybe_reload_control` (line 245–270), which runs inside the real-time audio callback thread. `Path.write_text` is not atomic — it truncates the file before writing. If the reader stats the file at the exact moment it's being overwritten, it reads a partial JSON string, hits the `except` branch, and silently skips the update.

During `run_bass_swap_transition` (line 1697), `write_router_control` is called in a tight loop (every ~0.3–0.5s per step). The audio callback polls every 0.5s. The window for a collision is non-trivial.

**Why it fails:** During a bass-swap transition, a missed control update means the EQ stays at the previous low_gain value for one polling interval. This creates an audible bass jump or dip during a live transition.

**Recommended fix direction:** Write to a temporary file and `os.rename()` atomically, or use `os.replace()` on the same filesystem. Both are atomic on macOS HFS+/APFS.

---

### F-03: `maybe_reload_control` runs inside the real-time audio callback — I/O in the audio thread

**Severity:** High

**Evidence:** `djm_router.py:callback` (line 272–279) calls `maybe_reload_control()`, which does `control_path.stat()` and `control_path.read_text()` — both filesystem I/O operations. The `sounddevice` callback runs on the PortAudio realtime thread where blocking I/O causes audio glitches (xruns).

```python
def callback(indata, outdata, frames, time_info, status):
    if status:
        print(status, file=sys.stderr)
    maybe_reload_control()  # filesystem I/O on the RT thread
```

The 0.5-second poll guard reduces frequency but doesn't eliminate the problem. A single `stat()` call blocking on a busy filesystem mount can cause an audible dropout.

**Why it fails:** PortAudio's callback is hard-real-time. Any syscall that can block (file I/O, memory allocation, print) risks an underrun. During a live DJ set with `djm_router.py` running the routed leg, periodic xruns will be heard as clicks or dropouts.

**Recommended fix direction:** Move control file polling to a separate thread. Share the updated parameters via a lock-free mechanism (e.g., a single `threading.Event` + dataclass swap) or use a `queue.Queue` with `get_nowait()` in the callback.

---

### F-04: ChromeCDP WebSocket connections are never reused and have no timeout

**Severity:** Medium

**Evidence:** `chrome_audio_split.py:ChromeCDP.eval` (line 74–101) opens a new WebSocket for every single `eval()` call. It then enters `while True: message = json.loads(ws.recv())` with no timeout.

During `run_bass_swap_transition` (line 1697), `sample_role_rms` is called twice per step. Each call goes through `analyze_role` → `cdp.eval` → new WebSocket → `analyze_media_script` (which itself takes `seconds` worth of real time inside the browser). With 10+ steps, that's 20+ WebSocket open/close cycles in rapid succession.

**Why it fails:** If Chrome becomes unresponsive (common during heavy tab media processing), `ws.recv()` blocks forever with no timeout, hanging the entire transition mid-fade. The audience hears the fade stop partway. Additionally, the rapid connect/disconnect churn can hit macOS file descriptor limits.

**Recommended fix direction:** Add a `recv` timeout (e.g., 10 seconds), and consider pooling WebSocket connections per target. At minimum, wrap the recv loop with a `signal.alarm` or `socket.settimeout`.

---

### F-05: `djm900ctl.py:play_test_sound` unconditionally sets macOS volume to 100%

**Severity:** Medium

**Evidence:** `djm900ctl.py:play_test_sound` (line 171–173):
```python
def play_test_sound() -> None:
    subprocess.run(["osascript", "-e", "set volume output volume 100"], check=True)
    subprocess.run(["afplay", "/System/Library/Sounds/Glass.aiff"], check=True)
```

**Why it fails:** If the macOS audio output is currently routed to headphones or studio monitors (not the DJM), this blast-sets system volume to maximum. During a live set, where the operator may have monitoring headphones connected, this produces a painful volume spike. The original volume is never saved or restored.

**Recommended fix direction:** Save the current volume first (`osascript -e "output volume of (get volume settings)"`), play the sound, restore. Or just remove the volume-set line and let the user manage their own system volume.

---

### F-06: `StereoBuffer.read` silently returns zeros when the producer falls behind

**Severity:** Medium

**Evidence:** `djm_blend.py:StereoBuffer.read` (line 96–110) returns a zero-padded buffer when there aren't enough chunks. Additionally, `StereoBuffer.push` (line 86–94) silently drops oldest chunks when exceeding `max_chunks` (256). There is no logging, no metric, and no way for the operator to know audio is being lost.

**Why it fails:** If the input stream stalls momentarily (USB reconnect, CoreAudio hiccup), the output callback receives zeros — silence — with no diagnostic. During a live mix, the audience hears a dropout but the operator gets no stderr warning. The `max_chunks` overflow also means that if the output callback stalls, returning audio data is from 256 blocks in the past, producing a jarring time-skip.

**Recommended fix direction:** Log when underrun (zeros returned) or overrun (chunks dropped) occurs, with a throttle to avoid spamming. Expose a counter in the status output.

---

### F-07: `command_assist` can sleep for up to 48 seconds during a live transition

**Severity:** Medium

**Evidence:** `dj_tools.py:command_assist` (line 2903–2914):
```python
if structure_plan and isinstance(structure_plan, dict) and structure_plan.get("wait_seconds") is not None:
    wait_seconds = float(structure_plan["wait_seconds"])
    if wait_seconds > 0:
        time.sleep(wait_seconds)
```

`--max-structure-wait` defaults to 48.0 seconds. The sleep is blocking with no way to interrupt or cancel. There is no progress indicator during the wait.

**Why it fails:** The operator runs `assist` and the process appears frozen for up to 48 seconds with no output. They have no way to know if it's waiting for a phrase boundary or hung. In a live environment, this uncertainty leads to the operator Ctrl-C'ing and manually transitioning, or worse, running a second `assist` that races with the first one.

**Recommended fix direction:** Print a countdown/status line during the wait. Allow SIGINT to gracefully cancel the wait and skip to immediate fade. Reduce the default `--max-structure-wait`.

---

### F-08: `run_bass_swap_transition` hard-codes `to_role != "routed"` guard but `command_preset` doesn't validate

**Severity:** Medium

**Evidence:** `dj_tools.py:run_bass_swap_transition` (line 1706–1707):
```python
if to_role != "routed":
    raise SystemExit("bass-swap currently requires the incoming track to be on the routed role")
```

But `command_assist` at line 2960 and `preset_args_for_pairing` at line 2797 can construct a `bass-swap` preset with `from_role=routed, to_role=direct`. The `preset_args_for_pairing` function blindly passes through `args.from_role` and `args.to_role` from the structure plan without flipping to match the bass-swap constraint.

**Why it fails:** If the structure analysis recommends a bass-swap but the outgoing role is "routed" and the incoming is "direct", `run_bass_swap_transition` raises SystemExit mid-transition. The user gets an error message instead of a mix, and audio state is left in an intermediate configuration (volumes partially adjusted, EQ partially modified).

**Recommended fix direction:** Either make `run_bass_swap_transition` work symmetrically, or validate the role constraint upstream in `preset_args_for_pairing` and fall back to `transform-swap`.

---

### F-09: Duplicated `DeviceInfo` / `find_device` / `parse_pair` across `djm_router.py` and `djm_blend.py`

**Severity:** Low

**Evidence:** `djm_router.py` lines 29–77 and `djm_blend.py` lines 23–69 contain identical copies of `DeviceInfo`, `iter_devices()`, `find_device()`, `list_devices()`, and `parse_pair()`. `djm_autofade.py` imports from `djm_blend.py` (line 23) but `djm_router.py` has its own standalone copy.

**Why it fails:** A bug fix in one copy (e.g., handling a new CoreAudio device name format) won't propagate to the other. Over time, the copies will diverge. For a live toolstack, a device-finding bug that's fixed in one script but not the other leads to confusing "device not found" errors that only appear in certain workflows.

**Recommended fix direction:** Extract shared device utilities into a common module imported by both.

---

### F-10: `effect_script` loop-roll uses `setInterval(…, 25)` — timing jitter can desync the loop point

**Severity:** Low

**Evidence:** `dj_tools.py:effect_script` (line 3018–3047), the loop-roll effect:
```javascript
window.__codexEffectTimer = setInterval(() => {
    // ...
    if (element.currentTime >= loopEnd || element.currentTime < startTime) {
        element.currentTime = startTime;
    }
}, 25);
```

`setInterval` at 25ms is not guaranteed to fire on time in a backgrounded or throttled Chrome tab. If the tab is not in the foreground, Chrome throttles timers to 1-second intervals.

**Why it fails:** If the YTM tab is not focused (which is normal — the operator is looking at the CLI), the loop-roll "overshoots" past `loopEnd` before the check fires. Instead of a tight 0.5-second loop, the audience hears 1–2 seconds of audio past the loop point before it snaps back. This makes the loop-roll effect sound broken.

**Recommended fix direction:** Use `requestAnimationFrame` (already used by `volume_ramp_script`) or the Web Audio API's scheduling for sample-accurate looping. Alternatively, call `element.loop = true` with `element.src` set to a Blob of just the loop region.

---

### F-11: `lfilter` import failure silently degrades to a per-sample Python loop

**Severity:** Low

**Evidence:** `djm_router.py` (line 18–21):
```python
try:
    from scipy.signal import lfilter
except Exception:
    lfilter = None
```

When `lfilter` is None, the EQ processing falls back to a pure Python per-sample loop (line 184–201). At 48000 Hz with 1024-sample blocks, this loop runs 48000 iterations per second per channel. This is orders of magnitude slower than the scipy vectorized path.

**Why it fails:** The fallback will almost certainly cause xruns (buffer underruns) at any reasonable block size. The operator won't know they're on the slow path unless they notice the `status` callback printing underrun warnings. If scipy is missing, the router appears to work but produces constant audio dropouts.

**Recommended fix direction:** Either require scipy as a hard dependency and fail fast, or use numpy-only vectorized filtering (a simple IIR can be implemented with `np.cumsum` tricks). At minimum, print a loud warning at startup.

---

### F-12: `command_hot` sets volumes non-atomically — brief moment of silence or double-audio

**Severity:** Low

**Evidence:** `dj_tools.py:command_hot` (line 312–318):
```python
result = [
    set_role_volume(args.role, 1.0, port=args.port, muted=False),
    park_role_silent(cold_role, port=args.port),
]
```

Each `set_role_volume` call opens a new WebSocket, evaluates JavaScript, and returns. Between the two calls, both tabs may briefly be at volume 1.0 (if the hot role was already playing), producing a doubled signal, or both at 0 if the order were reversed.

**Why it fails:** The audience hears a brief blip of double-layered audio (both tracks at full volume) during the `hot` command. With latency from WebSocket overhead, this gap can be 50–200ms — audible.

**Recommended fix direction:** Mute the cold role first, then unmute the hot role. Or better, use the browser-side `volume_ramp_script` approach to coordinate both in a single JS execution.

---

### F-13: `RollingCapture` in `djm_autofade.py` concatenates numpy arrays on every push — O(n) memory copies

**Severity:** Low

**Evidence:** `djm_autofade.py:RollingCapture.push` (line 108–115):
```python
with self._lock:
    self.buffer = np.concatenate((self.buffer, stereo), axis=0)
    if self.buffer.shape[0] > self.max_frames:
        self.buffer = self.buffer[-self.max_frames:]
```

This runs on every audio callback (~188 times/second at 48kHz/256-block). Each call allocates a new array and copies the entire 24-second buffer. For stereo float32 at 48kHz, that's ~4.6 MB copied every ~5ms.

**Why it fails:** The allocation pressure and GC churn can cause latency spikes on the callback thread. Although the `push` is called from an `InputStream` callback (not the output callback), it still holds `self._lock` which `snapshot()` also needs — so a GC pause during push can delay the snapshot used for tempo estimation.

**Recommended fix direction:** Use a pre-allocated circular buffer (ring buffer) with a write pointer. Only copy on `snapshot()`.

---

### F-14: `estimate_tempo` in `djm_autofade.py` computes autocorrelation with a Python loop — O(n^2)

**Severity:** Low

**Evidence:** `djm_autofade.py:estimate_tempo` (line 53–98):
```python
corr = np.array(
    [float(np.dot(env[:-lag], env[lag:])) for lag in range(min_lag, max_lag + 1)],
    dtype=np.float64,
)
```

With `env_rate=200` and 24 seconds of audio, `env.size` ≈ 4800. The lag range spans ~70 to ~150 values. Each `np.dot` operates on ~4700 elements. This is a Python list comprehension calling numpy dot ~80 times.

**Why it fails:** While functional, this runs synchronously during the transition setup (`route_and_fade`, line 232). If the settle period is short or the audio buffer is large, this blocks the transition for noticeable time. Not catastrophic, but the operator is waiting.

**Recommended fix direction:** Use `np.correlate` or FFT-based autocorrelation for a single vectorized call.

---

### F-15: `djm_autofade.py:route_and_fade` does not restore playback rate on failure or Ctrl-C

**Severity:** Medium

**Evidence:** `djm_autofade.py:route_and_fade` (line 247):
```python
rate_result = set_tab_rate(port, title=incoming_title, index=incoming_index, rate=desired_rate)
```

If `desired_rate` is e.g. 0.97, the incoming tab's playback rate is permanently altered. If the script is interrupted (Ctrl-C at line 268), no cleanup restores the rate to 1.0. The `except KeyboardInterrupt: pass` block at line 268–269 doesn't reset anything.

**Why it fails:** After aborting an autofade, the incoming track continues playing at an incorrect speed. If the operator doesn't notice and starts another workflow, the BPM mismatch compounds. Repeat interruptions can leave multiple tabs at wrong rates.

**Recommended fix direction:** Wrap the fade in a `try/finally` that resets playback rate to 1.0 on both the incoming and outgoing tabs.

---

## Residual Risks

1. **Chrome CDP port hardcoded to 9333.** If Chrome restarts and binds to a different debug port, all scripts silently fail to find music tabs. No health-check verifies the port is reachable before starting a transition.

2. **No lockout between concurrent `dj_tools.py` invocations.** Two simultaneous `assist` calls (e.g., from a shortcut double-press) will both try to fade, producing chaotic volume oscillations. The pidfile mechanism only protects the router subprocess, not the CLI orchestrator.

3. **`SongBPM` scraping in `dj_tools.py` is fragile.** HTML parsing via regex (line 557–578) breaks on any SongBPM layout change. The `User-Agent` spoofing (line 582) can trigger anti-bot measures. During a live `build-index` run, a 403 response silently yields `status: "not-found"` for all tracks.

4. **YouTube Music DOM selectors are version-coupled.** Selectors like `'ytmusic-player-bar tp-yt-paper-icon-button.play-pause-button'` in `chrome_audio_split.py` (line 224–225) will break silently when YouTube Music ships a frontend update. There is no selector health-check or fallback.

5. **The `nohup` pattern (`signal.signal(signal.SIGHUP, signal.SIG_IGN)`) in `djm_router.py`, `djm_blend.py`, and `djm_autofade.py` does not daemonize.** If the launching terminal is closed, the process survives but its stdout/stderr file descriptors become invalid. Future `print(status, file=sys.stderr)` calls may raise `BrokenPipeError` and crash the audio callback.

6. **No log rotation.** `ROUTER_LOG` and `DIRECT_ROUTER_LOG` in `/tmp/` are opened in append mode (`"ab"`) and never truncated. Over long sessions with verbose xrun warnings, these can grow unbounded.

7. **`mapped_live_source_time` ratio guard (0.67–1.5) silently disables structure-aware transitions.** If YouTube Music serves a slightly different stream duration than the downloaded audio (common with ads or regional variants), the structure plan returns `warning: "live duration does not match"` and falls back to a dumb crossfade. The operator sees this only in the JSON output, which scrolls past quickly.
