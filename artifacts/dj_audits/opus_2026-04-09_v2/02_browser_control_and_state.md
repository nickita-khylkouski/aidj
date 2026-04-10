

# Findings

## 1. WebSocket Connection Leaked on Every `eval()` Call

**Severity:** High

**Evidence:** `chrome_audio_split.py`, `ChromeCDP.eval()` — a new `create_connection()` is opened per call, and `ws.close()` only executes on the happy path (when the matching `id` response arrives). If the loop receives a malformed message, or `json.loads` throws, or the WebSocket drops, `ws.close()` is never called.

**Why it fails:** During crossfade/staged-mix, `eval()` is called `2 × steps` times (64–96 calls for defaults). Each leaked socket holds a file descriptor and a TCP connection to Chrome's debugger. Under sustained use (multiple transitions in a set), this exhausts file descriptors or hits Chrome's per-target connection limit, causing `ConnectionRefusedError` mid-transition — an audible glitch with no recovery path.

**Recommended fix direction:** Use `try/finally` or a context manager around the WebSocket. Better: keep a persistent connection per target instead of opening/closing per eval.

---

## 2. No Request ID Isolation — Concurrent Evals Will Cross-Talk

**Severity:** High

**Evidence:** `ChromeCDP.eval()` hardcodes `request_id = 1`. The recv loop filters on `message.get("id") != request_id`.

**Why it fails:** If two threads or async paths ever call `eval()` on the same target simultaneously (e.g., a future parallel crossfade), both send `id: 1` and both wait for `id: 1`. The first response unblocks whichever recv loop reads it; the other hangs forever or picks up the wrong result. Even single-threaded, if Chrome sends an event before the response, the loop correctly skips it — but if Chrome batches a response from a *prior leaked connection* (see Finding 1), the id collision causes silent wrong-result consumption.

**Recommended fix direction:** Use a monotonically increasing or random request ID per call.

---

## 3. `setup-ytm` Tab Selection Is Order-Dependent and Fragile

**Severity:** Medium

**Evidence:** `command_setup_ytm()` opens N new tabs, waits a flat `args.wait_seconds`, then takes `pages[-len(args.devices):]` — the *last* N pages from `select_music_pages()`.

**Why it fails:** The ordering of `/json/list` is not guaranteed by the CDP spec and varies across Chrome versions. If Chrome returns pages in creation order, stale pre-existing YouTube Music tabs sort before new ones and the slice works. If Chrome returns them in MRU or arbitrary order, the slice grabs the wrong tabs. Additionally, `time.sleep(args.wait_seconds)` is a fixed wait with no readiness check — if a tab hasn't loaded YouTube Music's player DOM in 5 seconds (slow network, consent screen, ad interstitial), the subsequent `set_sink_script` runs against an incomplete page and silently returns `mediaCount: 0`.

**Recommended fix direction:** Track the target IDs returned by `new_tab()` and use those directly instead of relying on list ordering. Poll for DOM readiness (media element presence) rather than sleeping a fixed duration.

---

## 4. `queue_lock_script` Click-and-Check Loop Has a Race Window

**Severity:** Medium

**Evidence:** `queue_lock_script()` → `forceState()`: clicks a button, sleeps 120ms, then re-reads the label. The loop runs up to 4 attempts.

**Why it fails:** YouTube Music's repeat button cycles through three states (Repeat Off → Repeat All → Repeat One → Repeat Off). The `forceState` predicate wants "Repeat off". If the initial state is "Repeat One", one click moves to "Repeat Off" — correct. But if the initial state is "Repeat All", one click moves to "Repeat One", and the 120ms sleep may not be enough for the ARIA label to update, so the predicate still fails, triggering another click that overshoots back to "Repeat Off" on attempt 2 — or to "Repeat All" if the label updated late. The 4-attempt cap means this is not guaranteed to converge: the final state depends on exact timing of YouTube Music's UI thread vs. the 120ms sleep. A missed convergence means shuffle or repeat stays enabled, causing the queue to play out of order during a live set.

**Recommended fix direction:** Read the current state *before* clicking to determine how many clicks are needed (modular arithmetic on the state cycle) rather than blind click-and-check.

---

## 5. `resolve_roles()` Silently Overwrites Duplicate Role Assignments

**Severity:** Medium

**Evidence:** `resolve_roles()` iterates all music pages and writes `roles[role] = (page, status)`. If two tabs are both classified as `"direct"`, the last one wins silently.

**Why it fails:** After a failed setup or manual tab duplication, two tabs may carry the same sink label. Every downstream function (`set_role_volume`, `choose_role_track`, `ensure_role_playing`) operates on whichever tab happened to be enumerated last. The other tab continues playing at its previous volume/rate, causing an unintended audio double that the operator cannot diagnose from the JSON output (which only shows one tab per role).

**Recommended fix direction:** Detect duplicate role assignments and either error or return all matches so the caller can disambiguate.

---

## 6. `choose_role_track` Uses Stale Volume/Rate from Pre-Click Status

**Severity:** Medium

**Evidence:** `choose_role_track()` reads `status.get("volume")` and `status.get("playbackRate")` from the status captured *before* clicking the track (`roles[role]` from `resolve_roles`). After clicking, it calls `reapply_role_controls` with those old values.

**Why it fails:** If the volume or rate was changed between the last `resolve_roles()` call and the `choose_role_track()` call (e.g., by a concurrent crossfade or manual intervention), the reapply overwrites the current state with stale values. During a live mix, this manifests as a sudden volume jump or rate snap on the incoming track.

**Recommended fix direction:** Re-read status immediately before capturing volume/rate for reapply, or pass explicit target values instead of inferring them from prior state.

---

## 7. `find_page_by_sink_label` Enumerates All Tabs Serially — O(n) CDP Round-Trips

**Severity:** Low

**Evidence:** `find_page_by_sink_label()` calls `cdp.eval(page, page_status_script())` for every music page until it finds a match.

**Why it fails:** Each `eval()` opens a WebSocket, sends JS, waits for execution, and closes. With many tabs open (browsing session with 10+ YouTube tabs), this adds hundreds of milliseconds of latency to what should be a lookup. During time-critical operations (seeking to a cue point before a transition), this delay can cause a missed beat.

**Recommended fix direction:** Cache role-to-page mappings or use the in-memory `window.__codexAudioControlState` label without full status evaluation.

---

## 8. `set_sink_script` Uses Fragile String Replacement to Inject Play Logic

**Severity:** Low

**Evidence:** `set_sink_script()` calls `persistent_audio_control_script(...).replace("return {", ...)` to splice in a play-button click and a `window.__codexDesiredSink` assignment.

**Why it fails:** This is a raw string replace on generated JavaScript. If `persistent_audio_control_script` ever changes to include another `return {` before the target one (e.g., in an error path), the replace hits the wrong location, producing syntactically valid but semantically wrong JS — the play click fires in the wrong branch or the desired sink is set before validation. This is a maintenance trap.

**Recommended fix direction:** Add explicit hook points (a callback parameter or a post-apply hook) to `persistent_audio_control_script` instead of patching generated source strings.

---

## 9. `MutationObserver` + `setInterval` Double-Application Creates Transient Audio Glitches

**Severity:** Low

**Evidence:** `persistent_audio_control_script()` installs both a `MutationObserver` that calls `apply()` on added nodes AND `applyAll()` on every mutation, plus a 1-second `setInterval` that calls `applyAll()`.

**Why it fails:** When YouTube Music replaces its `<video>` element (track change), the MutationObserver fires and calls both `apply(newNode)` and `applyAll()`. The `setSinkId()` call is async; if the interval fires during the pending `setSinkId`, it calls `setSinkId` again on the same element concurrently. Chrome's `setSinkId` implementation may reject the second call or produce a brief audio route flicker (audio briefly goes to default output then back). During a live set with headphone cue monitoring, this is a momentary bleed of the wrong track into the wrong output.

**Recommended fix direction:** Guard `setSinkId` with a per-element in-flight flag, or debounce `applyAll` calls.

---

## 10. `crossfade` / `staged-mix` Timing Drift Accumulates Over Steps

**Severity:** Low

**Evidence:** Both `command_crossfade()` and `command_staged_mix()` use `time.sleep(duration / steps)` between steps, but each step also includes two `cdp.eval()` calls whose latency is not accounted for.

**Why it fails:** Each eval takes 20–100ms (WebSocket open + JS execution + close). Over 48 steps, this adds 1–5 seconds to the intended transition duration. A 12-second staged mix actually takes 13–17 seconds. For beat-matched transitions, this drift means the mix completes on the wrong beat, breaking the musical phrase alignment.

**Recommended fix direction:** Use wall-clock time to compute the current progress at each step rather than sleeping a fixed interval.

---

# Residual Risks

1. **Chrome CDP authentication:** The code assumes unauthenticated localhost CDP access. If Chrome is launched without `--remote-debugging-port` or with `--remote-allow-origins` restrictions, all operations fail silently (HTTP connection refused misread as "no tabs found").

2. **YouTube Music DOM stability:** Every selector (`ytmusic-player-bar`, `.play-pause-button`, `.repeat`, `.shuffle`, `ytmusic-responsive-list-item-renderer`) is coupled to YouTube Music's internal DOM structure, which ships updates weekly. A single class rename breaks queue locking, transport control, or track selection with no fallback.

3. **`getUserMedia({audio:true})` permission prompt:** The `outputs_script()` and `persistent_audio_control_script()` both call `getUserMedia` to unlock `enumerateDevices`. If the Chrome profile hasn't pre-granted microphone permission, this triggers a user-visible permission dialog that blocks the async script indefinitely, hanging the `eval()` WebSocket and stalling the entire tool.

4. **No error propagation from `setSinkId` failures:** The `apply()` function catches `setSinkId` errors with `console.warn` and continues. If the target audio device is disconnected (USB DAC unplugged), audio silently falls back to the default output — which in a DJ context means the wrong track plays through the PA system.

5. **Single-threaded crossfade atomicity:** Volume changes to the two tabs in a crossfade are sequential (`eval` on page_from, then `eval` on page_to). There is a 20–100ms window where one tab is at the new volume and the other is still at the old volume, creating a momentary loudness bump or dip on every step. Over an equal-power curve designed to maintain constant loudness, this defeats the purpose of the curve shape.
