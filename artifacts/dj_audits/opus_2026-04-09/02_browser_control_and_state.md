I now have thorough understanding of the entire codebase. Here is the audit report.

---

# DJ Tooling Stack — Technical Audit Report

**Lens:** Browser control, Chrome CDP interaction, page state, sink assignment, tab readiness, playback control, queue locking, and race conditions in YouTube Music behavior.

---

## Findings

### F-01: WebSocket connection per `eval()` call is never reused — stale target handle risk

**Severity:** High

**Evidence:** `chrome_audio_split.py:74-101` — `ChromeCDP.eval()` opens a fresh `create_connection(target.websocket_debugger_url)` on every invocation. The `target.websocket_debugger_url` is captured once when the target list was fetched (via `list_pages()` / `list_targets()`), but Chrome can invalidate that URL if the page navigates, is suspended by YouTube Music's SPA router, or reloads.

**Why it fails:** Throughout `dj_tools.py`, long-lived workflows (`command_assist`, `run_bass_swap_transition`, `command_scan_bpm`) call `resolve_roles()` once, capture the `page` Target object, then call `cdp.eval(page, ...)` many times over 10–60+ seconds. If YouTube Music internally navigates (e.g., "Up Next" auto-advances the SPA URL), the `webSocketDebuggerUrl` from the original target listing goes dead. The `create_connection()` call will hang or throw — mid-transition. There is no retry, reconnection, or staleness check.

**Recommended fix direction:** Re-fetch the target list before each `eval()` when the last fetch was more than N seconds ago, or validate the WebSocket URL with a lightweight CDP ping before sending `Runtime.evaluate`.

---

### F-02: `resolve_roles()` creates a new `ChromeCDP` per call — redundant target enumeration and TOCTOU on role assignment

**Severity:** High

**Evidence:** `dj_tools.py:106-114` — `resolve_roles()` creates a fresh `ChromeCDP(port)`, iterates all music pages, evaluates `page_status_script()` on each, and classifies them by sink label. Functions like `run_bass_swap_transition` (line 1717–1718) call `lock_role_queue()` twice, which each internally calls `resolve_roles()`. Then `set_role_volume` (line 1719) calls it again. Then `sample_role_rms` (line 1724) calls `role_page_and_status` → `resolve_roles()` again. A single bass-swap transition triggers **20+ redundant full role resolutions**, each opening HTTP connections to Chrome and evaluating JavaScript on every tab.

**Why it fails:** (a) Each call is ~200ms of latency that accumulates during time-critical transitions, adding 2–4s of overhead to what should be a smooth fade. (b) Between two calls, the tab set or sink assignment could change (YouTube Music ad interstitial, user accidentally clicks, Chrome tab suspension), so two back-to-back `resolve_roles()` calls may return different pages for the same role — one call volume-sets the old page, the next call reads from the new page. This is a classic TOCTOU bug.

**Recommended fix direction:** Resolve roles once at workflow entry, thread the result through sub-functions, and add a lightweight "is this page still valid?" check on the cached target.

---

### F-03: `queue_lock_script` uses a blind click-and-poll loop with fragile label parsing

**Severity:** Medium-High

**Evidence:** `chrome_audio_split.py:285-331` — `forceState` clicks a button up to 4 times, sleeping 120ms between each, and checks the label attribute for a regex match. The predicate for repeat is `/repeat off/i` and for shuffle is `/shuffle$/i`.

**Why it fails:** (a) YouTube Music frequently changes the DOM structure and button label text. The selectors (`ytmusic-player-bar yt-icon-button.repeat`, `#expand-repeat`) are reverse-engineered from a specific YTM build; any update silently breaks locking without error. (b) The 120ms sleep between clicks is a heuristic — if the YTM app is slow (CPU-bound re-render, tab throttled by Chrome), the label may not have updated yet, causing an extra click that toggles past the desired state. With 4 attempts and a 3-state toggle (off → one → all → off), 4 clicks can cycle all the way around. (c) `queue_looks_locked` in `dj_tools.py:117-123` uses `re.search(r"shuffle$", ...)` — the `$` anchor means it matches "Shuffle" but not "Shuffle off" or any localized variant. The repeat check looks for "repeat off" which is the *disabled* state label — correct, but fragile to localization.

**Recommended fix direction:** Read the actual `aria-pressed` or `data-*` attribute rather than display labels. Add a max-retries guard that reports failure rather than silently overshooting.

---

### F-04: `setSinkId` race during `persistent_audio_control_script` — observer and interval both fire `applyAll()`

**Severity:** Medium-High

**Evidence:** `chrome_audio_split.py:116-219` — The script installs both a `MutationObserver` and a `setInterval(1000)` that each call `applyAll()`. `applyAll()` calls `element.setSinkId(state.sinkId)` on every `<audio>` / `<video>` element. `setSinkId` is asynchronous and returns a Promise.

**Why it fails:** If the MutationObserver fires while the interval's `applyAll()` is mid-flight (or vice versa), two concurrent `setSinkId()` calls race on the same element. Depending on the browser implementation, this can: (a) cause one call to reject with `AbortError` (the `console.warn` catch hides this), (b) cause the sink to "bounce" — briefly routing to the wrong output device, producing an audible glitch during a live set. The `console.warn` on line 164 silently swallows the error, so the sink may not actually be assigned even though the return value says `ok: true`.

**Recommended fix direction:** Gate `applyAll()` behind a mutex flag (`if (window.__codexApplyingAll) return; window.__codexApplyingAll = true; try { ... } finally { ... = false }`) or debounce the MutationObserver callback.

---

### F-05: `run_fade` starts the ramp script in both tabs then sleeps — no synchronization guarantee

**Severity:** Medium

**Evidence:** `dj_tools.py:1619-1622` — `cdp.eval(from_page, from_script)` and `cdp.eval(to_page, to_script)` are called sequentially. Each `eval()` opens a WebSocket, sends a message, waits for a reply, and closes. The second `eval()` call starts ~50–150ms after the first one returns, but the `requestAnimationFrame` ramp inside each script starts from `performance.now()` at script-injection time, not from a shared wall clock.

**Why it fails:** The outgoing volume ramp starts ~100ms before the incoming ramp. For short fades (1–3 seconds), this timing skew means there is a 100ms window where the outgoing volume has dropped but the incoming volume hasn't risen — creating an audible dip. The `volume_ramp_script` function doesn't accept a start timestamp parameter, so there's no way to align them. The `time.sleep(seconds + 0.15)` on line 1622 adds a 150ms margin but doesn't compensate for the script injection skew at the *start*.

**Recommended fix direction:** Inject both scripts in a single combined `eval()` call, or pass an absolute `performance.now()` start anchor to the second script so it phase-aligns with the first.

---

### F-06: `choose_role_track` clicks a playlist anchor and assumes playback starts — no verification of URL change

**Severity:** Medium

**Evidence:** `dj_tools.py:332-370` — `choose_track_script` clicks `selected.anchor.click()` (line 513 of `chrome_audio_split.py`). Then `choose_role_track` sleeps `settle_seconds` (default 1.5s), reapplies volume controls, calls `ensure_role_playing()`, and reapplies again. But there is no check that the page actually navigated to the new track URL — the click may be swallowed by YTM's own event handling, or the page may show a "content unavailable" interstitial.

**Why it fails:** If the click doesn't trigger navigation (ad overlay, DRM prompt, geo-blocked track), the system proceeds to set volumes and declare the track "ready" while the *old* track is still playing. The subsequent transition will fade between two copies of the outgoing track, or between the outgoing track and silence.

**Recommended fix direction:** After the click, poll `page_status_script()` until `playerBarTitle` changes or the URL includes the expected video ID, with a timeout that raises an explicit error.

---

### F-07: `wait_for_role_progress` uses a fixed `min_progress=0.18s` threshold that races with buffering

**Severity:** Medium

**Evidence:** `dj_tools.py:156-208` — The function polls `page_status_script()` in a tight loop (interval=0.12s) and waits until `currentTime - startTime >= 0.18`. It also requires `paused[0] is False` and `duration >= 5.0`.

**Why it fails:** YouTube Music often reports `paused: false` and advancing `currentTime` while still buffering (the visual spinner is up). The 0.18s threshold can be crossed by the browser's media clock advancing during a buffer stall, especially at non-1.0 playback rates. Once `wait_for_role_progress` returns success, the caller assumes the track is audibly playing. If the track is actually still buffering, the fade begins with silence on one channel.

**Recommended fix direction:** Supplement `currentTime` progress with an actual audio level check (e.g., `sample_role_rms` > threshold), or check the `readyState` property of the `<video>` element (`HAVE_ENOUGH_DATA`).

---

### F-08: `command_setup_ytm` assigns devices to `pages[-len(devices):]` — order is undefined by CDP

**Severity:** Medium

**Evidence:** `chrome_audio_split.py:612` — `selected_pages = pages[-len(args.devices):]`. The `select_music_pages` function returns pages filtered from `cdp.list_pages()` which calls the CDP `/json/list` endpoint. Chrome's `/json/list` does **not** guarantee a stable ordering — it is loosely correlated with tab creation order but can reorder across calls, especially after navigation or tab suspension.

**Why it fails:** If the user passes `--device BlackHole2ch --device DJM-900nexus`, they expect the first device to map to the first YTM tab. But since `/json/list` ordering is unstable, the assignment may flip between invocations, routing deck A's audio to deck B's output and vice versa. The user would hear the wrong channel on the wrong DJM input — a show-stopping problem during a live set.

**Recommended fix direction:** Match devices to tabs by URL or title, not by positional index.

---

### F-09: `router_control` read-modify-write on a JSON file has no file locking

**Severity:** Medium

**Evidence:** `dj_tools.py:1861-1895` — `write_router_control()` reads the JSON file, updates specific keys, and writes it back. `djm_router.py:245-270` — `maybe_reload_control()` reads the same file from the audio callback (which runs on a separate thread). Both sides do `path.read_text()` followed by `path.write_text()`.

**Why it fails:** On macOS, `write_text()` is not atomic — it truncates then writes. If `maybe_reload_control()` reads during the truncate-to-write window, it gets a partial/empty file and hits the `except Exception` handler, silently skipping the control update. During a bass-swap transition, `write_router_control` is called ~20 times in rapid succession (line 1748, 1766 in the step loop). The probability of a read-during-write collision over 20 writes is non-trivial, especially at 0.5s polling intervals in the audio callback.

**Recommended fix direction:** Write to a temp file and `os.rename()` (atomic on macOS when on the same filesystem), or use `fcntl.flock()`.

---

### F-10: `set_sink_script` monkey-patches `persistent_audio_control_script` via string replacement

**Severity:** Low-Medium

**Evidence:** `chrome_audio_split.py:222-235` — `set_sink_script` calls `persistent_audio_control_script(sink_label=label)` then does `.replace("return {", play_click + "...\n  return {", 1)`. This is injecting JavaScript by string-replacing a fragment of generated code.

**Why it fails:** If `persistent_audio_control_script` is ever reformatted (e.g., minified, indentation changed, or the return statement restructured), the `replace()` call will silently fail to find the target string. The function will return without clicking play or setting `__codexDesiredSink`, and the caller won't know — the result looks normal because the `persistent_audio_control_script` still runs. This is a latent maintenance hazard.

**Recommended fix direction:** Have `persistent_audio_control_script` accept `play_click` and `set_desired_sink` as parameters, generating the JS natively rather than via post-hoc string surgery.

---

### F-11: `getUserMedia({audio:true})` side-effect in `outputs_script` and `persistent_audio_control_script` — microphone prompt risk

**Severity:** Low-Medium

**Evidence:** `chrome_audio_split.py:107` and `chrome_audio_split.py:141-142` — Both scripts call `navigator.mediaDevices.getUserMedia({audio:true})` purely to unlock device enumeration labels. The stream is immediately stopped.

**Why it fails:** If Chrome hasn't previously granted microphone permission for `music.youtube.com`, this triggers a browser permission prompt. The CDP `Runtime.evaluate` call will hang (Promise never resolves) until the user manually clicks Allow in the Chrome UI — which they may not see if the browser is in the background or on another desktop. The entire `eval()` call blocks indefinitely, stalling the transition.

**Recommended fix direction:** Check `navigator.permissions.query({name: 'microphone'})` first and skip the `getUserMedia` call if not `granted`. Alternatively, use `--auto-open-devtools-for-tabs` Chrome flag to pre-authorize, or document the permission requirement as a prerequisite.

---

### F-12: `effect_script("loop-roll")` — `element.currentTime` assignment in `setInterval(25)` creates audible micro-stutters

**Severity:** Low-Medium

**Evidence:** `dj_tools.py:3018-3047` — The loop-roll effect uses `setInterval(25ms)` to check if `currentTime >= loopEnd`, then resets to `startTime`. When the effect finishes, it sets `element.currentTime = startTime + elapsed` to "catch up."

**Why it fails:** `setInterval(25)` is not guaranteed to fire every 25ms — tab throttling, GC pauses, or high CPU load can delay it to 100ms+. If the check fires late, the audio plays past `loopEnd` by up to 100ms before snapping back, creating a stutter. The catch-up on finish (`element.currentTime = startTime + elapsed`) calculates wall-clock elapsed, not media-time elapsed, so if the playback rate was modified (as happens during power-off effects), the resume point is wrong.

**Recommended fix direction:** Use the `<audio>` element's `timeupdate` event or `requestAnimationFrame` instead of `setInterval`. For the finish catchup, track actual accumulated media time rather than wall-clock time.

---

### F-13: `analyze_media_script` creates an `AudioContext` and `captureStream()` — tab-dependent lifetime

**Severity:** Low

**Evidence:** `chrome_audio_split.py:342-451` — The script creates an `AudioContext`, connects a `MediaStreamSource`, runs a loop for N seconds, then disconnects/closes. If the eval is interrupted (page navigates, tab crashes), cleanup never runs.

**Why it fails:** Leaked `AudioContext` objects persist in the tab's JS heap and may interfere with subsequent `setSinkId` calls or cause Chrome to display a "page is using audio" indicator for a tab that should be silent. Over multiple `scan-bpm` invocations (which analyze 50+ tracks), this can exhaust Chrome's per-origin AudioContext limit.

**Recommended fix direction:** Wrap in try/finally in the JS, or use `ctx.addEventListener('statechange', ...)` to auto-close on tab navigation.

---

### F-14: `mapped_live_source_time` applies a linear ratio scaling that breaks on tracks with pre-roll

**Severity:** Low

**Evidence:** `dj_tools.py:2755-2789` — The function computes `ratio = analyzed_duration / live_duration` and scales `live_current_time * ratio` to map the browser's media clock to the analyzed structure's timeline.

**Why it fails:** YouTube Music often adds a few seconds of silence or pre-roll before the actual audio. The analyzed (downloaded) audio may not include this pre-roll, or may include different silence. A linear ratio scaling assumes proportional alignment, but if there's a 2s offset at the start, the mapping is off by a constant — not a ratio. This makes `choose_live_transition_pairing` cue the transition at the wrong phrase boundary, potentially mid-vocal.

**Recommended fix direction:** Use a cross-correlation offset detection between the live audio fingerprint and the analyzed audio, or at minimum subtract estimated pre-roll from `live_current_time` before scaling.

---

## Residual Risks

1. **Chrome tab throttling**: Chrome aggressively throttles background tabs (reducing `setInterval` to 1Hz, suspending `requestAnimationFrame`). If the YTM tab loses focus during a transition, all in-page ramp scripts, loop-roll effects, and the `applyAll()` interval will degrade to 1-second resolution, causing stair-step volume changes.

2. **YouTube Music SPA navigation**: YTM is a single-page application that rewrites the URL and DOM during track transitions. The CDP target ID remains valid, but the DOM selectors (`ytmusic-player-bar`, `ytmusic-responsive-list-item-renderer`) may transiently be missing during YTM's own React/Polymer render cycle. Multiple `eval()` calls assume these elements exist immediately.

3. **PID file races**: `start_router_process` (line 2065-2068) sends `SIGTERM` to the old PID, sleeps 200ms, and starts a new process. The old process may not have exited in 200ms, leaving two router processes fighting over the same audio device. There is no `waitpid()` or process-exit verification.

4. **No heartbeat or health check**: There is no mechanism to verify that the router subprocess (`djm_router.py`) is still alive and processing audio during a transition. If it crashes silently (USB device disconnected, ALSA/CoreAudio error), the PID file still exists, `router_running()` returns True, but audio is not flowing.

5. **Volume ramp precision during `scan-bpm`**: The `command_scan_bpm` function cycles through every track, clicking to select it, playing it for N seconds, analyzing it, then restoring the original. If the tab is assigned to a live DJM output, the audience hears rapid track-switching. The code sets volume to 0 during this (line 358-369 in `choose_role_track`) but the re-application of volume controls has the same TOCTOU risk described in F-02.

6. **`songbpm_search_page` follows redirects manually**: The `NoRedirectHandler` + manual `Location` header parsing (lines 587-617) is fragile — it doesn't handle relative redirects correctly (only checks `startswith("/")`), and doesn't handle 307/308 POST→GET semantics. A SongBPM infrastructure change could break all online BPM lookups silently.
