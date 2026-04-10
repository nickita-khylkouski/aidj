

# Findings

### 1. PID file race: TOCTOU between read and kill

**Severity:** High

**Evidence:** `dj_tools.py:start_router_process` reads the PID file, checks if the process is running, then kills it — three separate non-atomic steps. `command_routed_stop` has the same pattern.

**Why it fails:** Between `read_router_pid()` and `os.kill(pid, SIGTERM)`, the process can die and the OS can reassign that PID to an unrelated process. On macOS, PID recycling is fast under load. You kill someone else's process. The 200ms sleep in `start_router_process` makes this worse — the old process may have died and the PID recycled within that window.

**Recommended fix direction:** Use process groups (`start_new_session=True` is already set, so `os.killpg` is available). Alternatively, write PID + start timestamp to the pidfile and verify `/proc` or `ps` before killing.

---

### 2. Stale PID file after crash leaves system in ghost state

**Severity:** High

**Evidence:** `start_router_process` writes `pidfile.write_text(str(process.pid))` after spawning. If `djm_router.py` crashes (PortAudio device gone, import error), the PID file persists. `router_running()` uses `os.kill(pid, 0)` which returns `True` for zombie processes on macOS.

**Why it fails:** Next `start_router_process` call sees a "running" router, sends SIGTERM to a zombie or recycled PID, sleeps 200ms, then starts a new one — but never confirms the old one actually stopped. `command_routed_status` reports `"running": true` for a zombie, misleading the operator mid-set.

**Recommended fix direction:** After SIGTERM, `waitpid()` or poll with timeout, then force SIGKILL. Clean up the pidfile on confirmed death.

---

### 3. SIGTERM sent without confirmation of termination

**Severity:** Medium

**Evidence:** `start_router_process:2068-2069`: `os.kill(pid, signal.SIGTERM); time.sleep(0.2)`. `command_routed_stop:2143`: `os.kill(pid, signal.SIGTERM)` then immediately unlinks pidfile.

**Why it fails:** The `djm_router.py` process holds a `sounddevice.Stream` open. PortAudio device release is not instantaneous — the callback thread must drain. If the old process hasn't released the device within 200ms, the new `Popen` launches `djm_router.py` which calls `sd.Stream()` and gets `PortAudioError: Device unavailable` because the old process still holds the exclusive output handle on the DJM. This is a **live audio dropout** during what's supposed to be a seamless restart.

**Recommended fix direction:** Poll `router_running()` in a loop (with a hard timeout + SIGKILL fallback) before spawning the replacement.

---

### 4. No log rotation — unbounded log growth

**Severity:** Medium

**Evidence:** `start_router_process:2099`: `logfile.open("ab")` appends forever. `command_routed_status:2156`: `ROUTER_LOG.read_text()[-1000:]` reads the **entire file** into memory then slices the last 1000 chars.

**Why it fails:** After hours of a DJ set, the log file grows large. `read_text()` on a multi-MB file is wasteful. More critically, if the disk fills (e.g., small SSD partition), the router's `stderr` write fails silently and you lose error diagnostics exactly when you need them most.

**Recommended fix direction:** Tail the file with `seek(-1024, SEEK_END)` for status. Consider log rotation or a max-size cap on the router side.

---

### 5. WebSocket connection leak in `ChromeCDP.eval`

**Severity:** Medium

**Evidence:** `chrome_audio_split.py:ChromeCDP.eval` — `ws = create_connection(...)` followed by a `while True: ws.recv()` loop. If the matching response never arrives (Chrome tab crashes, network hiccup, CDP protocol error), `ws.close()` is never called.

**Why it fails:** During a live set, `dj_tools.py` calls `eval` repeatedly (fades call it `2 * steps` times per transition). Each leaked WebSocket holds a TCP connection and a file descriptor. After enough transitions, you hit the fd limit and all CDP calls fail simultaneously — total loss of browser control.

**Recommended fix direction:** Wrap in `try/finally` or use a context manager. Add a `recv` timeout.

---

### 6. `command_watch` accumulates all samples in memory, no streaming output

**Severity:** Low

**Evidence:** `dj_tools.py:command_watch:3243-3262` — appends to `samples` list, prints only after the loop ends.

**Why it fails:** If you run `watch --seconds 3600` to monitor a long set, you get zero output for an hour, then a giant JSON dump. If the process is killed mid-watch, you lose all data. The operator has no live visibility.

**Recommended fix direction:** Print each sample as a JSON line (JSONL) as it's collected, or flush periodically.

---

### 7. `command_build_index` changes the live playing track as a side effect

**Severity:** High (operational)

**Evidence:** `dj_tools.py:2413`: `choose_role_track(args.role, index=int(track["index"]), ...)` is called when `--scan-missing` is set. This clicks a different track in the **live** YouTube Music tab to analyze it.

**Why it fails:** If the operator runs `build-index --role direct --scan-missing` while `direct` is the live on-air deck, the audience hears random track switches during the scan. The `--restore-original` flag at the end doesn't help — every intermediate switch is audible.

**Recommended fix direction:** Refuse `--scan-missing` on the currently-hot role, or at minimum warn loudly. Better: scan on the off-air role only.

---

### 8. Control file JSON parse failure silently ignored in router

**Severity:** Low

**Evidence:** `djm_router.py:maybe_reload_control` catches `Exception` and prints a warning to stderr, but continues with stale parameters. `dj_tools.py:write_router_control` writes the file non-atomically (inferred from `write_text`).

**Why it fails:** If the control file is read mid-write (partial JSON), the router silently keeps old EQ settings. The operator thinks they changed the EQ but nothing happened. No indication in the status output that the last control update failed.

**Recommended fix direction:** Write to a temp file and `os.rename()` for atomic updates. Track last-successful-update timestamp in status.

---

### 9. `routed-stop` and `direct-relay-stop` have no `--port` consistency

**Severity:** Low (ergonomic)

**Evidence:** `routed-stop` parser (line ~3365) has no `--port` argument. `direct-relay-stop` (line ~3386) does have `--port`. `routed-start` also has no `--port`. But `direct-relay-start` and `direct-relay-stop` both accept `--port` because they call `reapply_role_controls`.

**Why it fails:** Inconsistent CLI surface. An operator building automation scripts has to remember which commands accept `--port` and which don't. If they pass `--port` to `routed-stop`, argparse errors out mid-set.

**Recommended fix direction:** Add `--port` uniformly to all subcommands, even if unused, or document clearly which don't need it.

---

### 10. `command_prewarm` calls `analyze_track_structure(source_record)` twice

**Severity:** Low

**Evidence:** `dj_tools.py:2632`: `analyze_track_structure(source_record)` called once at the top, then each candidate also calls `analyze_track_structure(record)`. The source call's return value is discarded.

**Why it fails:** If `analyze_track_structure` is expensive (downloads + FFT), the source track is analyzed but the result is thrown away. Wasted latency during a time-critical prewarm phase.

**Recommended fix direction:** Capture the return value or remove the redundant call if it's purely for cache warming.

---

# Residual Risks

1. **PortAudio device enumeration is non-deterministic.** `find_device` does substring matching on device names. If a USB audio interface disconnects and reconnects with a different index, the router silently routes to the wrong device. There's no device identity verification after stream open.

2. **No health check or watchdog.** If `djm_router.py` hangs (PortAudio callback deadlock, which is a known PortAudio failure mode), the PID is alive, `router_running` returns true, but no audio flows. There's no liveness probe that verifies audio is actually passing through.

3. **CDP `eval` has no timeout.** Every browser interaction can block indefinitely if Chrome becomes unresponsive (GPU process hang, tab crash). During a live set, a single hung `eval` call blocks the entire `dj_tools.py` process, including fade loops — causing abrupt audio level freezes mid-transition.

4. **`time.sleep` in fade loops is not jitter-compensated.** The crossfade and staged-mix loops use `time.sleep(duration / steps)` without accounting for the time spent in CDP round-trips. Actual fade duration = `requested_duration + (steps * 2 * cdp_latency)`, which can be significantly longer than intended, producing musically incorrect transitions.

5. **No mutual exclusion between concurrent CLI invocations.** Two terminals can both run `routed-start` simultaneously, each killing the other's just-spawned process in a loop, or both writing to the same pidfile.
