Now I have enough understanding of the codebase. Let me produce the audit report.

---

# DJ Tooling Stack — Technical Audit Report

## Findings

### F-01: BPM Autocorrelation Confidence Metric Is Ratio-to-Second-Best, Not a Real Confidence

**Severity:** High (DSP / statistical)

**Evidence:** `scripts/djm_autofade.py:77-78`, `scripts/chrome_audio_split.py:426-429` — both `estimate_tempo` implementations compute confidence as `best_corr / second_best_corr`.

**Why it fails:** This ratio measures peak *sharpness* relative to a neighboring lag, not the reliability of the estimate. Two failure modes:

1. When the true BPM is near the octave boundary (e.g., 82 vs 164 BPM), the autocorrelation peak at half-tempo will be almost as large, producing confidence ~1.0 even though the correct period is ambiguous.
2. Broadband noise with a single spurious peak yields a confidence >> 1.0 (could be 5+), which the code treats as "very confident" — but it's just the absence of *any other* rhythmic structure.
3. The `sorted_corr[-2]` in `djm_autofade.py:77` grabs the second-largest value across *all* lags, not the second-highest distinct peak. Adjacent lags around the best lag will have nearly identical values (because autocorrelation is smooth), so `second` ≈ `best` and confidence will hover near 1.0 regardless of signal quality.

**Recommended fix direction:** Use a proper peak-picking algorithm (scipy `find_peaks` with prominence), then compute confidence as `peak_prominence / median_corr` or use the harmonic product spectrum approach to disambiguate octave errors.

---

### F-02: Autofade Tempo Matching Ignores Octave Ambiguity in Rate Adjustment

**Severity:** High (operational — audible train wreck)

**Evidence:** `scripts/djm_autofade.py:243-246`
```python
desired_rate = max(
    1.0 - max_rate_adjust,
    min(1.0 + max_rate_adjust, tempo_a.bpm / tempo_b.bpm),
)
```

**Why it fails:** If track A is detected at 128 BPM and track B is at 64 BPM (a legitimate octave error — see F-01), the ratio is 2.0, which gets clamped to 1.05 (with default `max_rate_adjust=0.05`). The incoming track now plays 5% faster instead of the required 100% faster. The `normalize_bpm_pair` function exists in `dj_tools.py:2246` for exactly this purpose, but `djm_autofade.py` does not use it.

**Recommended fix direction:** Apply `normalize_bpm_pair` (or equivalent octave folding: try `a`, `a*2`, `a/2` against same for `b`) before computing the rate ratio.

---

### F-03: `estimate_tempo` Phase-Grid Search Has O(n) Complexity per Offset and Can Lock Beat Grid to Noise

**Severity:** Medium (DSP)

**Evidence:** `scripts/djm_autofade.py:80-97`

**Why it fails:** The phase search iterates `phase_candidates` offsets (up to the full beat period in onset-envelope samples, i.e. ~150 at 200 Hz env_rate for 80 BPM). For each, it evaluates `np.arange(0, env.size, period)` — typically hundreds of beat positions. The computational cost is manageable, but the score is `env[indices].sum()` — a raw sum of onset energy at predicted beat positions with no normalization by count. Longer tracks will have more beat positions and therefore higher absolute scores, but the phase offset itself is what determines the winner. The real problem: if the onset envelope has a single loud transient near the beginning, it dominates every offset that happens to land near it. The "best phase" will be biased toward that transient rather than the actual rhythmic grid.

The resulting `next_beat_delay` is used to time the start of the crossfade (`djm_autofade.py:261`). A wrong phase means the fade starts off-beat.

**Recommended fix direction:** Normalize the phase score by the number of beat positions evaluated. Consider using `librosa.beat.beat_track` or a proper phase-locked loop instead of manual autocorrelation + grid search.

---

### F-04: `bass_pattern_alignment` Normalization Destroys DC Offset Information, Inflating Scores for Silent Regions

**Severity:** Medium (scoring logic)

**Evidence:** `scripts/dj_tools.py:980-1015` — `_normalize_pattern` mean-centers then L2-normalizes.

**Why it fails:** Two silent regions (all zeros) produce `energy <= 1e-9`, resulting in all-zero normalized patterns. The dot product of two all-zero patterns is 0.0 — which is correct. But a *nearly* silent region (e.g., [0.001, 0.002, 0.001, 0.002]) gets mean-centered to [-0.0005, 0.0005, -0.0005, 0.0005] and then L2-normalized to a unit-energy signal. This now has the same scoring weight as a loud, well-defined bass pattern. Two quiet-but-slightly-varying regions can produce alignment scores near 1.0, tricking the transition scorer into recommending a "bass-swap" on sections that have no meaningful bass.

**Recommended fix direction:** Gate the alignment: if the RMS of the raw pattern is below a threshold (e.g., 0.05 of the track's reference low RMS), return score 0.0. The pattern must have enough actual bass energy to be meaningful before alignment is computed.

---

### F-05: `analyze_media_script` BPM Estimation Runs at ~20 Hz Sample Rate, Making the Nyquist Limit 10 Hz = 600 BPM, But Practical Jitter Pushes It Below 170 BPM

**Severity:** Medium (DSP / measurement)

**Evidence:** `scripts/chrome_audio_split.py:342-451` — `estimateBpm` uses `sampleRate = 1000 / intervalMs` where `intervalMs = 50` by default → 20 Hz effective rate.

**Why it fails:** The minimum lag for 170 BPM at 20 Hz is `floor(20 * 60 / 170) = 7` samples. Autocorrelation with only 7 samples per period has extremely poor frequency resolution — a single-sample error at the peak corresponds to a BPM shift of `60 * 20 / 7 - 60 * 20 / 8 = 171.4 - 150.0 = 21.4 BPM`. The code reports BPM to multiple decimal places, but the actual resolution is ~10-20 BPM depending on the true tempo.

Additionally, `setTimeout(resolve, intervalMs)` in a browser is subject to minimum-4ms throttling and tab-level scheduling jitter. The actual sample rate is non-uniform and lower than 20 Hz, degrading accuracy further.

**Recommended fix direction:** Reduce `interval_ms` to 10-15ms (the code already accepts it as a parameter). More importantly, use parabolic interpolation around the autocorrelation peak to achieve sub-sample lag resolution. Or better: compute BPM from the FFT of the onset/flux envelope, which has well-defined frequency resolution.

---

### F-06: `StereoFx` 3-Band EQ Produces Negative-Energy Mid Band Under Certain Gains

**Severity:** Medium (DSP)

**Evidence:** `scripts/djm_router.py:159-182` (scipy path) and `scripts/djm_router.py:184-201` (fallback path).

**Why it fails:** The mid band is computed as `mid = x - low - high`. Because `low` and `high` are both derived from independent first-order IIR filters with different cutoffs, their sum is not guaranteed to equal `x` — it depends on the signal's frequency content. For signals with energy concentrated near the crossover frequencies (180 Hz, 2400 Hz), the two filters may overlap, causing `low + high > x` and thus `mid < 0`. This is then multiplied by `mid_gain`, potentially producing inverted-phase audio that partially cancels the other bands.

The fallback (non-scipy) path has the same issue, plus it processes sample-by-sample in Python, which will cause audible underruns at 48 kHz.

**Recommended fix direction:** Use complementary Linkwitz-Riley filters (second-order or fourth-order) which guarantee that the bands sum to unity. The `scipy` path could use `scipy.signal.sosfilt` with properly designed complementary crossover filters.

---

### F-07: Race Between `maybe_reload_control` File I/O and Audio Callback Thread

**Severity:** Medium (race condition)

**Evidence:** `scripts/djm_router.py:245-270` — `maybe_reload_control()` is called inside the PortAudio callback, which runs on a high-priority audio thread.

**Why it fails:** `control_path.stat()` and `control_path.read_text()` perform blocking file I/O on the audio callback thread. This can cause:

1. Priority inversion if the filesystem blocks (e.g., disk sleep, spotlight indexing).
2. Truncated JSON reads if `write_router_control` (`dj_tools.py:1861-1883`) writes non-atomically (which it does — `path.write_text()` is not atomic on macOS).
3. Audio underruns/glitches because the callback exceeds its deadline.

The 0.5-second polling guard reduces frequency but does not eliminate the problem — a single long disk seek is enough.

**Recommended fix direction:** Move control file polling to a separate thread that updates a lock-protected or atomic reference. The callback should only read from an in-memory cache.

---

### F-08: `StereoBuffer.read()` Silently Returns Zeros When the Producer Falls Behind

**Severity:** Medium (operational — silent audio dropouts)

**Evidence:** `scripts/djm_blend.py:96-110`

**Why it fails:** If the input stream is slower than the output stream (different clocks, USB jitter, device drift), `read()` returns a buffer zero-padded for the remaining frames. No warning is logged. This manifests as periodic clicks/silence during bass swaps or crossfades, which are indistinguishable from mixing artifacts. The `max_chunks=256` limit (line 79) also means that if the producer bursts chunks faster than the consumer can read them, older chunks are silently dropped (`popleft` on line 93 with `_offset = 0`), introducing a discontinuity.

**Recommended fix direction:** Log a warning on both underrun (zero-padding) and overrun (chunk drop). Consider using a ring buffer with a configurable target latency and a drift-correction mechanism.

---

### F-09: Reward Score Formula Has Asymmetric Weighting That Penalizes Dips More Than Overshoots, But Dips Are Perceptually Less Harmful

**Severity:** Medium (scoring/reward logic)

**Evidence:** `scripts/dj_tools.py:1898-1927`
```python
reward = max(0.0, 100.0 - 55.0 * mean_abs_error - 30.0 * dip_penalty - 20.0 * overshoot_penalty)
```

**Why it fails:** `mean_abs_error` already contains the dip penalty implicitly (errors from ratios < 1.0). Adding `dip_penalty` double-counts dips. A transition that dips 20% below baseline receives: `55 * 0.2 + 30 * 0.2 = 17 points penalty`. A transition that overshoots 20% above baseline receives: `55 * 0.2 + 20 * 0.2 = 15 points penalty`. In practice, overshoots cause clipping and distortion on a mixer operating near 0 dBFS, while dips are a normal part of equal-power crossfading. The weighting is backward.

Additionally, `dip_penalty` and `overshoot_penalty` are computed as `sum(max(0, ...)) / len(ratios)`, which means they are averages over *all* telemetry points. A brief deep dip (e.g., 0.5x for one sample) is diluted across 15+ points and barely registers.

**Recommended fix direction:** Remove the double-counting of dips in `mean_abs_error` vs `dip_penalty` (one or the other, not both). Weight overshoots more heavily than dips. Consider using the *maximum* dip/overshoot rather than the mean to catch brief but severe level discontinuities.

---

### F-10: `key_compatibility_score` Ignores Major/Minor Mode, Treating Am and C as Different Keys

**Severity:** Medium (music theory)

**Evidence:** `scripts/dj_tools.py:1447-1467`

**Why it fails:** The function reduces keys to pitch classes (0-11) and checks chromatic distance. A minor and its relative major (e.g., Am and C, which share the same key signature) get `delta = 3`, which falls into the "distant key" bucket (score 0.0). In practice, Am → C or Cm → Eb are among the most natural DJ transitions. Similarly, parallel keys (e.g., C major → C minor) get `delta = 0` (score 1.0), which is reasonable but incomplete without mode data.

The SongBPM data source only provides a pitch class string like "G#/Ab" with no major/minor indicator, so mode information is unavailable. This means the key scoring is fundamentally limited to chromatic distance.

**Recommended fix direction:** Acknowledge the limitation in the scoring — reduce the key_score weight in `score_candidate` (currently 0.2 of 100 points) since it's unreliable without mode data. Alternatively, expand the "compatible" set to include relative major/minor distances: delta ∈ {3, 4, 8, 9} should get at least partial credit (0.3-0.5).

---

### F-11: `playlist_index.json` Contains Conflicting BPM Values Between Online and Local Scan

**Severity:** Medium (data quality)

**Evidence:** `artifacts/dj/house_playlist_index.json` — record 0: `online.metrics.bpm = 124`, `local_scan.bpm.bpm = 109.09`

**Why it fails:** `metric_bpm()` (`dj_tools.py:769-790`) prefers the online value when `status == "ok"`, but for this record `status == "low-confidence"`, so it falls through to `local_scan.bpm.bpm = 109.09`. For other records, the online BPM is used. This creates a mixed-source BPM column where some values come from the curated SongBPM database (which reports the canonical BPM, typically in the 120-128 range for house) and others from a 2-second browser-side autocorrelation estimate. A 109 BPM estimate for "Firework (Alesco Remix)" — a house remix — is almost certainly an octave error (the true BPM is likely ~124 or ~128, and 109 ≈ 128/1.17 doesn't even fold cleanly).

The `score_candidate` function then uses `normalize_bpm_pair` which tries octave folding, but 109 doesn't fold to 124 under the `{0.5, 1.0, 2.0}` multiplier set.

**Recommended fix direction:** Add a `1.5` multiplier to `normalize_bpm_pair` to catch 2/3 and 3/2 tempo relationships. Flag records where online and local BPMs disagree by more than 10% and re-scan with a longer analysis window (the current `local_scan` uses only 2 seconds of audio).

---

### F-12: `djm_autofade.py` Crossfade Uses Wall-Clock Time Inside Audio Callback, Not Sample-Accurate Timing

**Severity:** Medium (timing drift)

**Evidence:** `scripts/djm_autofade.py:203-209`
```python
now = time.monotonic()
progress = min(1.0, max(0.0, (now - fade_state.start_time) / fade_state.duration))
gain_a = math.cos(progress * (math.pi / 2.0))
```

**Why it fails:** `time.monotonic()` has microsecond resolution on macOS but the audio callback runs every `blocksize / samplerate` seconds (256/48000 ≈ 5.3ms). The callback's wall-clock execution time drifts from the audio timeline due to buffering, scheduling jitter, and USB transport latency. For a 16-beat fade at 128 BPM (7.5 seconds), the accumulated drift can be 10-50ms — enough to shift the fade curve by a beat fraction and cause a perceptible loudness bump at the transition midpoint.

The same issue exists in `djm_blend.py:184-189`.

**Recommended fix direction:** Use the audio stream's sample counter (available via `time_info` in the PortAudio callback) to compute progress. This keeps the fade curve locked to the audio clock.

---

### F-13: `onset_envelope` in `djm_autofade.py` Uses First-Order Differencing, Missing Kick Onsets That Are Not Transients

**Severity:** Low-Medium (DSP)

**Evidence:** `scripts/djm_autofade.py:26-43`
```python
diff = np.diff(mono, prepend=mono[0])
env = np.abs(diff)
```

**Why it fails:** First-order differencing is a high-pass filter that emphasizes high-frequency transients. It misses sub-bass kick drums (which have slow attack times and most energy below 100 Hz) and synth stabs that have gradual onsets. For house music, the kick is the primary rhythmic anchor, and missing it means the tempo estimate is driven by hi-hats and claps instead — which may have different accent patterns (e.g., a swung hat pattern will confuse the autocorrelation).

**Recommended fix direction:** Use spectral flux (difference of consecutive STFT magnitude frames, half-wave rectified) or sub-band onset detection focused on the 40-200 Hz range.

---

### F-14: `djm900ctl.py` `play_test_sound` Unconditionally Sets macOS Volume to 100%

**Severity:** Low (operational — physical safety)

**Evidence:** `scripts/djm900ctl.py:171-173`

**Why it fails:** `osascript -e "set volume output volume 100"` maxes out the system volume before playing a sound. If the system output is routed through a high-powered PA system or studio monitors, this could produce a dangerously loud transient. The function is accessible via CLI (`play-test-sound` subcommand) and could be invoked accidentally.

**Recommended fix direction:** Remove the volume set, or at minimum save and restore the previous volume level. Better: accept a `--volume` parameter with a safe default.

---

### F-15: `write_router_control` Is Not Atomic — Concurrent Reads See Partial JSON

**Severity:** Low (race condition)

**Evidence:** `scripts/dj_tools.py:1861-1883` — uses `control_path.write_text(json.dumps(payload))` which is not atomic on POSIX.

**Why it fails:** `write_text` opens the file, truncates it, then writes. If `maybe_reload_control` in `djm_router.py` reads the file between truncation and write completion, it gets empty or partial JSON and prints a warning. This happens during `run_bass_swap_transition` which calls `write_router_control` rapidly in a loop (every step — up to 20+ times over ~10 seconds).

**Recommended fix direction:** Write to a temporary file in the same directory, then `os.rename()` to the target path. Rename is atomic on the same filesystem.

---

### F-16: `score_candidate` Weights Sum to Only 1.0 If All Bonuses Fire, But Bonuses Are Additive and Can Exceed Documented Scale

**Severity:** Low (scoring)

**Evidence:** `scripts/dj_tools.py:1528`
```python
total = 100 * (0.7 * bpm_score + 0.2 * key_score + 0.05 * dance_score + 0.03 * title_bonus + 0.02 * remix_bonus)
```

**Why it fails:** The weights sum to `0.7 + 0.2 + 0.05 + 0.03 + 0.02 = 1.0`, but `title_bonus` can be at most 0.1 (not 1.0) and `remix_bonus` is 0.05 (not 1.0). So the maximum possible score is `100 * (0.7 * 1.0 + 0.2 * 1.0 + 0.05 * 0.1 + 0.03 * 0.1 + 0.02 * 0.05) = 100 * 0.909 = 90.9`, not 100. This means no candidate can ever score above ~91, which is fine internally but misleading if the score is presented to the user as a percentage.

**Recommended fix direction:** Either normalize the sub-scores to [0, 1] before weighting, or document that the scale tops out at ~91 and the score is ordinal, not a percentage.

---

### F-17: `detect_transition_windows_between` Composite Score Has Unbounded Range Due to Additive Terms

**Severity:** Low (scoring)

**Evidence:** `scripts/dj_tools.py:1260-1270`

**Why it fails:** The composite score adds:
- `0.42 * outgoing_score` (can be > 2.0 for strong valleys)
- `0.48 * incoming_score` (can be > 2.0 for strong intros)
- `0.3 * bass_alignment + 0.26 * kick_alignment` (both [0, 1])
- `handoff_bonus` (up to 0.7)
- `0.35 * bpm_score + 0.15 * key_score` (both [0, 1])
- minus penalties

The score has no defined range and is not comparable across track pairs with different dynamic ranges. A track pair where both tracks have extreme valley/intro dynamics could produce scores 3x higher than a pair of flat tracks, even if the flat-track transition would sound fine.

**Recommended fix direction:** Normalize `outgoing_score` and `incoming_score` per-track (e.g., rank-normalize within the top-8 windows) before combining into the pair score.

---

## Residual Risks

1. **Browser-side DSP timing is fundamentally unreliable.** All in-browser audio analysis (`analyze_media_script`, `estimateBpm`) depends on `setTimeout` and `requestAnimationFrame`, which are throttled when tabs are backgrounded. Chrome may suspend or deprioritize the audio thread for a background tab, causing silent measurement gaps. There is no way to detect this from within the page script.

2. **No sample-accurate synchronization between the two Chrome tabs.** The fade and bass-swap transitions coordinate two separate browser audio pipelines via sequential HTTP/WebSocket commands. Each command incurs 5-50ms of round-trip latency, and the two tabs have independent audio clocks. True beat-locked mixing (as expected by the `bass_pattern_alignment` scoring) requires sub-millisecond accuracy that this architecture cannot deliver.

3. **USB audio device enumeration is name-based and fragile.** All scripts use substring matching (`"DJM-900nexus"`, `"BlackHole 2ch"`) to find devices. macOS can append suffixes like `(2)` when a device is re-enumerated, or CoreAudio aggregates may change the name. A name mismatch at runtime is a hard failure with no recovery path.

4. **SongBPM scraping is brittle and unversioned.** The HTML regex parsing in `extract_songbpm_metrics` (`dj_tools.py:556-578`) will silently break on any markup change. There is no integration test or health check, so failures surface as `status: "not-found"` in the index — indistinguishable from genuinely unknown tracks.

5. **The loudness telemetry baseline is captured from a single role's RMS over 5 × 0.18s windows.** This 0.9s total sample may land on a quiet passage, a breakdown, or a vocal section. The resulting `baseline_rms` then anchors the entire reward calculation. A bad baseline produces a reward score that bears no relationship to transition quality.
