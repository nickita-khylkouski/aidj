# Audit Report: DSP, BPM Analysis, Structure Detection & Scoring Logic

## Findings

### 1. BPM Source Conflict — Online vs Local Scan Disagree Silently

**Severity:** High

**Evidence:** `metric_bpm` (dj_tools.py:769-790) prioritizes online BPM over local_scan BPM unconditionally. In the playlist index, record 0 ("Firework Alesco Remix") has online BPM 124 with `status: "low-confidence"` and `match_score: 0.336`, while local_scan reports BPM 109 with confidence 1.09. Record 15 ("nobody's business sped up") has online BPM 109 but local_scan BPM 100 — a sped-up version matched to the original.

**Why it fails:** `metric_bpm` checks `online.status == "ok"` before using online BPM, so low-confidence entries fall through to local_scan. But when `status == "ok"` and the online source matched the *wrong version* of a track (original vs remix, original vs sped-up), the online BPM is silently trusted. Record 8 ("Solo Seeb Remix") has online BPM 116 (low-confidence, falls through) but local_scan BPM 120 — if the status were "ok", the wrong BPM would propagate into all transition scoring. There is no cross-validation between sources. The `match_score` threshold of 0.72 in `resolve_online_track_metadata` (line 703) does not prevent this because `match_score` measures title/artist text similarity, not BPM accuracy.

**Recommended fix direction:** When both online and local_scan BPM exist, flag discrepancies > 3 BPM. Prefer local_scan for remixes/edits where the online source likely matched the original. Consider a weighted average or confidence-based selection.

---

### 2. `bass_pattern_alignment` Uses Dot Product Without Proper Normalization — Not a Correlation

**Severity:** High

**Evidence:** `bass_pattern_alignment` (dj_tools.py:991-1015) computes `sum(a * b) / len(aligned)`. The patterns are passed through `_normalize_pattern` (not shown), but the score computation is a mean dot product, not a Pearson correlation or cosine similarity.

**Why it fails:** If both patterns have high DC offset (e.g., both are consistently loud bass), the dot product will be high regardless of whether the *rhythmic patterns* actually align. Two flat bass patterns `[0.8, 0.8, 0.8, 0.8]` and `[0.9, 0.9, 0.9, 0.9]` would score ~0.72, identical to two perfectly syncopated patterns. The score rewards absolute energy, not pattern shape similarity. This directly feeds `detect_transition_windows_between` where `bass_alignment.score >= 0.18` gates the "bass-swap" transition type. A consistently loud track pair will always pass this gate regardless of rhythmic compatibility.

**Recommended fix direction:** Use Pearson correlation (subtract mean, divide by std) or cosine similarity to measure pattern *shape* alignment independent of absolute level.

---

### 3. `key_compatibility_score` Ignores Major/Minor Mode — Treats Am and C as Different Keys

**Severity:** High

**Evidence:** `key_to_pitch_class` (dj_tools.py:1447-1452) strips to pitch class by taking `key.split("/", 1)[0]` then uppercasing. `key_compatibility_score` (dj_tools.py:1455-1467) computes semitone distance. The playlist data contains keys like `"G♯/A♭"`, `"D"`, `"B"` — no major/minor annotation from SongBPM.

**Why it fails:** The function has no concept of relative major/minor. C major and A minor (relative pair, delta=3 semitones) score 0.0 ("distant key"). In the Camelot/Open Key system used by DJs, these are adjacent and fully compatible. Conversely, C major and C minor (parallel keys, delta=0) score 1.0 ("same key") but are harmonically more dissonant. Since SongBPM doesn't provide mode, and `key_compatibility_score` weights 0.15-0.20 in multiple scoring paths (`detect_transition_windows_between` line 1278, `score_candidate` line 1533), compatible transitions are being penalized while clashing ones pass.

**Recommended fix direction:** Implement Camelot wheel distance or at minimum treat delta 3 and 4 (relative major/minor) as compatible. If mode is unavailable, widen the compatibility window to acknowledge ambiguity rather than falsely penalizing.

---

### 4. `recommended_entry_seconds` Hardcodes 4/4 Time Signature

**Severity:** Medium

**Evidence:** Line 553: `seconds = (60.0 / bpm) * 4 * bars`. The `* 4` assumes 4 beats per bar. The playlist data includes `time_signature_beats` from SongBPM (all happen to be 4 in the sample), but `recommended_entry_seconds` never reads it.

**Why it fails:** For tracks in 3/4, 6/8, or 7/8 time, the computed entry point will overshoot by 33% or more, landing mid-phrase rather than on a phrase boundary. The data is available in the record's `online.metrics.time_signature_beats` but is ignored.

**Recommended fix direction:** Read `time_signature_beats` from the record and use it instead of the hardcoded 4.

---

### 5. `analyze_prepared_stems` Search Window Clipping Misses Late Entries

**Severity:** Medium

**Evidence:** `analyze_prepared_stems` (dj_tools.py:1357): `search_end = min(max(duration * 0.55, 40.0), max(search_start + window_seconds, duration - window_seconds))`. The outer `min` caps `search_end` at `duration - window_seconds`, but the inner `max(duration * 0.55, 40.0)` can push it well past 55% of the track.

**Why it fails:** For a 3-minute track (180s), `duration * 0.55 = 99s`, `duration - window_seconds ≈ 164s`, so `search_end = 99s`. But the function uses `ensure_preview_audio` which clips the audio to `STEM_PREVIEW_SECONDS` (likely 30-90s). If the preview is 60s and `search_end = 99s`, the while loop runs past the actual audio buffer, producing `chunk = buffer[start:stop]` where `stop > len(buffer)`. NumPy silently returns a truncated slice, yielding artificially low RMS for windows near the boundary, biasing candidate selection toward earlier segments.

**Recommended fix direction:** Clamp `search_end` to `min(search_end, duration)` using the actual buffer length, not the full-track duration.

---

### 6. `extract_songbpm_metrics` BPM Regex Rejects 3-Digit+ and Sub-100 BPM Values

**Severity:** Medium

**Evidence:** Line 562: regex captures `(\d{2,3})` for BPM. This rejects single-digit BPM (rare but valid for ambient) and 4-digit values. More importantly, it matches the *first* 2-3 digit number in the BPM field — if SongBPM ever renders "162 BPM" with surrounding whitespace changes or additional markup, the regex could fail silently (returns `None`, entire function returns `None`, track gets no online metadata).

**Why it fails:** Fragile HTML scraping. Any SongBPM markup change silently drops the track from online metadata, with no warning. The `best_songbpm_match` loop silently skips failed extractions via `continue`.

**Recommended fix direction:** Widen to `(\d+)` with post-validation range check, and log when extraction fails rather than silently continuing.

---

### 7. `normalize_bpm_pair` Can Select Wrong Octave — 70-180 Range Too Narrow for EDM

**Severity:** Medium

**Evidence:** `normalize_bpm_pair` (dj_tools.py:2246-2261) only considers candidates where both normalized BPMs fall in [70, 180]. Multipliers are 0.5, 1.0, 2.0.

**Why it fails:** Drum & bass (170-180 BPM) paired with half-time dubstep (140 BPM at half = 70) works, but hardstyle at 150 BPM * 1.0 = 150 and a track at 75 * 2.0 = 150 both fit. However, a 160 BPM DnB track with a 85 BPM hip-hop track: 160*1.0=160 vs 85*2.0=170, delta=10. But 160*0.5=80 vs 85*1.0=85, delta=5 — both pairs are in range, and the function correctly picks the smaller delta. The real issue: playlist record 13 ("Ex's And Oh's hardstyle") has online BPM 162 and local_scan BPM 133. If online is used: 162*0.5=81, paired with a 128 BPM track: 81 vs 128 — out of range for the 0.5 candidate. 162*1.0=162 vs 128*1.0=128, delta=34. The function treats these as incompatible when a DJ would halve the hardstyle tempo to ~81 and play at 128 with creative transition. The range gate [70,180] is too rigid.

**Recommended fix direction:** Expand range to [60, 200] or make it configurable. Consider 1/3 and 3x multipliers for extreme tempo relationships.

---

### 8. Transition Reward Score Has Dimensional Mismatch in Penalty Weights

**Severity:** Medium

**Evidence:** `summarize_transition_telemetry` (dj_tools.py:1918-1924): `reward = 100 - 55*MAE - 30*dip_penalty - 20*overshoot_penalty`. MAE is `mean(|ratio - 1|)`, dip_penalty is `mean(max(0, 1-ratio))`, overshoot is `mean(max(0, ratio-1))`. Note: `dip_penalty + overshoot_penalty == MAE` by definition (each ratio contributes to exactly one of dip or overshoot, and the unsigned error equals the signed deviation from 1.0).

**Why it fails:** The formula double-counts. `55*MAE` already penalizes all deviations. Adding `30*dip + 20*overshoot` penalizes the same deviations again with asymmetric weighting. The effective penalty is `55*MAE + 30*dip + 20*overshoot`. Since `dip + overshoot = MAE`, this simplifies to: if all error is dip: `55*d + 30*d = 85*d`. If all error is overshoot: `55*o + 20*o = 75*o`. The asymmetry (dips penalized 13% more than overshoots) may be intentional, but achieving it through double-counting makes the 55/30/20 weights misleading. A transition with MAE=1.0 (combined RMS at 0 or 2x target) gets `reward = max(0, 100-55-30) = 15` or `max(0, 100-55-20) = 25` — these should probably be 0.

**Recommended fix direction:** Either use `MAE` alone with a single coefficient, or use `dip_penalty` and `overshoot_penalty` separately without the MAE term. Make the intended asymmetry explicit.

---

### 9. `score_candidate` Weights Don't Sum to 1.0 — Score Ceiling is Not 100

**Severity:** Low

**Evidence:** Line 1533: `total = 100 * (0.7*bpm + 0.2*key + 0.05*dance + 0.03*title + 0.02*remix)`. Sum = 1.0. However, `title_similarity_bonus` is capped at 0.1 (line 1476) and `remix_bonus` is 0.05 (line 1532), while `danceability_score` maxes at 0.1. The actual max `total` = `100 * (0.7*1.0 + 0.2*1.0 + 0.05*0.1 + 0.03*0.1 + 0.02*0.05)` = `100 * 0.909` = 90.9. The score is presented as if it's out of 100 but can never reach it.

**Why it fails:** Cosmetic but misleading. A "perfect" BPM+key match scores ~91, which looks like a B+ rather than the best possible match. If any downstream logic uses absolute thresholds (e.g., "recommend if score > 85"), the ceiling matters.

**Recommended fix direction:** Either normalize so perfect match = 100, or document the effective ceiling.

---

### 10. `analyze_track_structure` Beat Fallback Synthesizes Uniform Grid — Destroys Structure Detection

**Severity:** Medium

**Evidence:** Lines 1067-1070: when `beat_times.size < 24`, a uniform beat grid is synthesized from `fallback_bpm`. This grid feeds `beat_low_levels` and `beat_kick_levels`, which in turn feed `outgoing_bass_pattern` and `incoming_bass_pattern` in every window.

**Why it fails:** A uniform beat grid means every beat-to-beat bass/kick level is computed at exact equal intervals, losing any swing, groove, or tempo variation. The resulting patterns will be smooth and nearly identical across windows, making `bass_pattern_alignment` scores meaninglessly uniform. All windows will have similar incoming/outgoing scores, and the "best" transition point becomes dominated by position bias (`outro_bias`, `intro_bias`) rather than actual musical structure. Short tracks (under ~45s at 128 BPM = 24 beats) will always hit this path.

**Recommended fix direction:** When beat tracking fails, fall back to onset-based segmentation rather than a synthetic grid. At minimum, flag that structure analysis is low-confidence so downstream logic can adjust thresholds.

---

### 11. `detect_transition_windows_between` vocal_clash Is Double-Penalized

**Severity:** Low

**Evidence:** Lines 1254-1258: `vocal_clash` is computed and added into `overlap_risk` at weight 0.45. Then in the final score (line 1278), `overlap_risk` is penalized at -0.55 and `vocal_clash` is *again* penalized at -0.4. Effective vocal_clash penalty: `0.55 * 0.45 * vc + 0.4 * vc = 0.6475 * vc`.

**Why it fails:** Vocal clash is penalized ~62% more than the weights suggest at first glance. A pair with high vocal overlap will be scored much lower than intended, potentially eliminating viable transitions where vocals could be EQ'd out during the mix.

**Recommended fix direction:** Remove vocal_clash from either `overlap_risk` or the final score term, not both.

---

## Residual Risks

1. **SongBPM scraping fragility:** The entire online metadata pipeline depends on HTML structure of a third-party site. Any markup change silently drops tracks to fallback paths with no alerting.

2. **No loudness normalization standard:** `baseline_rms` in telemetry is raw RMS, not LUFS or any perceptual loudness measure. RMS-based transition leveling will produce audible loudness jumps between tracks with different crest factors (e.g., compressed pop vs dynamic house).

3. **Demucs on preview audio, structure analysis on full audio:** `analyze_prepared_stems` runs on preview (clipped) audio while `analyze_track_structure` runs on full source audio. The stem-derived candidates and structure-derived windows reference different time ranges, but `recommended_entry_seconds` merges them without validating temporal overlap.

4. **No phase alignment in bass_pattern_alignment:** The shift parameter operates in beat units, not sub-beat. Two tracks with identical kick patterns but offset by a 16th note will show poor alignment even though a nudge of ~120ms would produce a perfect lock.

5. **`local_scan` BPM from 2-second window:** Records show `seconds: 2` for local scans. BPM estimation from 2 seconds of audio is inherently unreliable (covers ~4 beats at 120 BPM), explaining the low confidence scores. This data is used as fallback when online fails but carries high error rate.
