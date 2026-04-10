

# Findings

## 1. Effect-fade race: browser effect and Python fade run on independent clocks with no synchronization

**Severity:** High

**Evidence:** `command_preset` in `dj_tools.py:3118-3240` fires `run_effect()` (which injects JS via CDP and returns immediately), then does `time.sleep(args.lead_in)`, then calls `run_fade()`. The JS effect runs on the browser's `setInterval`/`setTimeout` clock; the fade runs either in-browser (simple fade) or in Python (bass-swap). There is no shared clock, no completion callback, and no way to confirm the effect actually started before the fade begins.

**Why it fails:** If CDP eval has even 200ms of latency (network, tab GC pause, YouTube DOM rebuild), the effect starts late but `time.sleep(lead_in)` has already been counting. With `lead_in=0.1` (transform-swap default from `preset_args_for_pairing:3092`), the fade begins before the effect is audible. The listener hears the volume ramp without the intended rhythmic gate or loop, making the transition sound like a broken crossfade. For `power-off-swap` the effect is a playback rate slowdown — if the fade completes before the rate ramp finishes, the outgoing track snaps from slow-motion to muted, producing an audible pitch discontinuity.

**Recommended fix direction:** After `run_effect()`, poll the browser for `window.__codexEffectTimer` existence or inject a start-confirmation flag, and only begin the lead-in countdown after confirmation. Alternatively, make the JS effect script itself trigger the fade start via a callback rather than relying on Python-side sleep.

---

## 2. `power-off` effect never resets `playbackRate`, leaving outgoing track at ~0.1x

**Severity:** High

**Evidence:** `effect_script("power-off")` at `dj_tools.py:3055-3068` ramps `element.playbackRate` down to `max(0.1, ...)` but the `clearInterval` fires when `progress >= 1` with no cleanup. There is no `setTimeout` or finish handler that restores `playbackRate` to 1.0. Compare with `loop-roll` which has `window.__codexEffectFinish` to restore state — `power-off` has no equivalent.

**Why it fails:** After the transition completes, the outgoing tab's media element is muted but still playing at 0.1x rate. If this tab is later reused as the "to" role in a subsequent transition, it will play at 0.1x speed. `run_fade` and `reapply_role_controls` set volume and muted state but never touch `playbackRate`. The track will sound extremely slow-pitched on the next transition until the user manually reloads the tab.

**Recommended fix direction:** Add a `__codexEffectFinish` timeout to the power-off script that resets `element.playbackRate = 1.0` after completion, mirroring the pattern used in `loop-roll`.

---

## 3. `run_fade` sleeps a fixed `seconds + 0.15` but the JS ramp uses `requestAnimationFrame` or `Date.now()` — tab throttling causes desync

**Severity:** Medium-High

**Evidence:** `run_fade` at `dj_tools.py:1622` does `time.sleep(seconds + 0.15)` then immediately applies final volumes. The JS `volume_ramp_script` (not shown but referenced) runs in-browser. Chrome throttles background tabs: `setInterval` minimum is 1000ms, `requestAnimationFrame` stops entirely.

**Why it fails:** If the "from" or "to" tab is not the active Chrome tab, the JS volume ramp will stall or run at 1/40th speed. Python sleeps the expected duration and then hard-sets final volumes, causing an abrupt jump from wherever the throttled ramp got to. For a 4-second crossfade, the listener might hear 3.5 seconds of silence from the incoming track (stuck at volume 0 due to throttled JS) followed by an instant snap to full volume.

**Recommended fix direction:** Either ensure both tabs are visible/active before fading (Chrome's `Page.bringToFront` via CDP), or implement the volume ramp Python-side with CDP `Runtime.evaluate` calls at each step rather than a single JS injection.

---

## 4. `infer_simple_transition_roles` tie-breaking always favors fading FROM direct

**Severity:** Medium

**Evidence:** `dj_tools.py:1656-1659` — when `direct_level >= routed_level`, the function returns `("direct", "routed")`. When both are at 1.0 (both playing, neither muted), or both at 0.0 (both silent), it always fades from direct to routed.

**Why it fails:** After a transition from direct→routed completes, if the user loads a new track on "direct" and calls `simple-transition` without explicit roles, both roles may have volume 1.0 briefly (before the previous state is fully cleaned up). The tie-break will try to fade from direct again — potentially fading out the track that just came in. The `>=` should probably check playback state (paused vs playing) or recency rather than just volume level.

**Recommended fix direction:** Break ties using additional signals: which role is actually producing audio (RMS sampling), which was most recently the "to" role, or which has been playing longer.

---

## 5. `bass_swap_transition` samples RMS during volume changes, corrupting the adaptive gain baseline

**Severity:** Medium

**Evidence:** `dj_tools.py:1747-1755` — within each step, the code sets volumes, sleeps `settle` (55% of step time), then calls `sample_role_rms`. But `set_role_volume` is a CDP call that takes non-deterministic time to execute, and the media element's actual output level changes asynchronously. The RMS sample captures audio during the volume transition, not at the settled level.

**Why it fails:** The adaptive gain correction at line 1760 (`correction = baseline_rms / smoothed_combined`) uses these corrupted RMS readings. If the sample captures a moment where outgoing volume is partially applied, the combined RMS reads low, correction goes high, and `adjusted_gain` spikes toward `max_gain`. This creates audible volume pumping — the gain overshoots, next sample reads high, correction drops, gain undershoots. The effect is a rhythmic volume wobble synced to the step rate rather than smooth constant-power blending.

**Recommended fix direction:** Sample RMS only after a full settle period that accounts for CDP round-trip time. Alternatively, sample before applying the current step's volume changes (measure the result of the previous step).

---

## 6. `command_assist` swallows all structure-plan exceptions, silently falling through to recommendation-based transition

**Severity:** Medium

**Evidence:** `dj_tools.py:2870-2898` wraps the entire structure-plan block in `try/except Exception as exc` and stores `{"error": str(exc)}` in `structure_plan`. Execution continues to the recommendation path. If `detect_transition_windows_between` raises, or the CDP seek fails, or `mapped_live_source_time` returns garbage, the user gets a fallback transition with no warning that the carefully-planned structure-aware transition was abandoned.

**Why it fails:** The user invokes `assist` expecting a structure-aware bass-swap at a specific phrase boundary. An intermittent CDP timeout causes an exception. The system silently falls through to `recommend_transition` which might choose a generic crossfade. The output JSON does contain `structure_plan: {"error": "..."}` but `"ok": true` is still set, and the transition has already executed — the user can't undo it mid-set.

**Recommended fix direction:** Separate recoverable errors (timing mismatch, no pairings) from hard errors (CDP failure, role not found). For hard errors, abort and let the user decide rather than executing an unplanned transition.

---

## 7. `phrase_wait_seconds` returns 0 when `remainder == 0`, missing the full phrase

**Severity:** Medium

**Evidence:** `dj_tools.py:2713` — `return phrase - remainder if remainder > 0 else 0.0`. The `else 0.0` means "if we're exactly on a phrase boundary, don't wait at all."

**Why it fails:** Due to floating-point imprecision, `current_time % phrase` is almost never exactly 0. But when it is (or is very close, like 1e-15), the function returns 0.0 instead of `phrase`. The caller in `command_assist:2913` then does `time.sleep(0.0)` and fires the transition immediately. If the DJ intended to start on the next phrase boundary, they get the current one — which may be a beat 1 that's already passed by the time the fade executes. More subtly, values like `remainder = 1e-14` pass the `> 0` check and return `phrase - 1e-14`, which is correct by luck but semantically fragile.

**Recommended fix direction:** Use a small epsilon: `if remainder > 0.01: return phrase - remainder; else: return phrase` — if we're within 10ms of a boundary, wait for the next one.

---

## 8. `djm_autofade.py` fade never terminates — output callback runs forever after fade completes

**Severity:** Medium

**Evidence:** In `route_and_fade`, after starting the fade, the main thread enters `while True: time.sleep(1.0)` (line ~235). The output callback keeps running. When `progress >= 1.0`, `gain_a = 0, gain_b = 1.0` — this is correct. But the streams never close, input A keeps being captured and mixed at gain 0 indefinitely, consuming CPU and holding the audio device.

**Why it fails:** The script is meant to be killed with Ctrl+C, but if launched as a subprocess by `dj_tools.py` or via `nohup`, it will hold the audio devices open forever. This blocks other tools from opening the same BlackHole/DJM devices. The `signal.signal(signal.SIGHUP, signal.SIG_IGN)` at line ~218 makes it actively resistant to being cleaned up by terminal hangup.

**Recommended fix direction:** After `fade_state.duration` has elapsed, close the streams and exit. The infinite loop should have a completion check: `if time.monotonic() - fade_state.start_time > fade_state.duration + 2.0: break`.

---

## 9. `choose_live_transition_pairing` fallback accepts pairings up to 2 seconds in the past

**Severity:** Low-Medium

**Evidence:** `dj_tools.py:2740` — `elif delta >= -2.0` puts pairings whose boundary has already passed (up to 2 seconds ago) into the fallback list. The chosen pairing gets `wait_seconds = max(0.0, ...)` which clamps negative values to 0.

**Why it fails:** A pairing with `delta = -1.8` means the ideal transition point was 1.8 seconds ago. The transition fires immediately at `wait_seconds = 0`, but the musical phrase has moved on. For a bass-swap, the incoming track's cue point (`target_entry_seconds`) was calculated for a moment that's now past — the seek will place the incoming track at the wrong phrase position relative to the outgoing track. The resulting mix will be off-phrase by up to 2 seconds.

**Recommended fix direction:** When using a past-boundary pairing, adjust `target_entry_seconds` forward by `abs(delta)` to compensate for the elapsed time, or reduce the -2.0 tolerance to something tighter like -0.5.

---

## 10. `mapped_live_source_time` ratio check allows 0.67-1.5x, which is too wide for structure alignment

**Severity:** Low-Medium

**Evidence:** `dj_tools.py:2774` — `if 0.67 <= ratio <= 1.5` accepts the mapping. A ratio of 0.67 means the analyzed file is 2/3 the duration of what's playing — likely a different version or edit.

**Why it fails:** If the analyzed structure has "outro starts at 180s" but the live track is a 270s extended mix (ratio = 0.67), the mapped time `live_current_time * 0.67` places the structure boundaries at wrong positions. A bass-swap cued to "the outro" fires during a verse. The 1.5x case is equally bad — an analyzed 5-minute track matched to a 3:20 radio edit means structure points overshoot the actual track end.

**Recommended fix direction:** Tighten the ratio to 0.9-1.1, or better, validate by checking that key structure boundaries (intro end, outro start) exist within the live track's actual duration.

---

# Residual Risks

1. **CDP latency is unmonitored.** Every transition assumes CDP `eval` calls complete in negligible time. Under Chrome memory pressure or with many open tabs, CDP round-trips can spike to 500ms+. No function measures or logs CDP latency, so degradation is invisible until transitions sound wrong.

2. **No mutual exclusion on transitions.** If two `command_assist` or `command_preset` calls run concurrently (e.g., user double-clicks, or a cron-triggered assist overlaps a manual one), both will manipulate volumes, router control, and queue locks simultaneously. `write_router_control` and `set_role_volume` have no locking — the result is interleaved volume/gain states.

3. **`write_router_control` partial writes.** The bass-swap loop calls `write_router_control` twice per step (once for low_gain, once for adjusted gain+low_gain). If the router process reads the control file between these two writes, it sees an inconsistent state (new low_gain with old gain). This can cause a single-step volume glitch.

4. **Tempo estimation in `djm_autofade.py` uses autocorrelation on 8-24 seconds of audio.** For tracks with tempo changes, buildups, or breakdowns, the BPM estimate can be wrong by a factor of 2 (half-time/double-time). The `playbackRate` adjustment then makes the incoming track play at 50% or 200% of the correct speed, and the fade duration calculation is correspondingly wrong.

5. **The `transform` effect's gate frequency is fixed at `gate_ms` intervals regardless of track BPM.** A 125ms gate at 128 BPM gates at ~3.8 gates/beat, which won't align musically. At 140 BPM the alignment is different. The effect sounds mechanical rather than musical because it's tempo-unaware.
