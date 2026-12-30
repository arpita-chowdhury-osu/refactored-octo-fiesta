# HOT3D viewpoint-memory experiments A–J

One write-up of every experiment: the question as it was asked, 3–4 example videos, and the result tables. Trackers: SAM 2.1, SAM 3.1, DAM4SAM and SAMITE (Hiera-L, SAM 2.1-L checkpoint, first-frame box initialization, online, no re-initialization). Memory-intervention experiments (F–J) modify SAM 2.1; SAMITE rows for F–H use the same protocol on SAMITE.

**Data.** HOT3D RGB clips with an object rotated during manipulation; viewpoint proxy = angle between GT object orientations, d(t, u) = 2·acos|q_t·q_u| (camera motion not removed). 177 matched sequences, reappearance segment = 20 frames, GT = HOT3D amodal box, frames with visibility < 0.1 not scored.

**Metrics.** *1st frame* = IoU ≥ 0.5 on the first reappearance frame (main metric). *Within 20* = IoU ≥ 0.5 on any of the 20 reappearance frames. *mIoU* = mean IoU over them. Paired differences with 95% bootstrap CI; exact McNemar test.

**Videos.** Each video is shown as an animated GIF (800 px wide, 5 fps; LaSOT 3 fps). Click a GIF, or the link under it, for the full-quality mp4. Green = GT box, red = predicted box (+ mask). The footer shows the phase (history / black gap / reappearance) with the view distance to the returning view, and ON TARGET / LOST on scored frames. The first and last reappearance frames are held for 1 s. The same example sequences recur across experiments:

- **S1** `clip-002968_obj28` (keyboard)
- **S2** `clip-002843_obj12` (can_tomato_sauce)
- **S3** `clip-002554_obj29` (whiteboard_eraser)
- **S4** `clip-003215_obj6` (spatula_red)
- `clip-002982_obj12` (can_tomato_sauce) is used for D (S1 has no D sequence)

Contents: [A](#experiment-a--current-baseline-continuous-tracking) · [B](#experiment-b--unseen-viewpoint-after-a-gap) · [C](#experiment-c--previously-seen-viewpoint-after-a-gap) · [D](#experiment-d--seen-viewpoint--identical-distractor) · [E](#experiment-e--seen-at-initialization-vs-seen-online-length-matched) · [F](#experiment-f--oracle-viewpoint-retention) · [G](#experiment-g--recovery-vs-age-of-the-seen-view-no-black-frames) · [H](#experiment-h--query-conditioned-memory-retrieval) · [I](#experiment-i--retrieval-with-an-unseen-vs-a-seen-viewpoint) · [J](#experiment-j--how-many-stored-memories-does-retrieval-need) · [LaSOT](#lasot--viewpoint-change-subset-standard-benchmark-evaluation)

---

## Experiment A — Current baseline (continuous tracking)

**Question**

```text
Experiment A — Current baseline

Front → Side → Back → Side → Front
          Continuous tracking
```

**Setup.** The tracker runs on the original clip with no gap. It is scored on the same 20 frames (R..R+19) that are the reappearance segment in B–E. 177 sequences, initialization = first-frame box, GT = HOT3D amodal box.

**Answer.** Continuous tracking is near ceiling on the scored segment for all trackers; this is the reference the gap conditions are compared against. SAMITE: 93.8%, the same as SAM 2.1.

**Videos**

[![A_clip-002968_obj28](gifs/doc/A_clip-002968_obj28.gif)](videos/doc/A_clip-002968_obj28.mp4)

[A_clip-002968_obj28.mp4](videos/doc/A_clip-002968_obj28.mp4) — SAM 2.1: on target (0.98); SAM 3.1: on target (0.98); DAM4SAM: on target (0.99); SAMITE: on target (0.98)

[![A_clip-002843_obj12](gifs/doc/A_clip-002843_obj12.gif)](videos/doc/A_clip-002843_obj12.mp4)

[A_clip-002843_obj12.mp4](videos/doc/A_clip-002843_obj12.mp4) — SAM 2.1: on target (0.94); SAM 3.1: on target (0.93); DAM4SAM: on target (0.95); SAMITE: on target (0.94)

[![A_clip-003215_obj6](gifs/doc/A_clip-003215_obj6.gif)](videos/doc/A_clip-003215_obj6.mp4)

[A_clip-003215_obj6.mp4](videos/doc/A_clip-003215_obj6.mp4) — SAM 2.1: LOST (0.40); SAM 3.1: LOST (0.40); DAM4SAM: LOST (0.40); SAMITE: LOST (0.40)

**Tables**

*Re-detection on the scored segment*

| tracker | condition | n | re-detected on 1st frame | re-detected within 20 frames | frames to re-detect | segment mIoU | segment success | on target before gap | box output during gap |
|---|---|---|---|---|---|---|---|---|---|
| sam2.1 | A | 177 | 93.8 | 97.7 | 0.6 | 81.8 | 91.9 | 95.5 | - |
| sam3.1 | A | 177 | 94.4 | 98.9 | 0.4 | 82.3 | 90.7 | 92.7 | - |
| dam4sam | A | 177 | 91.5 | 97.2 | 0.7 | 81.6 | 90.9 | 93.8 | - |
| samite | A | 177 | 93.8 | 97.7 | 0.6 | 81.6 | 91.2 | 94.9 | - |

---

## Experiment B — Unseen viewpoint after a gap

**Question**

```text
Experiment B — Unseen viewpoint

Front → [Missing frames] → Back
                            ↑
                  Can it recognize it?
```

**Setup.** History frames are chosen so that every frame is far (in GT object orientation) from the returning view, followed by a 30- or 90-frame black gap and the 20 reappearance frames R..R+19.

**Answer.** After a gap with an unseen returning view, first-frame re-detection drops by 4–10 points vs A. A 90-frame gap is no worse than a 30-frame gap: by gap frame 6 (mask memory) and 15 (object pointers) SAM 2.1's memory holds only the prompt frame plus black frames, so extra gap frames change nothing. SAMITE: 90.4% (−3.4 vs A), also identical at 30 and 90 gap frames.

**Videos**

[![B_clip-002968_obj28](gifs/doc/B_clip-002968_obj28.gif)](videos/doc/B_clip-002968_obj28.mp4)

[B_clip-002968_obj28.mp4](videos/doc/B_clip-002968_obj28.mp4) — SAM 2.1: LOST (0.00); SAM 3.1: LOST (0.00); DAM4SAM: LOST (0.00); SAMITE: LOST (0.00)

[![B_clip-002843_obj12](gifs/doc/B_clip-002843_obj12.gif)](videos/doc/B_clip-002843_obj12.mp4)

[B_clip-002843_obj12.mp4](videos/doc/B_clip-002843_obj12.mp4) — SAM 2.1: LOST (0.00); SAM 3.1: LOST (0.00); DAM4SAM: LOST (0.00); SAMITE: LOST (0.00)

[![B_clip-002554_obj29](gifs/doc/B_clip-002554_obj29.gif)](videos/doc/B_clip-002554_obj29.mp4)

[B_clip-002554_obj29.mp4](videos/doc/B_clip-002554_obj29.mp4) — SAM 2.1: LOST (0.00); SAM 3.1: LOST (0.00); DAM4SAM: LOST (0.00); SAMITE: LOST (0.00)

**Tables**

*A vs B (unseen), gap 30 and 90*

| tracker | condition | n | re-detected on 1st frame | re-detected within 20 frames | frames to re-detect | segment mIoU | segment success | on target before gap | box output during gap |
|---|---|---|---|---|---|---|---|---|---|
| sam2.1 | A | 177 | 93.8 | 97.7 | 0.6 | 81.8 | 91.9 | 95.5 | - |
| sam2.1 | B_g30 | 177 | 89.8 | 94.9 | 1.1 | 79.5 | 89.0 | 96.6 | 0.0 |
| sam2.1 | B_g90 | 177 | 89.8 | 94.9 | 1.1 | 79.6 | 89.1 | 96.6 | 0.0 |
| sam3.1 | A | 177 | 94.4 | 98.9 | 0.4 | 82.3 | 90.7 | 92.7 | - |
| sam3.1 | B_g30 | 177 | 84.2 | 94.4 | 1.6 | 75.2 | 82.9 | 92.7 | 0.0 |
| sam3.1 | B_g90 | 177 | 84.2 | 94.4 | 1.6 | 75.3 | 83.0 | 93.2 | 0.0 |
| dam4sam | A | 177 | 91.5 | 97.2 | 0.7 | 81.6 | 90.9 | 93.8 | - |
| dam4sam | B_g30 | 177 | 81.4 | 90.4 | 2.2 | 74.1 | 82.5 | 96.0 | 0.0 |
| dam4sam | B_g90 | 177 | 80.8 | 90.4 | 2.2 | 73.9 | 82.2 | 95.5 | 0.0 |
| samite | A | 177 | 93.8 | 97.7 | 0.6 | 81.6 | 91.2 | 94.9 | - |
| samite | B_g30 | 177 | 90.4 | 97.2 | 0.7 | 80.1 | 89.8 | 95.5 | 0.0 |
| samite | B_g90 | 177 | 90.4 | 97.2 | 0.7 | 80.2 | 89.8 | 95.5 | 0.0 |

---

## Experiment C — Previously seen viewpoint after a gap

**Question**

```text
Experiment C — Previously seen viewpoint

Front → Side → Back → [Missing frames] → Front
                                           ↑
                                Does it remember?

For B and C, use matched reappearance frames and control the gap duration so that the main difference is whether the returning viewpoint was previously observed.
```

**Setup.** Same reappearance frames and gap as B, but the history passes through the returning view before the gap.

**Answer.** Yes: when the returning view was seen before the gap (it is the initial view), all trackers re-detect it much better than in B (C−B +5.6 SAM 2.1, +12.4 SAM 3.1, +13.0 DAM4SAM points, all p < 0.05). SAMITE: C−B +5.1 (p = 0.049), about the same as SAM 2.1.

**Videos**

[![C_clip-002968_obj28](gifs/doc/C_clip-002968_obj28.gif)](videos/doc/C_clip-002968_obj28.mp4)

[C_clip-002968_obj28.mp4](videos/doc/C_clip-002968_obj28.mp4) — SAM 2.1: on target (0.99); SAM 3.1: on target (0.98); DAM4SAM: on target (0.99); SAMITE: on target (0.99)

[![C_clip-002843_obj12](gifs/doc/C_clip-002843_obj12.gif)](videos/doc/C_clip-002843_obj12.mp4)

[C_clip-002843_obj12.mp4](videos/doc/C_clip-002843_obj12.mp4) — SAM 2.1: on target (0.93); SAM 3.1: on target (0.92); DAM4SAM: on target (0.93); SAMITE: on target (0.93)

[![C_clip-002554_obj29](gifs/doc/C_clip-002554_obj29.gif)](videos/doc/C_clip-002554_obj29.mp4)

[C_clip-002554_obj29.mp4](videos/doc/C_clip-002554_obj29.mp4) — SAM 2.1: on target (0.91); SAM 3.1: on target (0.88); DAM4SAM: LOST (0.41); SAMITE: on target (0.89)

**Tables**

*B vs C, all conditions*

| tracker | condition | n | re-detected on 1st frame | re-detected within 20 frames | frames to re-detect | segment mIoU | segment success | on target before gap | box output during gap |
|---|---|---|---|---|---|---|---|---|---|
| sam2.1 | B_g30 | 177 | 89.8 | 94.9 | 1.1 | 79.5 | 89.0 | 96.6 | 0.0 |
| sam2.1 | B_g90 | 177 | 89.8 | 94.9 | 1.1 | 79.6 | 89.1 | 96.6 | 0.0 |
| sam2.1 | C_g30 | 177 | 95.5 | 98.9 | 0.3 | 83.3 | 93.3 | 95.5 | 0.0 |
| sam2.1 | C_g90 | 177 | 95.5 | 98.9 | 0.3 | 83.1 | 92.9 | 95.5 | 0.0 |
| sam3.1 | B_g30 | 177 | 84.2 | 94.4 | 1.6 | 75.2 | 82.9 | 92.7 | 0.0 |
| sam3.1 | B_g90 | 177 | 84.2 | 94.4 | 1.6 | 75.3 | 83.0 | 93.2 | 0.0 |
| sam3.1 | C_g30 | 177 | 96.6 | 99.4 | 0.2 | 83.2 | 92.0 | 92.7 | 0.0 |
| sam3.1 | C_g90 | 177 | 96.6 | 99.4 | 0.2 | 83.1 | 92.0 | 92.1 | 0.0 |
| dam4sam | B_g30 | 177 | 81.4 | 90.4 | 2.2 | 74.1 | 82.5 | 96.0 | 0.0 |
| dam4sam | B_g90 | 177 | 80.8 | 90.4 | 2.2 | 73.9 | 82.2 | 95.5 | 0.0 |
| dam4sam | C_g30 | 177 | 94.4 | 98.9 | 0.4 | 82.3 | 91.5 | 94.4 | 0.0 |
| dam4sam | C_g90 | 177 | 94.4 | 98.9 | 0.4 | 82.3 | 91.6 | 94.4 | 0.0 |
| samite | B_g30 | 177 | 90.4 | 97.2 | 0.7 | 80.1 | 89.8 | 95.5 | 0.0 |
| samite | B_g90 | 177 | 90.4 | 97.2 | 0.7 | 80.2 | 89.8 | 95.5 | 0.0 |
| samite | C_g30 | 177 | 95.5 | 98.9 | 0.3 | 83.3 | 93.1 | 95.5 | 0.0 |
| samite | C_g90 | 177 | 96.0 | 98.9 | 0.3 | 83.2 | 93.1 | 95.5 | 0.0 |

*Paired B (unseen) vs C (seen), gap 30*

| tracker | pairs | 1st frame B / C | C-B [95% CI] | McNemar p | within 20 B / C | McNemar p | mIoU B / C | C-B [95% CI] |
|---|---|---|---|---|---|---|---|---|
| sam2.1 | 177 | 89.8 / 95.5 | 5.6 [1.7, 9.6] | 0.0129 | 94.9 / 98.9 | 0.0391 | 79.5 / 83.3 | 3.8 [1.4, 6.6] |
| sam3.1 | 177 | 84.2 / 96.6 | 12.4 [7.9, 17.5] | 4.77e-07 | 94.4 / 99.4 | 0.00391 | 75.2 / 83.2 | 8.0 [5.0, 11.2] |
| dam4sam | 177 | 81.4 / 94.4 | 13.0 [7.9, 18.1] | 1.55e-06 | 90.4 / 98.9 | 6.1e-05 | 74.1 / 82.3 | 8.1 [4.6, 12.1] |
| samite | 177 | 90.4 / 95.5 | 5.1 [0.6, 9.6] | 0.049 | 97.2 / 98.9 | 0.375 | 80.1 / 83.3 | 3.1 [1.1, 5.5] |

*Paired B vs C, gap 90*

| tracker | pairs | 1st frame B / C | C-B [95% CI] | McNemar p | within 20 B / C | McNemar p | mIoU B / C | C-B [95% CI] |
|---|---|---|---|---|---|---|---|---|
| sam2.1 | 177 | 89.8 / 95.5 | 5.6 [1.7, 10.2] | 0.0129 | 94.9 / 98.9 | 0.0391 | 79.6 / 83.1 | 3.5 [1.0, 6.4] |
| sam3.1 | 177 | 84.2 / 96.6 | 12.4 [7.9, 17.5] | 4.77e-07 | 94.4 / 99.4 | 0.00391 | 75.3 / 83.1 | 7.8 [4.8, 11.0] |
| dam4sam | 177 | 80.8 / 94.4 | 13.6 [8.5, 19.2] | 8.05e-07 | 90.4 / 98.9 | 6.1e-05 | 73.9 / 82.3 | 8.4 [4.8, 12.3] |
| samite | 177 | 90.4 / 96.0 | 5.6 [1.7, 10.2] | 0.0213 | 97.2 / 98.9 | 0.375 | 80.2 / 83.2 | 3.0 [1.1, 5.4] |

---

## Experiment D — Seen viewpoint + identical distractor

**Question**

```text
Experiment D — Previously seen view + distractor

Front → Side → Back → [Occlusion] → Two similar objects
                                            ↑
                                 Which is the original?
```

**Setup.** Same as C, but at reappearance an identical copy of the object (its own pixels, shifted) is pasted into the frame.

**Answer.** Trackers almost never switch to the copy (mask on the copy alone: 0–1.9% of first frames). The failure is a mask that also spills onto the copy (covers both: SAM 2.1 21.5%, SAM 3.1 7.6%, DAM4SAM 33.5%); even a few such pixels stretch the box, so by box IoU only 7.6–36.7% of first frames are on the original vs 97–98% in C. SAMITE: 34.2% on the original by box; its mask covers both objects on 19.0% of first frames and the copy alone on 1.3%.

**Videos**

[![D_clip-002843_obj12](gifs/doc/D_clip-002843_obj12.gif)](videos/doc/D_clip-002843_obj12.mp4)

[D_clip-002843_obj12.mp4](videos/doc/D_clip-002843_obj12.mp4) — SAM 2.1: LOST (0.27); SAM 3.1: LOST (0.36); DAM4SAM: LOST (0.45); SAMITE: LOST (0.32)

[![D_clip-002554_obj29](gifs/doc/D_clip-002554_obj29.gif)](videos/doc/D_clip-002554_obj29.mp4)

[D_clip-002554_obj29.mp4](videos/doc/D_clip-002554_obj29.mp4) — SAM 2.1: LOST (0.23); SAM 3.1: LOST (0.24); DAM4SAM: LOST (0.28); SAMITE: LOST (0.25)

[![D_clip-002982_obj12](gifs/doc/D_clip-002982_obj12.gif)](videos/doc/D_clip-002982_obj12.mp4)

[D_clip-002982_obj12.mp4](videos/doc/D_clip-002982_obj12.mp4) — SAM 2.1: LOST (0.25); SAM 3.1: LOST (0.28); DAM4SAM: LOST (0.25); SAMITE: LOST (0.40)

**Tables**

*D vs C (box IoU against the original; GT = modal-mask box)*

| tracker | n | C: on target (1st frame) | D: on original (1st frame) | D: on copy (1st frame) | C: on target (segment) | D: on original (segment) | D: on copy (segment) |
|---|---|---|---|---|---|---|---|
| sam2.1 | 158 | 98.1 | 19.6 | 0.0 | 98.8 | 77.9 | 1.1 |
| sam3.1 | 158 | 98.1 | 7.6 | 0.0 | 95.7 | 59.7 | 2.0 |
| dam4sam | 158 | 96.8 | 36.7 | 0.6 | 96.8 | 65.6 | 3.4 |
| samite | 158 | 98.1 | 34.2 | 0.0 | 98.6 | 80.9 | 2.7 |

*Which object does the predicted mask cover?*

| tracker | n | 1st frame: original only | copy only | both | neither | segment: original only | copy only | both | neither |
|---|---|---|---|---|---|---|---|---|---|
| sam2.1 | 158 | 78.5 | 0.0 | 21.5 | 0.0 | 83.2 | 1.1 | 14.9 | 0.8 |
| sam3.1 | 158 | 91.1 | 1.3 | 7.6 | 0.0 | 94.3 | 4.1 | 1.0 | 0.6 |
| dam4sam | 158 | 63.3 | 1.9 | 33.5 | 1.3 | 72.4 | 3.9 | 21.9 | 1.8 |
| samite | 158 | 79.7 | 1.3 | 19.0 | 0.0 | 85.9 | 3.0 | 10.7 | 0.4 |

---

## Experiment E — Seen at initialization vs seen online (length-matched)

**Question**

```text
Experiment B: Unseen
 Front → Side → Gap → Back          (never seen)
Experiment C: Seen at initialization
 Back → Side → Gap → Back           (initial memory)
Experiment E: Seen after initialization
 Front → Back → Side → Gap → Back   (learned online)

Keep the initialization identical between B and E, match their pre-gap and reappearance frames, and control the number of historical frames. Ensure the intermediate back view is sufficiently old to leave recent-frame memory.

Possible result   Interpretation
E ≈ C > B         Evidence of effective incremental viewpoint memory
C > E ≈ B         Benefit appears dominated by initial-frame memory
C > E > B         Some incremental memory, with an initialization advantage
```

**Setup.** Bm / Em / Cm have the same history length, the same last history frames, the same 30-frame gap and the same reappearance frames. B and E share the init frame; in E the returning view is seen mid-history and is at least 18 history frames old when the gap starts.

**Answer.** SAM 2.1 and SAM 3.1: E = B exactly (bitwise identical memory at reappearance), C > E ≈ B → the benefit comes from the initial-frame memory only; a view learned online is forgotten. DAM4SAM: C > E > B (81.9 → 87.0 → 94.4): some incremental memory, because its DRM keeps older frames. SAMITE behaves like SAM 2.1: E = B exactly (89.8 / 89.8) and C = 96.0, so C > E ≈ B. Its memory selection (6 frames chosen from the last 30 valid ones) does not reach back to a view seen 18+ frames before the gap either.

**Videos**

[![E_clip-002968_obj28](gifs/doc/E_clip-002968_obj28.gif)](videos/doc/E_clip-002968_obj28.mp4)

[E_clip-002968_obj28.mp4](videos/doc/E_clip-002968_obj28.mp4) — SAM 2.1 B: unseen: LOST (0.00); SAM 2.1 E: seen online: LOST (0.00); SAM 2.1 C: seen at init: on target (0.99)

[![E_dam4sam_clip-002968_obj28](gifs/doc/E_dam4sam_clip-002968_obj28.gif)](videos/doc/E_dam4sam_clip-002968_obj28.mp4)

[E_dam4sam_clip-002968_obj28.mp4](videos/doc/E_dam4sam_clip-002968_obj28.mp4) — DAM4SAM B: unseen: LOST (0.00); DAM4SAM E: seen online: on target (0.99); DAM4SAM C: seen at init: on target (0.99)

[![E_clip-002843_obj12](gifs/doc/E_clip-002843_obj12.gif)](videos/doc/E_clip-002843_obj12.mp4)

[E_clip-002843_obj12.mp4](videos/doc/E_clip-002843_obj12.mp4) — SAM 2.1 B: unseen: LOST (0.00); SAM 2.1 E: seen online: LOST (0.00); SAM 2.1 C: seen at init: on target (0.93)

[![E_clip-003215_obj6](gifs/doc/E_clip-003215_obj6.gif)](videos/doc/E_clip-003215_obj6.mp4)

[E_clip-003215_obj6.mp4](videos/doc/E_clip-003215_obj6.mp4) — SAM 2.1 B: unseen: LOST (0.41); SAM 2.1 E: seen online: LOST (0.41); SAM 2.1 C: seen at init: LOST (0.41)

**Tables**

*B / E / C, length-matched*

| tracker | condition | n | re-detected on 1st frame | re-detected within 20 frames | frames to re-detect | segment mIoU | segment success | on target before gap | box output during gap |
|---|---|---|---|---|---|---|---|---|---|
| sam2.1 | Bm_g30 | 177 | 89.8 | 94.9 | 1.1 | 79.5 | 89.0 | 96.0 | 0.0 |
| sam2.1 | Cm_g30 | 177 | 95.5 | 98.9 | 0.3 | 83.3 | 93.3 | 94.4 | 0.0 |
| sam2.1 | Em_g30 | 177 | 89.8 | 94.9 | 1.1 | 79.5 | 89.0 | 96.0 | 0.0 |
| sam3.1 | Bm_g30 | 177 | 84.2 | 94.4 | 1.6 | 75.4 | 83.2 | 93.2 | 0.0 |
| sam3.1 | Cm_g30 | 177 | 96.6 | 99.4 | 0.2 | 83.1 | 92.0 | 93.2 | 0.0 |
| sam3.1 | Em_g30 | 177 | 84.2 | 94.4 | 1.6 | 75.4 | 83.2 | 93.8 | 0.0 |
| dam4sam | Bm_g30 | 177 | 81.9 | 90.4 | 2.3 | 73.8 | 82.0 | 96.0 | 0.0 |
| dam4sam | Cm_g30 | 177 | 94.4 | 98.3 | 0.5 | 82.5 | 91.6 | 93.8 | 0.0 |
| dam4sam | Em_g30 | 177 | 87.0 | 93.8 | 1.6 | 77.3 | 85.9 | 95.5 | 0.0 |
| samite | Bm_g30 | 177 | 89.8 | 97.2 | 0.7 | 80.2 | 89.8 | 94.9 | 0.0 |
| samite | Cm_g30 | 177 | 96.0 | 98.9 | 0.3 | 83.2 | 93.0 | 96.6 | 0.0 |
| samite | Em_g30 | 177 | 89.8 | 97.2 | 0.7 | 80.1 | 89.7 | 94.9 | 0.0 |

*B vs E (seen online)*

| tracker | pairs | 1st frame Bm / Em | diff [95% CI] | McNemar p | within 20 Bm / Em | McNemar p | mIoU Bm / Em | diff [95% CI] |
|---|---|---|---|---|---|---|---|---|
| sam2.1 | 177 | 89.8 / 89.8 | 0.0 [0.0, 0.0] | 1 | 94.9 / 94.9 | 1 | 79.5 / 79.5 | 0.0 [-0.0, 0.1] |
| sam3.1 | 177 | 84.2 / 84.2 | 0.0 [0.0, 0.0] | 1 | 94.4 / 94.4 | 1 | 75.4 / 75.4 | 0.0 [-0.1, 0.2] |
| dam4sam | 177 | 81.9 / 87.0 | 5.1 [2.3, 8.5] | 0.00391 | 90.4 / 93.8 | 0.0703 | 73.8 / 77.3 | 3.5 [1.3, 6.1] |
| samite | 177 | 89.8 / 89.8 | 0.0 [0.0, 0.0] | 1 | 97.2 / 97.2 | 1 | 80.2 / 80.1 | -0.1 [-0.2, 0.1] |

*E vs C (seen at init)*

| tracker | pairs | 1st frame Em / Cm | diff [95% CI] | McNemar p | within 20 Em / Cm | McNemar p | mIoU Em / Cm | diff [95% CI] |
|---|---|---|---|---|---|---|---|---|
| sam2.1 | 177 | 89.8 / 95.5 | 5.6 [1.7, 9.6] | 0.0129 | 94.9 / 98.9 | 0.0391 | 79.5 / 83.3 | 3.7 [1.2, 6.7] |
| sam3.1 | 177 | 84.2 / 96.6 | 12.4 [7.9, 17.5] | 4.77e-07 | 94.4 / 99.4 | 0.00391 | 75.4 / 83.1 | 7.7 [4.8, 11.1] |
| dam4sam | 177 | 87.0 / 94.4 | 7.3 [3.4, 11.9] | 0.000977 | 93.8 / 98.3 | 0.0215 | 77.3 / 82.5 | 5.2 [2.3, 8.3] |
| samite | 177 | 89.8 / 96.0 | 6.2 [2.3, 10.7] | 0.00739 | 97.2 / 98.9 | 0.375 | 80.1 / 83.2 | 3.1 [1.1, 5.4] |

---

## Experiment F — Oracle viewpoint retention

**Question**

```text
Experiment F — Oracle viewpoint retention, without training anything.
Modify SAM 2.1's memory selection so that it attends to one additional historical observation containing the returning viewpoint.

[Initial] + [Protected historical view] + [6 recent memories] → Prediction

Use the existing encoded memory from the intermediate frame, generated using the tracker's own prediction. Do not introduce another ground-truth mask.
E None | F1 Random historical frame | F2 Highest-confidence historical frame | F3 Last visible frame before gap | F4 Most visually diverse historical frame | F5 Oracle closest viewpoint to reappearance (upper-bound diagnostic). Keep the memory budget equal across F1–F5.

F5 ≈ C  → historical memory accessibility explains much of the gap
F5 > F1, F2, F3 → selecting relevant viewpoints matters
F4 ≈ F5 → visual diversity may be sufficient
F5 ≈ E  → existing representations or retrieval mechanisms may be inadequate
F3 ≈ F5 → simply preserving visible frames may solve much of the problem

Also test mask memory and object pointers independently: F-A mask only, F-B pointer only, F-C both.
```

**Setup.** SAM 2.1 on Em_g30. One extra memory slot (the tracker's own encoded memory of one history frame, mask memory + object pointer) is added after the history ends; the 6 recent memories are unchanged. Variant C of each rule = both, A = mask memory only, B = pointer only.

**Answer.** Re-inserting the single closest-view memory (F5) brings SAM 2.1 to 96.0%, matching C (95.5%): the gap is about memory accessibility, not representation. Selection matters (F5 > F2, F3 and F1 not significant). The recovery is carried entirely by the mask memory: F-A = F-C, F-B (pointer only) = E. SAMITE shows the same pattern: F5 94.9% (+5.1 vs E, p = 0.02) vs C 96.0%; mask memory alone carries it (F-A = F-C, F-B = E).

**Videos**

[![F_clip-002968_obj28](gifs/doc/F_clip-002968_obj28.gif)](videos/doc/F_clip-002968_obj28.mp4)

[F_clip-002968_obj28.mp4](videos/doc/F_clip-002968_obj28.mp4) — E: nothing protected: LOST (0.00); F1: random frame: on target (0.99); F5: oracle closest view: on target (0.99); C: seen at init: on target (0.99)

[![F_clip-002843_obj12](gifs/doc/F_clip-002843_obj12.gif)](videos/doc/F_clip-002843_obj12.mp4)

[F_clip-002843_obj12.mp4](videos/doc/F_clip-002843_obj12.mp4) — E: nothing protected: LOST (0.00); F1: random frame: LOST (0.08); F5: oracle closest view: on target (0.94); C: seen at init: on target (0.93)

[![F_clip-003215_obj6](gifs/doc/F_clip-003215_obj6.gif)](videos/doc/F_clip-003215_obj6.mp4)

[F_clip-003215_obj6.mp4](videos/doc/F_clip-003215_obj6.mp4) — E: nothing protected: LOST (0.41); F1: random frame: LOST (0.41); F5: oracle closest view: LOST (0.41); C: seen at init: LOST (0.41)

[![F_components_clip-002968_obj28](gifs/doc/F_components_clip-002968_obj28.gif)](videos/doc/F_components_clip-002968_obj28.mp4)

[F_components_clip-002968_obj28.mp4](videos/doc/F_components_clip-002968_obj28.mp4) — E: nothing protected: LOST (0.00); F5-A: mask memory only: on target (0.99); F5-B: object pointer only: LOST (0.00); F5-C: both: on target (0.99)

**Tables**

*SAM 2.1: re-detection after the gap*

| condition | additional memory | 1st frame | within 20 | mIoU | 1st frame vs E: diff [95% CI] | McNemar p | share of C-E gap closed |
|---|---|---|---|---|---|---|---|
| Bm | B: unseen (reference) | 89.8 | 94.9 | 79.5 | +0.0 [+0.0, +0.0] | 1 | - |
| Em | E: none (original run) | 89.8 | 94.9 | 79.5 | +0.0 [+0.0, +0.0] | 1 | - |
| Ef | E: none (F harness) | 89.8 | 94.9 | 79.6 | - | - | - |
| F1C | F1: random historical frame | 93.2 | 97.7 | 81.9 | +3.4 [-0.6, +7.3] | 0.18 | 60% |
| F2C | F2: highest-confidence frame | 87.0 | 93.8 | 79.2 | -2.8 [-6.8, +1.1] | 0.267 | -50% |
| F3C | F3: last visible frame before gap | 91.0 | 94.9 | 79.2 | +1.1 [-2.3, +4.5] | 0.754 | 20% |
| F4C | F4: most visually diverse frame | 92.1 | 96.6 | 81.6 | +2.3 [-2.3, +6.8] | 0.481 | 40% |
| F5C | F5: oracle closest viewpoint | 96.0 | 98.9 | 83.4 | +6.2 [+2.3, +10.2] | 0.00342 | 110% |
| Cm | C: seen at init (reference) | 95.5 | 98.9 | 83.3 | +5.6 [+1.7, +9.6] | 0.0129 | 100% |

*SAM 2.1: which memory component carries the recovery (1st frame %, mIoU)*

| selection | F-A: mask memory only | F-B: object pointer only | F-C: both |
|---|---|---|---|
| F1 random historical frame | 93.2 (82.2) | 89.8 (79.5) | 93.2 (81.9) |
| F2 highest-confidence frame | 87.6 (79.2) | 89.8 (79.5) | 87.0 (79.2) |
| F3 last visible frame before gap | 89.8 (78.7) | 89.8 (79.5) | 91.0 (79.2) |
| F4 most visually diverse frame | 92.1 (81.6) | 89.8 (79.5) | 92.1 (81.6) |
| F5 oracle closest viewpoint | 96.0 (83.4) | 89.8 (79.5) | 96.0 (83.4) |
| (E, nothing protected) | 89.8 (79.6) | | |

*SAM 2.1: paired comparisons between selections*

| comparison | n | first / second | diff [95% CI] | McNemar p |
|---|---|---|---|---|
| F1C vs F5C | 177 | 93.2 / 96.0 | +2.8 [+0.6, +5.6] | 0.0625 |
| F2C vs F5C | 177 | 87.0 / 96.0 | +9.0 [+4.5, +13.6] | 0.000145 |
| F3C vs F5C | 177 | 91.0 / 96.0 | +5.1 [+1.1, +9.0] | 0.0225 |
| F4C vs F5C | 177 | 92.1 / 96.0 | +4.0 [+1.1, +7.3] | 0.0391 |
| F5C vs Cm | 177 | 96.0 / 95.5 | -0.6 [-2.8, +1.1] | 1 |
| F5A vs F5B | 177 | 96.0 / 89.8 | -6.2 [-10.2, -2.3] | 0.00342 |
| F5A vs F5C | 177 | 96.0 / 96.0 | +0.0 [+0.0, +0.0] | 1 |
| F5B vs F5C | 177 | 89.8 / 96.0 | +6.2 [+2.3, +10.2] | 0.00342 |

*SAMITE: re-detection after the gap (same protocol) — 177 of 177 sequences*

| condition | additional memory | 1st frame | within 20 | mIoU | 1st frame vs E: diff [95% CI] | McNemar p | share of C-E gap closed |
|---|---|---|---|---|---|---|---|
| Bm | B: unseen (reference) | 89.8 | 97.2 | 80.2 | +0.0 [+0.0, +0.0] | 1 | - |
| Em | E: none (original run) | 89.8 | 97.2 | 80.1 | +0.0 [+0.0, +0.0] | 1 | - |
| Ef | E: none (F harness) | 89.8 | 97.2 | 80.1 | - | - | - |
| F1C | F1: random historical frame | 93.2 | 98.3 | 81.6 | +3.4 [+0.6, +6.8] | 0.0703 | 55% |
| F2C | F2: highest-confidence frame | 89.3 | 98.3 | 80.7 | -0.6 [-2.8, +1.7] | 1 | -9% |
| F3C | F3: last visible frame before gap | 90.4 | 97.2 | 79.6 | +0.6 [-1.1, +2.8] | 1 | 9% |
| F4C | F4: most visually diverse frame | 92.1 | 97.2 | 81.3 | +2.3 [-1.1, +6.2] | 0.344 | 36% |
| F5C | F5: oracle closest viewpoint | 94.9 | 98.9 | 83.1 | +5.1 [+1.1, +9.0] | 0.0225 | 82% |
| Cm | C: seen at init (reference) | 96.0 | 98.9 | 83.2 | +6.2 [+2.3, +10.7] | 0.00739 | 100% |

*SAMITE: memory components — 177 of 177 sequences*

| selection | F-A: mask memory only | F-B: object pointer only | F-C: both |
|---|---|---|---|
| F1 random historical frame | 93.2 (81.6) | 89.8 (80.1) | 93.2 (81.6) |
| F2 highest-confidence frame | 89.3 (80.7) | 89.8 (80.1) | 89.3 (80.7) |
| F3 last visible frame before gap | 90.4 (79.6) | 89.8 (80.0) | 90.4 (79.6) |
| F4 most visually diverse frame | 91.5 (81.3) | 89.8 (80.1) | 92.1 (81.3) |
| F5 oracle closest viewpoint | 94.9 (83.1) | 89.8 (80.1) | 94.9 (83.1) |
| (E, nothing protected) | 89.8 (80.1) | | |

---

## Experiment G — Recovery vs age of the seen view (no black frames)

**Question**

```text
Experiment G — No black frames, abrupt viewpoint transition
E: Front → Back → Side → 30 black frames → Back
G: Front → Back → Side ──────────────────→ Back   (abrupt cut)

Vary how long ago the intermediate back view was observed: 1, 3, 5, 7, 10, 15, 20, 30, 60, 90 frames.
Plot recovery against the age of the relevant observation.
If performance changes sharply around the 6-frame and 15-frame memory boundaries, that would provide particularly compelling mechanistic evidence.
```

**Setup.** SAM 2.1. The history ends on the seen view s, then a side prefix of a frames, then an abrupt cut (no black frames) to the 20 reappearance frames. Gu = same but the seen view is replaced by unrelated frames (the control). The seen view is a+1 frames old at the first frame after the cut. Videos show condition G at four ages, the whole input (history ending on the seen view, the a side frames, the cut, the 20 frames after it), aligned at the cut; SAM 2.1 attends to the last 6 frames (mask memory) and 15 (object pointers).

**Answer.** Sharp step at the 6-frame mask-memory boundary: the seen view helps by +10.2 points when it is 1–4 frames old, +7.3 at 6, and nothing (+0.6) from 8 frames on. There is no step at the 15-frame object-pointer boundary, consistent with F (pointers alone do not recover). SAMITE has the same boundary: +10.2 at a = 0, +8.5 at a = 1–3, +4.0 at a = 5, and ≈0 from a = 7, even though it picks its 6 memories from the last 30 valid frames.

![recovery vs age](G/recovery_vs_age.png)

**Videos**

[![G_clip-002554_obj29](gifs/doc/G_clip-002554_obj29.gif)](videos/doc/G_clip-002554_obj29.mp4)

[G_clip-002554_obj29.mp4](videos/doc/G_clip-002554_obj29.mp4) — a=1: seen view 2 frames back: on target (0.89); a=5: 6 frames back (last in window): LOST (0.37); a=7: 8 frames back (out of window): LOST (0.00); a=15: 16 frames back: LOST (0.00)

[![G_clip-002968_obj28](gifs/doc/G_clip-002968_obj28.gif)](videos/doc/G_clip-002968_obj28.mp4)

[G_clip-002968_obj28.mp4](videos/doc/G_clip-002968_obj28.mp4) — a=1: seen view 2 frames back: on target (0.99); a=5: 6 frames back (last in window): on target (0.99); a=7: 8 frames back (out of window): LOST (0.00); a=15: 16 frames back: LOST (0.00)

[![G_clip-002843_obj12](gifs/doc/G_clip-002843_obj12.gif)](videos/doc/G_clip-002843_obj12.mp4)

[G_clip-002843_obj12.mp4](videos/doc/G_clip-002843_obj12.mp4) — a=1: seen view 2 frames back: on target (0.92); a=5: 6 frames back (last in window): on target (0.94); a=7: 8 frames back (out of window): LOST (0.00); a=15: 16 frames back: LOST (0.00)

**Tables**

*SAM 2.1: recovery vs age, all sequences*

| a (side frames) | seen view t_rel | in mask window | in ptr window | n | 1st frame G / Gu | G-Gu [95% CI] | McNemar p | within 20 G / Gu | mIoU G / Gu |
|---|---|---|---|---|---|---|---|---|---|
| 0 | 1 | yes | yes | 177 | 94.9 / 84.7 | +10.2 [+5.6, +15.3] | 4.01e-05 | 99.4 / 92.7 | 83.2 / 77.1 |
| 1 | 2 | yes | yes | 177 | 94.9 / 84.7 | +10.2 [+6.2, +14.7] | 7.63e-06 | 99.4 / 93.8 | 83.2 / 77.3 |
| 3 | 4 | yes | yes | 177 | 93.2 / 83.1 | +10.2 [+5.6, +15.3] | 0.000121 | 98.9 / 92.7 | 82.8 / 76.4 |
| 5 | 6 | yes | yes | 177 | 91.0 / 83.6 | +7.3 [+3.4, +11.9] | 0.000977 | 98.3 / 92.1 | 82.2 / 76.5 |
| 7 | 8 | no | yes | 177 | 83.1 / 82.5 | +0.6 [-1.1, +2.8] | 1 | 91.5 / 92.1 | 76.4 / 76.7 |
| 10 | 11 | no | yes | 177 | 84.7 / 84.2 | +0.6 [+0.0, +1.7] | 1 | 93.2 / 92.7 | 77.4 / 77.2 |
| 15 | 16 | no | no | 177 | 84.7 / 85.3 | -0.6 [-2.8, +1.7] | 1 | 93.2 / 94.4 | 76.7 / 76.8 |
| 20 | 21 | no | no | 177 | 83.6 / 83.6 | +0.0 [+0.0, +0.0] | 1 | 92.7 / 93.2 | 77.1 / 76.7 |
| 30 | 31 | no | no | 177 | 83.6 / 82.5 | +1.1 [-1.1, +3.4] | 0.625 | 93.8 / 92.7 | 77.7 / 76.7 |
| 60 | 61 | no | no | 177 | 83.1 / 82.5 | +0.6 [+0.0, +1.7] | 1 | 92.7 / 92.1 | 75.9 / 75.6 |
| 90 | 91 | no | no | 177 | 83.6 / 83.6 | +0.0 [-1.7, +1.7] | 1 | 93.8 / 93.2 | 76.7 / 77.0 |

*SAMITE: recovery vs age, all sequences — 177 of 177 sequences*

| a (side frames) | seen view t_rel | in mask window | in ptr window | n | 1st frame G / Gu | G-Gu [95% CI] | McNemar p | within 20 G / Gu | mIoU G / Gu |
|---|---|---|---|---|---|---|---|---|---|
| 0 | 1 | yes | yes | 177 | 94.4 / 84.2 | +10.2 [+5.6, +15.3] | 0.000121 | 98.9 / 96.0 | 82.8 / 77.9 |
| 1 | 2 | yes | yes | 177 | 92.7 / 84.2 | +8.5 [+4.0, +13.0] | 0.000729 | 98.9 / 96.0 | 82.7 / 78.2 |
| 3 | 4 | yes | yes | 177 | 92.7 / 84.2 | +8.5 [+4.0, +13.0] | 0.000729 | 98.9 / 96.6 | 82.6 / 78.2 |
| 5 | 6 | yes | yes | 177 | 90.4 / 86.4 | +4.0 [+1.1, +7.3] | 0.0391 | 98.3 / 96.0 | 81.5 / 77.7 |
| 7 | 8 | no | yes | 177 | 85.3 / 84.2 | +1.1 [-1.7, +4.5] | 0.727 | 95.5 / 94.9 | 78.5 / 77.9 |
| 10 | 11 | no | yes | 177 | 85.9 / 85.3 | +0.6 [+0.0, +1.7] | 1 | 96.0 / 96.6 | 79.4 / 78.8 |
| 15 | 16 | no | no | 177 | 86.4 / 85.3 | +1.1 [-1.7, +4.0] | 0.688 | 96.0 / 96.0 | 78.8 / 78.4 |
| 20 | 21 | no | no | 177 | 87.6 / 85.9 | +1.7 [-0.6, +4.5] | 0.375 | 95.5 / 94.9 | 78.2 / 77.7 |
| 30 | 31 | no | no | 177 | 84.2 / 84.2 | +0.0 [-1.7, +1.7] | 1 | 94.9 / 94.4 | 78.2 / 77.7 |
| 60 | 61 | no | no | 177 | 83.1 / 83.6 | -0.6 [-1.7, +0.0] | 1 | 95.5 / 94.4 | 77.2 / 77.2 |
| 90 | 91 | no | no | 177 | 84.2 / 84.2 | +0.0 [+0.0, +0.0] | 1 | 96.6 / 96.6 | 78.9 / 78.9 |

---

## Experiment H — Query-conditioned memory retrieval

**Question**

```text
Experiment H — Query-conditioned memory retrieval
F1–F4 choose a frame without knowing what the returning object looks like, but an online tracker has the current RGB frame.

Historical object memory [Front | Side | Back | Other] → feature matching ◄ current frame → retrieve top-K → SAM memory attention → prediction

H1 DINOv2 global | H2 DINOv3 global | H3 SAM image features | H4 Dense patch-level matching | H5 Spatially structured object matching | H6 V-JEPA
The current-frame query must be obtained without using the ground-truth target box.
The objective is to approach F5's 96% recovery using only available observations.
```

**Setup.** SAM 2.1 on Em_g30. On every frame after the history, one protected memory is re-retrieved from the tracker's own history observations by matching the full current frame (no GT box) against them.

**Answer.** Yes. Causal retrieval from the current frame reaches the oracle: H4 (DINOv3 dense patch matching) 96.6% (+6.8 vs E, p = 5e-4), H1/H5 95.5% = F5. All six methods improve on E; retrieval lands within 30 deg of the returning view in most hard sequences. SAMITE: H1, H2, H4 and H5 all reach 94.9% = its own F5 oracle (+5.1 vs E).

**Videos**

[![H_clip-002968_obj28](gifs/doc/H_clip-002968_obj28.gif)](videos/doc/H_clip-002968_obj28.mp4)

[H_clip-002968_obj28.mp4](videos/doc/H_clip-002968_obj28.mp4) — E: nothing protected: LOST (0.00); H1: DINOv2 global: on target (0.99); H4: DINOv3 dense: on target (0.99); F5: oracle view: on target (0.99)

[![H_clip-002843_obj12](gifs/doc/H_clip-002843_obj12.gif)](videos/doc/H_clip-002843_obj12.mp4)

[H_clip-002843_obj12.mp4](videos/doc/H_clip-002843_obj12.mp4) — E: nothing protected: LOST (0.00); H1: DINOv2 global: on target (0.93); H4: DINOv3 dense: on target (0.94); F5: oracle view: on target (0.94)

[![H_clip-003215_obj6](gifs/doc/H_clip-003215_obj6.gif)](videos/doc/H_clip-003215_obj6.mp4)

[H_clip-003215_obj6.mp4](videos/doc/H_clip-003215_obj6.mp4) — E: nothing protected: LOST (0.41); H1: DINOv2 global: LOST (0.41); H4: DINOv3 dense: LOST (0.41); F5: oracle view: LOST (0.41)

**Tables**

*SAM 2.1: re-detection after the gap*

| condition | 1st frame | within 20 | mIoU | vs E: diff [95% CI] | McNemar p | vs F5: diff [95% CI] | McNemar p | share of F5-E gap |
|---|---|---|---|---|---|---|---|---|
| B: unseen (reference) | 89.8 | 94.9 | 79.5 | +0.0 [+0.0, +0.0] | 1 | -5.6 [-9.6, -1.7] | 0.0129 | 0% |
| E: nothing protected | 89.8 | 94.9 | 79.6 | - | - | -5.6 [-9.6, -1.7] | 0.0129 | 0% |
| H1 DINOv2 global | 95.5 | 99.4 | 83.8 | +5.6 [+2.3, +9.6] | 0.00635 | +0.0 [-1.7, +1.7] | 1 | 100% |
| H2 DINOv3 global | 94.9 | 98.3 | 82.7 | +5.1 [+1.1, +9.0] | 0.0225 | -0.6 [-2.8, +1.1] | 1 | 90% |
| H3 SAM 2.1 image features (global) | 94.4 | 98.9 | 83.1 | +4.5 [+1.1, +8.5] | 0.0386 | -1.1 [-4.0, +1.7] | 0.688 | 80% |
| H4 DINOv3 dense patch matching | 96.6 | 99.4 | 83.7 | +6.8 [+3.4, +10.7] | 0.000488 | +1.1 [+0.0, +2.8] | 0.5 | 120% |
| H5 DINOv3 spatially structured (template) | 95.5 | 98.9 | 83.2 | +5.6 [+1.7, +10.2] | 0.0129 | +0.0 [-1.7, +1.7] | 1 | 100% |
| H6 V-JEPA 2 global | 94.4 | 98.9 | 83.2 | +4.5 [+0.6, +9.0] | 0.0574 | -1.1 [-3.4, +1.1] | 0.625 | 80% |
| F5 oracle closest viewpoint (fixed) | 95.5 | 98.9 | 83.4 | +5.6 [+1.7, +10.2] | 0.0129 | - | - | 100% |
| C: seen at init (reference) | 95.5 | 98.9 | 83.3 | +5.6 [+1.7, +10.2] | 0.0129 | +0.0 [-2.3, +2.3] | 1 | 100% |

*SAM 2.1: what was retrieved*

| method | median view distance, 1st frame (deg) | within 30 deg, 1st frame | same frame as oracle, 1st frame | within 30 deg, all 20 frames |
|---|---|---|---|---|
| H1 DINOv2 global | 26 | 61.6% | 20.3% | 40.7% |
| H2 DINOv3 global | 23 | 66.7% | 24.9% | 41.7% |
| H3 SAM 2.1 image features (global) | 27 | 56.5% | 24.3% | 38.5% |
| H4 DINOv3 dense patch matching | 24 | 70.1% | 27.7% | 44.3% |
| H5 DINOv3 spatially structured (template) | 23 | 66.1% | 27.1% | 41.3% |
| H6 V-JEPA 2 global | 36 | 42.9% | 14.7% | 29.7% |
| oracle (F5) | 17 | 100.0% | 100.0% | 100.0% |

*SAMITE: re-detection after the gap (same retrieval) — 177 of 177 sequences*

| condition | 1st frame | within 20 | mIoU | vs E: diff [95% CI] | McNemar p | vs F5: diff [95% CI] | McNemar p | share of F5-E gap |
|---|---|---|---|---|---|---|---|---|
| B: unseen (reference) | 89.8 | 97.2 | 80.2 | +0.0 [+0.0, +0.0] | 1 | -5.1 [-9.0, -1.1] | 0.0225 | 0% |
| E: nothing protected | 89.8 | 97.2 | 80.0 | - | - | -5.1 [-9.0, -1.1] | 0.0225 | 0% |
| H1 DINOv2 global | 94.9 | 98.9 | 83.0 | +5.1 [+2.3, +8.5] | 0.00391 | +0.0 [-2.3, +2.3] | 1 | 100% |
| H2 DINOv3 global | 94.9 | 98.9 | 83.1 | +5.1 [+1.7, +9.0] | 0.0117 | +0.0 [-1.7, +1.7] | 1 | 100% |
| H3 SAM 2.1 image features (global) | 93.8 | 98.9 | 82.4 | +4.0 [+0.6, +7.9] | 0.0654 | -1.1 [-3.4, +1.1] | 0.625 | 78% |
| H4 DINOv3 dense patch matching | 94.9 | 99.4 | 83.1 | +5.1 [+1.7, +9.0] | 0.0117 | +0.0 [-1.7, +1.7] | 1 | 100% |
| H5 DINOv3 spatially structured (template) | 94.9 | 99.4 | 83.1 | +5.1 [+1.7, +9.0] | 0.0117 | +0.0 [-2.3, +2.3] | 1 | 100% |
| H6 V-JEPA 2 global | 93.2 | 98.9 | 82.8 | +3.4 [+0.0, +6.8] | 0.109 | -1.7 [-4.5, +0.6] | 0.375 | 67% |
| F5 oracle closest viewpoint (fixed) | 94.9 | 98.9 | 83.1 | +5.1 [+1.1, +9.0] | 0.0225 | - | - | 100% |
| C: seen at init (reference) | 96.0 | 98.9 | 83.2 | +6.2 [+2.3, +10.7] | 0.00739 | +1.1 [-1.7, +4.0] | 0.688 | 122% |

---

## Experiment I — Retrieval with an unseen vs a seen viewpoint

**Question**

```text
Experiment I — Does retrieval help when the viewpoint is unseen?
Apply the identical retrieval mechanism to both B and E.
I-B: Front → Side → Gap → Back          (returning viewpoint never observed)
I-E: Front → Back → Side → Gap → Back   (returning viewpoint previously observed)

Matrix: Method × {B: Unseen, E: Seen, Benefit of prior exposure}
```

**Setup.** Identical retrieval in Bm (the returning view is never in the history; every history frame is >= 90 deg away) and Em.

**Answer.** No. In B every method stays within −1.7 to +1.1 points of default (none significant); retrieved frames are 119–134 deg away (median). The whole gain needs prior exposure: E−B = +8.5 points for H4 (p = 6e-5).

**Videos**

[![I_clip-002968_obj28](gifs/doc/I_clip-002968_obj28.gif)](videos/doc/I_clip-002968_obj28.mp4)

[I_clip-002968_obj28.mp4](videos/doc/I_clip-002968_obj28.mp4) — B unseen: default: LOST (0.00); B unseen: + H4 retrieval: LOST (0.00); E seen: default: LOST (0.00); E seen: + H4 retrieval: on target (0.99)

[![I_clip-002843_obj12](gifs/doc/I_clip-002843_obj12.gif)](videos/doc/I_clip-002843_obj12.mp4)

[I_clip-002843_obj12.mp4](videos/doc/I_clip-002843_obj12.mp4) — B unseen: default: LOST (0.00); B unseen: + H4 retrieval: LOST (0.00); E seen: default: LOST (0.00); E seen: + H4 retrieval: on target (0.94)

[![I_clip-003215_obj6](gifs/doc/I_clip-003215_obj6.gif)](videos/doc/I_clip-003215_obj6.mp4)

[I_clip-003215_obj6.mp4](videos/doc/I_clip-003215_obj6.mp4) — B unseen: default: LOST (0.41); B unseen: + H4 retrieval: LOST (0.41); E seen: default: LOST (0.41); E seen: + H4 retrieval: LOST (0.41)

**Tables**

*Experiment matrix (1st-frame re-detection %)*

| method | B: unseen | E: seen | benefit of prior exposure E-B [95% CI] | McNemar p | B vs default B | p | E vs default E | p |
|---|---|---|---|---|---|---|---|---|
| Default SAM 2.1 (nothing protected) | 89.8 | 89.8 | +0.0 [+0.0, +0.0] | 1 | +0.0 | 1 | +0.0 | 1 |
| Random historical frame | 88.1 | 93.2 | +5.1 [+2.3, +8.5] | 0.00391 | -1.7 | 0.508 | +3.4 | 0.18 |
| H1 DINOv2 global | 89.3 | 95.5 | +6.2 [+2.3, +10.7] | 0.00739 | -0.6 | 1 | +5.6 | 0.00635 |
| H2 DINOv3 global | 88.7 | 94.9 | +6.2 [+2.3, +10.7] | 0.00739 | -1.1 | 0.727 | +5.1 | 0.0225 |
| H3 SAM features | 91.0 | 94.4 | +3.4 [+0.0, +7.3] | 0.146 | +1.1 | 0.688 | +4.5 | 0.0386 |
| H4 DINOv3 dense | 88.1 | 96.6 | +8.5 [+4.5, +13.0] | 6.1e-05 | -1.7 | 0.453 | +6.8 | 0.000488 |
| H5 DINOv3 spatial | 90.4 | 95.5 | +5.1 [+1.1, +9.6] | 0.0352 | +0.6 | 1 | +5.6 | 0.0129 |
| H6 V-JEPA 2 | 90.4 | 94.4 | +4.0 [+0.6, +7.9] | 0.0654 | +0.6 | 1 | +4.5 | 0.0574 |
| Oracle closest history view (fixed) | 87.6 | 95.5 | +7.9 [+4.0, +12.4] | 0.000519 | -2.3 | 0.219 | +5.6 | 0.0129 |

*Same, mIoU over the 20 reappearance frames*

| method | B | E | E-B [95% CI] |
|---|---|---|---|
| Default SAM 2.1 (nothing protected) | 79.5 | 79.6 | +0.0 [-0.0, +0.1] |
| Random historical frame | 79.1 | 82.0 | +2.9 [+0.9, +5.3] |
| H1 DINOv2 global | 80.4 | 83.8 | +3.5 [+1.3, +6.0] |
| H2 DINOv3 global | 79.6 | 82.7 | +3.1 [+0.7, +5.8] |
| H3 SAM features | 79.0 | 83.1 | +4.1 [+1.7, +6.9] |
| H4 DINOv3 dense | 79.3 | 83.7 | +4.4 [+1.9, +7.2] |
| H5 DINOv3 spatial | 79.6 | 83.2 | +3.5 [+1.0, +6.4] |
| H6 V-JEPA 2 | 79.3 | 83.2 | +3.9 [+1.7, +6.6] |
| Oracle closest history view (fixed) | 78.5 | 83.4 | +4.9 [+2.5, +7.9] |

*View distance of the frame retrieved in B*

| method | B median | B min |
|---|---|---|
| H1 DINOv2 global | 122 | 90 |
| H2 DINOv3 global | 120 | 90 |
| H3 SAM features | 121 | 90 |
| H4 DINOv3 dense | 119 | 90 |
| H5 DINOv3 spatial | 126 | 90 |
| H6 V-JEPA 2 | 134 | 90 |

---

## Experiment J — How many stored memories does retrieval need?

**Question**

```text
Experiment J — How much memory do we actually need?
Keep top-1 retrieval unchanged while restricting the number of historical memories available for retrieval:
1, 2, 4, 8, 16, 32 stored memories × {Random, FIFO, Diversity, Clustering}; All = 96.6% reference.

Can we obtain the performance of full-history retrieval using only four or eight incrementally selected historical memories?
```

**Setup.** H4 retrieval on Em_g30, but retrieval may only choose from a bank of N memories kept while tracking the history (Random = reservoir, FIFO = most recent N, Diversity = incremental max-diversity, Clustering = k-means medoids).

**Answer.** Eight: yes. A Diversity bank of 8 matches full history exactly (96.6%, 12/18 hard sequences recovered). Four: not quite; the best is Clustering 94.4% (−2.3 [−4.5, −0.6] vs All). FIFO never helps because its bank never contains the returning view.

**Videos**

[![J_clip-002968_obj28](gifs/doc/J_clip-002968_obj28.gif)](videos/doc/J_clip-002968_obj28.mp4)

[J_clip-002968_obj28.mp4](videos/doc/J_clip-002968_obj28.mp4) — FIFO, 8 stored: LOST (0.00); Diversity, 4 stored: LOST (0.00); Diversity, 8 stored: on target (0.99); All history (H4): on target (0.99)

[![J_clip-002843_obj12](gifs/doc/J_clip-002843_obj12.gif)](videos/doc/J_clip-002843_obj12.mp4)

[J_clip-002843_obj12.mp4](videos/doc/J_clip-002843_obj12.mp4) — FIFO, 8 stored: LOST (0.00); Diversity, 4 stored: LOST (0.00); Diversity, 8 stored: on target (0.93); All history (H4): on target (0.94)

[![J_clip-003215_obj6](gifs/doc/J_clip-003215_obj6.gif)](videos/doc/J_clip-003215_obj6.mp4)

[J_clip-003215_obj6.mp4](videos/doc/J_clip-003215_obj6.mp4) — FIFO, 8 stored: LOST (0.41); Diversity, 4 stored: LOST (0.41); Diversity, 8 stored: LOST (0.41); All history (H4): LOST (0.41)

**Tables**

*1st-frame re-detection (%)*

| stored memories | Random | FIFO | Diversity | Clustering |
|---|---|---|---|---|
| 1 | 92.7 | 89.8 | 89.8 | 92.7 |
| 2 | 92.7 | 89.3 | 89.8 | 94.4 |
| 4 | 93.8 | 89.3 | 93.2 | 94.4 |
| 8 | 93.8 | 89.3 | 96.6 | 94.9 |
| 16 | 94.9 | 88.7 | 95.5 | 94.9 |
| 32 | 94.9 | 91.0 | 97.2 | 96.0 |
| All | 96.6 (H4) | | | |

*Of the 18 sequences that fail without protection: recovered*

| stored memories | Random | FIFO | Diversity | Clustering |
|---|---|---|---|---|
| 1 | 10/18 | 5/18 | 5/18 | 8/18 |
| 2 | 9/18 | 5/18 | 3/18 | 10/18 |
| 4 | 10/18 | 5/18 | 7/18 | 11/18 |
| 8 | 11/18 | 5/18 | 12/18 | 12/18 |
| 16 | 12/18 | 4/18 | 13/18 | 12/18 |
| 32 | 12/18 | 4/18 | 13/18 | 12/18 |
| All | 12/18 | | | |

*Does the bank still contain the returning view? (% within 30 deg)*

| stored memories | Random | FIFO | Diversity | Clustering |
|---|---|---|---|---|
| 1 | 20.3 | 0.0 | 0.0 | 14.1 |
| 2 | 29.9 | 0.0 | 4.0 | 26.0 |
| 4 | 42.4 | 0.0 | 22.6 | 42.9 |
| 8 | 60.5 | 0.0 | 49.2 | 58.2 |
| 16 | 73.4 | 0.0 | 70.6 | 75.7 |
| 32 | 88.7 | 7.3 | 80.8 | 89.3 |

*Paired tests vs full history (H4) and vs nothing protected*

| variant | vs All: diff [95% CI] | p | vs nothing protected: diff | p |
|---|---|---|---|---|
| Random 4 | -2.8 [-5.6, -0.6] | 0.0625 | +4.0 | 0.0923 |
| Random 8 | -2.8 [-5.6, -0.6] | 0.0625 | +4.0 | 0.118 |
| FIFO 4 | -7.3 [-11.9, -3.4] | 0.000977 | -0.6 | 1 |
| FIFO 8 | -7.3 [-11.9, -3.4] | 0.000977 | -0.6 | 1 |
| Diversity 4 | -3.4 [-6.2, -1.1] | 0.0312 | +3.4 | 0.0703 |
| Diversity 8 | +0.0 [+0.0, +0.0] | 1 | +6.8 | 0.000488 |
| Clustering 4 | -2.3 [-4.5, -0.6] | 0.125 | +4.5 | 0.0574 |
| Clustering 8 | -1.7 [-4.0, +0.0] | 0.25 | +5.1 | 0.0352 |

---

## LaSOT — viewpoint-change subset (standard benchmark evaluation)

**Question**

```text
Download LaSOT (Large-scale Single Object Tracking) dataset only viewpoint change subset.
[then] run SAM 2.1, SAM 3.1 and DAM4SAM on it; make the same failure videos for LaSOT; only generate where DAM4SAM failed.
```

**Setup.** 153 LaSOT sequences (38 categories) whose LaSOT attributes include viewpoint change (VC). Each tracker is initialized with the GT box on frame 1 and runs online over the whole sequence (one-pass evaluation, no re-initialization). Standard LaSOT metrics: Success AUC (area under the IoU-threshold curve), normalized precision AUC, precision at 20 px; frames flagged absent are not scored. Experiments A–J were **not** run here: LaSOT has only 2D boxes, no object pose, so the returning-viewpoint frames those experiments need cannot be identified. SAMITE was not run on LaSOT.

**Failure events** use the HOT3D rule: target present and IoU < 0.1 for ≥ 5 consecutive frames; the event ends when the target is absent or IoU ≥ 0.1 again. *Recovered* = a later frame with IoU ≥ 0.5.

**Tables**

*Benchmark scores (%), mean over 153 sequences*

| tracker | Success AUC | Norm. precision AUC | Norm. precision @0.2 | Precision @20 px |
|---|---|---|---|---|
| SAM 2.1 | 71.8 | 75.2 | 80.4 | 77.6 |
| SAM 3.1 | 68.1 | 70.2 | 74.3 | 69.0 |
| DAM4SAM | 77.2 | 81.5 | 87.0 | 83.7 |

*Success AUC (%), HOT3D vs LaSOT* (both: mean over sequences of the AUC over overlap thresholds 0:0.05:1, success = IoU > threshold, absent frames count in the denominator as failures as in the LaSOT toolkit; HOT3D = main study, 260 clips × 150 frames, amodal GT box, frame 0 not scored; LaSOT = 153 VC sequences)

| tracker | HOT3D (260) | LaSOT VC (153) |
|---|---|---|
| SAM 2.1 | 81.2 | 71.8 |
| SAM 3.1 | 80.5 | 68.1 |
| DAM4SAM | 81.1 | 77.2 |
| SAMITE | 81.0 | not run |

*Failure events (of 153 sequences)*

| tracker | events | sequences with a failure | recovered events | median event length (frames) | failed frames |
|---|---|---|---|---|---|
| SAM 2.1 | 244 | 62 | 136 (56%) | 50 | 56306 |
| SAM 3.1 | 390 | 67 | 268 (69%) | 24 | 55604 |
| DAM4SAM | 250 | 46 | 190 (76%) | 13 | 13553 |

**Videos** (46 sequences where DAM4SAM fails; 4 shown here, the other 42 are not in this repo). Three panels, one per tracker; green = GT box, red = predicted box, FAIL while that tracker is in a failure event. Each video opens with 2 s of frame 1 and its init box, then shows 2 s before to 1 s after every failure event (capped at 8 s) and the recovery frame; the frame counter shows where it jumps.

[![sheep-19](gifs/lasot/sheep-19.gif)](videos/lasot/sheep-19.mp4)

[sheep-19.mp4](videos/lasot/sheep-19.mp4) — SAM 2.1: 4 event(s), longest 238 frames from frame 3432, recovered at 3689; SAM 3.1: 4 event(s), longest 1043 frames from frame 3432, never recovered; DAM4SAM: 3 event(s), longest 1887 frames from frame 1355, recovered at 3242

[![helmet-13](gifs/lasot/helmet-13.gif)](videos/lasot/helmet-13.mp4)

[helmet-13.mp4](videos/lasot/helmet-13.mp4) — SAM 2.1: 14 event(s), longest 97 frames from frame 2189, recovered at 2306; SAM 3.1: 8 event(s), longest 108 frames from frame 1511, recovered at 2184; DAM4SAM: 10 event(s), longest 873 frames from frame 2249, never recovered

[![tank-14](gifs/lasot/tank-14.gif)](videos/lasot/tank-14.mp4)

[tank-14.mp4](videos/lasot/tank-14.mp4) — SAM 2.1: 2 event(s), longest 2808 frames from frame 529, never recovered; SAM 3.1: 1 event(s), longest 73 frames from frame 529, recovered at 602; DAM4SAM: 2 event(s), longest 840 frames from frame 529, recovered at 1369

[![racing-9](gifs/lasot/racing-9.gif)](videos/lasot/racing-9.mp4)

[racing-9.mp4](videos/lasot/racing-9.mp4) — SAM 2.1: 5 event(s), longest 816 frames from frame 956, recovered at 1788; SAM 3.1: 11 event(s), longest 402 frames from frame 2467, never recovered; DAM4SAM: 9 event(s), longest 815 frames from frame 956, recovered at 1792

