# Distance vs. Accuracy of Perceptual Hashes: Experiment Protocol

Version 4.9 · 11 December 2026 · Jose Luis del Valle

## Introduction

### Background

A **perceptual hash** is a short fingerprint of what an image looks like. Unlike a cryptographic hash, which changes completely when a single bit of the file changes, a perceptual hash is designed to stay the same, or nearly the same, when the image is re-saved, resized or slightly adjusted. Two images are compared by counting how many bits of their fingerprints differ, the **Hamming distance**. A small distance means "looks the same"; a large distance means "looks different".

This property makes perceptual hashes attractive for **media provenance**. A device that captures or publishes a photograph can compute its fingerprint and record it, for example on a distributed ledger, at almost no cost: a 64-bit hash is 8 bytes. Later, anyone holding a copy can hash it again and compare. If the distance is small, the copy is probably the same picture, perhaps compressed or resized along the way. If the distance is large, the picture may have been edited.

The difficulty is that "looks the same" is not "says the same". Some harmless changes, such as a slight rotation, move the fingerprint noticeably. Some edits that change the meaning of a picture, such as erasing a small object, may barely move it at all. Whether the Hamming distance can separate harmless changes from content-altering edits, and where the decision lines should be drawn, has not been measured systematically for the hashes that small, low-power devices can afford to run. A systematic literature review of 56 primary studies on perceptual hashing and ledger-based provenance found no study that quantifies this trade-off.

### What the experiment does

The experiment takes **2,000 photographs** from the public COCO 2017 dataset and makes many controlled copies of each one:

- **24 benign copies**: changes that keep the content, such as JPEG and WebP re-compression, resizing, brightness and contrast changes, noise, blur, sharpening, small rotations and border crops, each at fixed strengths.
- **Up to 15 content-altering copies**: an object is inserted from another photograph, a real object is erased, or an object is duplicated within the same photograph, each covering 1, 2, 5, 10 or 20% of the image.

Each copy differs from its original by exactly one change, so any change in the fingerprint can be attributed to it. The object outlines published with COCO make it possible to place, erase and measure edits precisely.

Every original and every copy is fingerprinted with four widely used 64-bit perceptual hashes, **aHash, dHash, pHash and wHash**, and the distance between each copy and its original is recorded. Using all 2,000 photographs, the experiment then measures, for every possible decision distance, how many benign copies would be wrongly flagged and how many altered copies would be wrongly accepted.

### The decision rule and the error measures

For each hash, a copy at distance *d* from its original is flagged as altered if *d* is greater than a decision distance *t*, and accepted otherwise. For every *t* from 0 to 64 bits the experiment reports:

- the **false positive rate** FPR(*t*): the share of benign copies flagged as altered;
- the **false negative rate** FNR(*t*): the share of altered copies accepted as authentic;
- the **balanced error rate** BER(*t*), their average, as a neutral summary.

Wrongly accepting an altered image is treated as the more serious error, so the two rates are always shown separately, next to their average. Four reference points are marked on the curves: the distance at which false positives fall to 5% (τ_high), the largest distance at which false negatives stay at or below 5% (τ_low), the point where the two rates are equal, and the point of lowest balanced error. With two thresholds, a copy is accepted at or below τ_low, flagged above τ_high, and escalated to a stronger check or a person in between. If no distance keeps false negatives at or below 5%, because some edits leave the hash unchanged, τ_low is undefined; this is reported as a finding.

### What the results will tell

For each of the four hashes the experiment reports how well it tolerates benign changes, how well it detects edits of each type and size, the smallest edit it reliably detects, what each choice of threshold costs in both kinds of error, and how it compares with the other three on the same photographs. The intended reader is the designer of a device or service that must decide which hash to use and where to set its thresholds.

### Design principles

- **One change per copy**, never combinations, so effects can be attributed.
- **Every photograph counts.** All 2,000 originals are used in every analysis; uncertainty is measured by resampling whole photographs, since the copies of one photograph are related.
- **Everything is pre-registered** in this protocol before the data are analysed: questions, rules, error measures and the handling of undefined thresholds.
- **Everything is reproducible**: each step is a separate open-source script that reads only the output of the steps before it, uses fixed random seeds, and writes records of its settings, software versions and the SHA-256 checksum of every file it produces.

### Overview of the steps

The experiment has 21 steps in six groups, plus step 9b. The scripts published so far carry out steps 3 to 15.

```mermaid
flowchart TB
  subgraph G0["Fix the protocol"]
    direction LR
    S1["<b>1. Criteria table</b><br/>literature, document"]
    S2["<b>2. Pre-register protocol</b><br/>document"]
    S1 --> S2
  end
  subgraph G1["Build the dataset"]
    direction LR
    S3["<b>3. Originals</b><br/>2,000 COCO images"]
    S4["<b>4. Partition</b><br/>1,000 / 1,000 groups"]
    S5["<b>5. Catalogues</b><br/>24 benign + 15 altering"]
    S6["<b>6. Copies</b><br/>generate and store all"]
    S7["<b>7. Visual QA</b><br/>contact sheets"]
    S3 --> S4 --> S5 --> S6 --> S7
  end
  subgraph G2["Hash and measure"]
    direction LR
    S8["<b>8. Hashing</b><br/>aHash, dHash, pHash, wHash"]
    S9["<b>9. Distances</b><br/>copy to original, unrelated pairs"]
    S10["<b>10. Checks</b><br/>sanity checks, counts per cell"]
    S9b["<b>9b. Pinned photo</b><br/>distance to every original"]
    S8 --> S9 --> S10 --> S9b
  end
  subgraph G3["Ceiling, distances, separation"]
    direction LR
    S11["<b>11a. Ceiling</b><br/>axis ceiling, 32 bits"]
    S11b["<b>11b. Describe</b><br/>copy distances"]
    S11c["<b>11c. Benign</b><br/>per original: hashes, distances"]
    S11d["<b>11d. Altering</b><br/>same, plus mask share"]
    S12["<b>12. Separation</b><br/>Wilcoxon, AUC"]
    S11 --> S11b --> S11c --> S11d --> S12
  end
  subgraph G4["Error curves"]
    direction LR
    S13["<b>13. Curves</b><br/>FPR, FNR, BER"]
    S14["<b>14. Intervals</b><br/>bootstrap, beta-binomial"]
    S15["<b>15. Cell check</b><br/>check each cell"]
    S17["<b>17. Error vs t</b><br/>four hashes, τ_high"]
    S17b["<b>17b. FNR vs α</b><br/>false-alarm budget"]
    S13 --> S14 --> S15 --> S17 --> S17b
  end
  subgraph G5["Break down and compare"]
    direction LR
    S19["<b>19. Breakdown</b><br/>by edit, area, cell"]
    S20["<b>20. Compare</b><br/>hashes, paired"]
    S19 --> S20
  end
  subgraph G6["Still to do"]
    direction LR
    SQ4["<b>Q4 features</b><br/>image characteristics"]
    SB["<b>β study</b><br/>vary β (τ_low)"]
    S21["<b>21. Report</b><br/>per hash"]
    SQ4 ~~~ SB ~~~ S21
  end
  G0 --> G1 --> G2 --> G3 --> G4 --> G5 --> G6
  classDef this fill:#0b5cad,stroke:#0b5cad,color:#ffffff,stroke-width:3px
  classDef other fill:#cfe3f7,stroke:#0b5cad,color:#0b2a4a
  classDef manual fill:#eeeeee,stroke:#888888,color:#333333
  classDef pending fill:#ffffff,stroke:#999999,color:#555555,stroke-dasharray:4 3
  class S3,S4,S5,S6,S7,S8,S9,S10,S9b,S11,S11b,S11c,S11d,S12,S13,S14,S15,S17,S17b,S19,S20 other
  class S1,S2 manual
  class SQ4,SB,S21 pending
```

**Light blue:** the finished scripts (P1S1 · P1S1_COCO_Dataset_Retriever, step 3; P1S2 · P1S2_Copy_Generator, steps 4–7; P1S3 · P1S3_Hash_Distances, steps 8–10; P1S3b · P1S3b_Pinned_Reference, step 9b; P1S4 · P1S4_Analysis_P1_Error_curves, steps 11a, 11b and 12–15; P1S4b · P1S4b_Benign_Transformation_Analysis, steps 11c and 11d; P1S5 · P1S5_Analysis_P2_Hash_Comparison, steps 17, 17b, 19 and 20). Step 18 was dropped in version 4.2. **Grey:** protocol documents, not scripts. **Dashed:** steps not started yet.

## 1. Research questions

P0 and Q1–Q4 are answered by Analysis P2 and the report (step 21). Analysis P1 has a narrower objective, set out after the table.

| Code | Question |
| --- | --- |
| P0 | Can the normalized Hamming distance between perceptual hashes distinguish edits that change the content from benign transformations? This is not guaranteed: the distance measures global perceptual change, not semantic change. The experiment measures how much the two kinds of distance overlap, for each hash and each kind of change. |
| Q1 | Which hash detects content-altering edits best? |
| Q2 | Which hash tolerates benign transformations best? |
| Q3 | Which hash offers the best operating point overall, taking all benign and all editing types together? |
| Q4 | Exploratory: which image characteristics make detection harder? |

**Objective of Analysis P1: the axis ceiling.** For each of aHash, dHash, pHash and wHash, Analysis P1 measures experimentally how far apart the hashes of two unrelated photographs are: the distance ceiling. It does not answer P0 or Q1–Q4. Its product is the measured ceiling per hash, reported next to the theoretical ceiling of 32 bits (the expected distance between a hash and an independent, uniformly random 64-bit hash):

- the distribution of the 2,000 unrelated-pair distances: mean, median, IQR, 5th and 95th percentiles, minimum and maximum;
- the spread over single references: for each original taken as the only reference, its mean distance to the other 1,999;
- one illustrative line: the distances from the pinned photograph (section 6) to the 2,000 originals, with a table of one row per original giving its four hashes, the photograph's four hashes and the four distances.

The measured ceiling and the theoretical 32 bits are drawn as reference lines on the plots of copy distances in Analysis P2. They show how close a copy's distance comes to that of an unrelated photograph. The ceiling is descriptive: it enters no error rate, threshold or statistical test.

## 2. Scope and limitations

These statements apply to every result of the experiment.

**Scope**

- **A threshold is not proof of integrity.** Crossing or not crossing a threshold is a screening approximation, not a guarantee that an image is authentic. The escalation band exists for this reason.
- **Hamming distance measures appearance, not meaning.** Whether it tracks semantic content is the question the experiment asks (P0); it is not assumed.
- **The curves are measurements, not validated recommendations.** The error rates are measured on these 2,000 photographs. This version recommends no operating point and uses no held-out validation; the reference points describe the curves and are not claims that a rate will be achieved on new images.
- **No compound transformations.** Each copy carries exactly one transformation.
- **No adversarial attacks.** All edits are classical (non-AI) operations, not designed to fool a specific hash.
- **Geometric changes are limited.** Flips, 90° rotations and large crops are excluded, because these four hashes are not built to survive them and they would dominate the false positives.
- **The contested band is not studied.** Only clearly benign and clearly content-altering changes are included.

**Limitations**

- **Copy-move at 20% is often impossible.** A copy scaled to 20% of the image often cannot be placed without overlapping its source object; in the pilot, 17 of 50 originals (34%) had no such copy.
- **Removal exists for only part of the originals,** and not a random part: only originals with an object of about the target size get a removal copy (123 of 250 cells in the pilot, 49%). Comparisons between edit types are therefore paired.
- **Unequal counts per cell.** Not-applicable cells give cells different numbers of observations. Rates use equal weight per cell, and the counts per cell are published.
- **Edits are easier to detect than real-world manipulations.** Classical inpainting leaves visible smears on large removals, and large pasted objects look out of context.
- **The originals are not pristine.** COCO images are JPEG files, so the re-encoding cells start from images already compressed once.
- **Rotations leave black corners**, because the canvas is kept. The corners are part of the change the hashes see; in the pilot, the 5° rotation caused most false alarms.
- **Duplicates are detected only when identical.** A re-saved or resized copy of the same photograph would not be caught.
- **One dataset.** All results come from COCO photographs; transfer to other collections is not tested.
- **Discrete distances.** A 64-bit hash gives 65 distance values, so realized error rates move in steps and rarely hit a target exactly. Exact realized rates are reported.
- **Exact pixel replication is guaranteed only in the same software environment** (section 8).
- **Licences.** COCO images carry individual Flickr licences, some of which may restrict publishing derivatives. Each original's licence id is recorded so that images can be filtered before copies are shared.

## 3. Design summary

| Element | Choice |
| --- | --- |
| Originals | 2,000 COCO 2017 photographs (train + val pool) |
| Copies per original | 24 benign + up to 15 content-altering (one per catalogue cell it can support) |
| Hashes | aHash, dHash, pHash, wHash, 64 bits each (ImageHash 4.3.2) |
| Distance | Hamming distance, counted in bits (0–64) |
| Data set | All 2,000 originals for every analysis. A 1,000 / 1,000 grouping made in step 4 keeps splice donors and reference pairs within a group; it takes no part in any result |
| Error measures | Per hash, for *t* = 0–64 bits with the rule "flag as altered if *d* > *t*": false positive rate, false negative rate, balanced error rate |
| Reference points | τ_high at 5% in two co-primary regimes (version 4.8): rotations accepted (false positive rate over the 24 benign cells) and rotations excluded (over the 21 cells other than rotate 1°, 2° and 5°); τ_low at 5%; equal-error point; minimum balanced error |
| Axis ceiling | 32 bits (theoretical); 2,000 pairs of unrelated photographs; one pinned real photograph (illustrative). The product of Analysis P1 |
| Analysis P1: axis ceiling | The measured distance between unrelated photographs per hash, next to the theoretical 32 bits (step 11a) |
| Analysis P2: error curves and hash comparison | Distributions of copy distances, separation (P0), error curves, reference points, uncertainty, benign and content-altering transformations per original (steps 11c and 11d), cell check (steps 11b–15); the four hashes' error rates against *t* side by side, the FNR against the false-alarm budget α (step 17b), breakdowns, hash comparison (steps 17, 17b, 19 and 20) |

## 4. The 21 steps

Each step group is carried out by one script that reads only the output of the scripts before it.

| Step | What happens | Carried out by | State |
| --- | --- | --- | --- |
| **A. Fix the protocol before any data exists** | | | |
| 1 | Criteria table: thresholds and error rates used in the literature, to justify the 5% reference rates | Document | Done |
| 2 | Pre-register: research questions, decision rule, error measures, reference rates, the undefined-τ_low rule, number of originals, master seed | This protocol | Done (version 4) |
| **B. Build the dataset** | | | |
| 3 | Select 2,000 originals from COCO train2017 + val2017 | P1S1 | Published, piloted, run on 2,000 originals |
| 4 | Group the originals 1,000 / 1,000, per original, seeded (keeps splice donors and reference pairs within a group) | P1S2 | Published, piloted, run on 2,000 originals |
| 5 | Catalogues: 24 benign and 15 content-altering cells | P1S2 | Published, piloted, run on 2,000 originals |
| 6 | Generate and store every copy; record type, strength, mask area, seed, checksum | P1S2 | Published, piloted, run on 2,000 originals |
| 7 | Visual QA: contact sheets for 50 random originals, inspected by the researcher; findings recorded | P1S2 (sheets) + researcher | Done: no copy rejected |
| **C. Hash and measure** | | | |
| 8 | Hash every original and copy with the four hashes | P1S3 | Published, piloted, run on 2,000 originals |
| 9 | Distances to the original, and 2,000 unrelated reference pairs | P1S3 | Published, piloted, run on 2,000 originals |
| 9b | Pinned reference photograph: its distance to every original | P1S3b | Written, tested, run on 2,000 originals (1 December 2026) |
| 10 | Sanity checks; counts per cell | P1S3 | Published, piloted, run on 2,000 originals |
| **D. Analysis P1: axis ceiling, all originals** | | | |
| 11a | Axis ceiling: the unrelated pairs and their single-reference spread; the pinned photograph, with the table per original; the theoretical 32 bits | P1S4 | Written, tested, run on 2,000 originals (1 December 2026; the table per original, 2 December 2026) |
| **E. Analysis P2: error curves and hash comparison, all originals** | | | |
| 11b | Describe the distributions of benign and altered copy distances, with the ceiling drawn as reference lines | P1S4 | Written, tested, run on 2,000 originals (1 December 2026) |
| 11c | Benign transformations per original: each benign copy's hash, its distance to the original and its distance to the pinned photograph, per hash | P1S4b | Written, tested, run on 2,000 originals (2 December 2026) |
| 11d | Content-altering transformations per original: each edited copy's hash, its measured mask share, its distance to the original and its distance to the pinned photograph, per hash; n/a where the protocol could not make the copy | P1S4b | Written, tested, run on 2,000 originals (2 December 2026) |
| 12 | Separation (P0): Wilcoxon, AUC | P1S4 | Written, tested, run on 2,000 originals (1 December 2026) |
| 13 | Error curves: false positive, false negative and balanced error rates; reference points | P1S4 | Written, tested, run on 2,000 originals (1 December 2026) |
| 14 | Uncertainty: bootstrap intervals and ranges, exact intervals, beta-binomial fit | P1S4 | Written, tested, run on 2,000 originals (1 December 2026) |
| 15 | Cell check: error share per cell | P1S4 | Written, tested, run on 2,000 originals (1 December 2026) |
| 16 | Held-out validation | — | Not used in this version |
| 17 | Error rates against *t*, the four hashes together: false positive and false negative rates side by side; the curves with the axis ceiling; false negatives against false positives; both reference thresholds, τ_high and τ_high without rotations | P1S5 | Written, tested, run on 2,000 originals |
| 17b | FNR against the false-alarm budget α, with α fixed in advance at 1, 2, 5, 10, 20, 30, 40 and 50%: the threshold τ(α), and the FNR and detection of all edits and of each edit type, in two views (24 benign cells; 21 without rotations), per cell, paired differences, and the floor FNR(0) and FPR(0) (version 4.5) | P1S5 | Written (1.2.0), 39 offline tests; run on 2,000 originals |
| 18 | Map of the two-threshold sweep | — | Dropped in version 4.2, with the sweep |
| 19 | Break down by edit type and mask area, by benign cell; image characteristics (Q4), computed by a separate step | P1S5 (Q4: a separate step) | Written and tested without Q4; run on 2,000 originals (Q4 not yet) |
| 20 | Compare the hashes (paired) | P1S5 | Written, tested, run on 2,000 originals |
| **F. Report** | | | |
| 21 | Report per hash; answers to P0 and Q1–Q4; limitations (section 2) | Article | Not started |

## 5. Originals and copies

**Originals (step 3, P1S1).** The pool is COCO 2017 train + val: 118,287 + 5,000 images with public object outlines. P1S1 shuffles the image ids with the master seed (20261029) and keeps, in that order, the first images that pass four rules:

1. The shorter side is at least 400 px.
2. At least one non-crowd object's filled outline covers 1–20% of the image.
3. The EXIF orientation is 1, so the outlines line up with the stored pixels.
4. Each image appears once, by COCO id and by decoded pixels.

The JPEG bytes are saved untouched. P1S2 decodes each once to 8-bit RGB and stores it as a lossless PNG: **every distance is measured against that PNG**.

**Grouping (step 4, P1S2).** The sorted ids are shuffled with a seed derived from the master seed and assigned alternately to two groups of 1,000 (labelled "calibration" and "test" in the records, from an earlier version of the design). Splice donors and reference pairs are drawn within a group. The labels take no part in any result; they are kept so that a held-out validation could be added later without new data. The original is the unit of every bootstrap, because copies of one scene have correlated distances.

**Benign catalogue (24 cells)**

| Family | Change | Levels | Implementation |
| --- | --- | --- | --- |
| Compression | JPEG re-encode | quality 90, 70, 50 | Pillow, defaults except quality |
| Compression | WebP re-encode | quality 80, 50 | Pillow, defaults except quality |
| Scaling | Resize | ×0.5, ×0.75, ×1.5 | Pillow, bicubic |
| Photometric | Brightness | +15%, −15% | Pillow ImageEnhance |
| Photometric | Contrast | +15%, −15% | Pillow ImageEnhance |
| Photometric | Gamma | 0.8, 1.2 | Lookup table, out = 255·(in/255)^γ |
| Degradation | Gaussian noise | σ = 2, 5 grey levels | NumPy, seeded, per channel, rounded and clipped |
| Degradation | Gaussian blur | σ = 0.5, 1 px | OpenCV GaussianBlur, reflect-101 border |
| Degradation | Sharpening | 100% | Unsharp mask, radius 2, threshold 0 |
| Mild geometric | Rotation | 1°, 2°, 5° | Pillow, bicubic, canvas kept, uncovered corners black |
| Mild geometric | Border crop | 2%, 5% of the area | Centred, aspect kept, sides scaled by √(1 − share) |

**Content-altering catalogue (15 cells)**

| Edit | How | Target area (% of image) |
| --- | --- | --- |
| Splice (insertion) | An object from another original in the same group, cut along its COCO outline, scaled to the target area, pasted at a random position with a Gaussian-feathered edge | 1, 2, 5, 10, 20 |
| Removal | The real object whose dilated mask is closest to the target, within 0.6–1.6× the target, is erased and filled by OpenCV Telea inpainting | 1, 2, 5, 10, 20 |
| Copy-move | An object from the same image, scaled to the target area, pasted where it does not overlap its source | 1, 2, 5, 10, 20 |

When a cell cannot be made for an original (no object of the right size for removal, or no room after 30 placement attempts), it is recorded as **not applicable** with its reason, and no copy is made.

**Fixed generation parameters**

| Parameter | Value |
| --- | --- |
| Donor and copy-move objects | Cover 1–20% of their own image |
| Paste edge | Gaussian feather, σ = 0.8 px |
| Removal mask | Dilated twice with a 3×3 kernel; the 0.6–1.6× size window applies after dilation |
| Inpainting | OpenCV Telea, radius 3 px |
| Placement attempts | Up to 30, then the cell is not applicable |
| Sharpening | Unsharp mask, radius 2, 100%, threshold 0 |
| Rotation | Canvas kept, corners black |
| Seeds | Each copy: SHA-256 of (master seed, image id, cell) |
| Storage | Every copy stored as PNG (compression level 6) with its SHA-256 |

**Measured area.** For every content-altering copy the records hold the mask share (the object's outline after scaling, or the dilated removal mask) and the changed-pixel share (all pixels that differ, including the feathered edge). **The analysis uses the mask share**; the changed-pixel share is kept as a check.

## 6. Hashing and distances (steps 8–10, and 9b)

The hashing step hashes the stored files from P1S2; it does not regenerate copies. Before hashing a file it recomputes the file's SHA-256 and stops on any mismatch with the records.

| Hash | Call (ImageHash 4.3.2) | Internal steps |
| --- | --- | --- |
| aHash | `average_hash(img, hash_size=8)` | Grey, resize to 8×8, bit = pixel above the mean |
| dHash | `dhash(img, hash_size=8)` | Grey, resize to 9×8, bit = left pixel brighter than right |
| pHash | `phash(img, hash_size=8, highfreq_factor=4)` | Grey, resize to 32×32, 2-D DCT, top-left 8×8 including DC, bit = above the median |
| wHash | `whash(img, hash_size=8, image_scale=128, mode="haar", remove_max_haar_ll=True)` | Grey, resize to 128×128, Haar wavelet low band, bit = above the median |

wHash's `image_scale` is fixed at 128: the library default follows each image's own size, so an original and its resized copy would otherwise be hashed at different resolutions. `remove_max_haar_ll=True` is the library default for this call and is written out so the record shows it. All four hashes receive the same decoded 8-bit RGB image.

**Distances.** For each hash: d(O, copy) in bits for every copy that was made, and d(O, O′) for 2,000 reference pairs of two different originals, 1,000 within each group. Not-applicable cells produce no distance; they are counted, not imputed.

**Sanity checks (step 10).** The lossless reference, re-read and re-hashed, gives distance 0 for every original and hash; hashing twice gives identical hashes; the counts of originals per cell are tabulated.

**Pinned reference photograph (step 9b, P1S3b).** One real photograph, chosen by the experiment's seed and not by hand, gives one descriptive line on the distance axis (section 7). It is the image that the step-3 selection rules keep right after the 2,000th original, in the same seeded order.

- **How it is obtained.** It comes from a separate P1S1 run with one image more (`-n 2001`). The data set itself is not re-run, because adding a 2,001st original would change the step-4 grouping.
- **Checks.** The first 2,000 images of that run must be exactly the 2,000 originals, byte for byte; any difference stops the script.
- **How it is stored and hashed.** The photograph is stored and hashed exactly like an original.
- **What it is not.** It is not part of the data set: it has no copies and no cell, and it enters no error rate.

## 7. Analysis

Every analysis uses all 2,000 originals, and every bootstrap resamples whole originals (2,000 resamples). No held-out validation is used in this version. The 5% reference rates (α for false positives, β for false negatives) define two of the reference points. A study of how the results change with them is planned: its α part is step 17b (version 4.5), with α fixed in advance at 1, 2, 5, 10, 20, 30, 40 and 50%; its β part is not started. From version 4.8 every result at τ_high is reported in two co-primary regimes, side by side: rotations accepted (τ_high, false positive rate over the 24 benign cells) and rotations excluded (τ_high without rotations, over the 21 cells other than rotate 1°, 2° and 5°). The second was defined after the results of the full run had been read; it is descriptive on these 2,000 originals.

**Error measures** (per hash; positive = altered copy; rule: flag as altered if *d* > *t*; *t* = 0, 1, …, 64 bits)

| Measure | Definition |
| --- | --- |
| FPR(*t*), false positive rate | Share of benign copies with *d* > *t*. A cell's rate is taken over the originals with a usable copy in that cell; FPR(*t*) is the equal-weight average over the benign cells |
| FNR(*t*), false negative rate | Share of altered copies with *d* ≤ *t*, per cell; equal-weight average over the editing cells |
| BER(*t*), balanced error rate | (FPR(*t*) + FNR(*t*)) / 2: a neutral summary that weighs both errors equally, although a false negative is the costlier error. FPR and FNR are always reported next to it |

Each measure is reported for every *t*, pooled with equal weight and per cell, with 95% bootstrap intervals; counts and shares pooled over all copies are reported as well. Plain accuracy is not used, because it depends on the ratio of benign to altered copies, which is a design choice. Equal weight per cell keeps a common change from dominating and makes small 1–2% edits count as much as large ones.

**Reference points on the curves** (smallest *t* on ties)

| Point | Definition |
| --- | --- |
| τ_high | Smallest *t* with FPR(*t*) ≤ 5% |
| τ_low | Largest *t* with FNR(*t*) ≤ 5%; undefined when FNR(0) > 5%, reported as a finding with the editing cells responsible. The pilot found this for all four hashes |
| Equal-error point | *t* minimising \|FPR(*t*) − FNR(*t*)\| |
| Minimum-BER point | *t* minimising BER(*t*); the same point as Youden's maximum of 1 − FPR − FNR |

**Axis ceiling** (step 11a, the product of Analysis P1; descriptive only)

| Line | Value |
| --- | --- |
| Theoretical | 32 bits: the expected distance between any hash and a uniformly random 64-bit reference |
| Unrelated photographs | Distribution of the 2,000 reference pairs |
| Pinned photograph | Distribution of the distances from the pinned photograph to every original, with a table of one row per original: its four hashes, the photograph's four hashes and the four distances |
| Its spread | For each original taken in turn as the only reference, the mean distance to all the others: how much a single-photograph ceiling depends on the photograph chosen |

**Use of the ceiling.** The theoretical 32 bits and the measured ceiling are drawn as reference lines on the plots of copy distances in Analysis P2 (steps 11b and 13); they enter no error rate, threshold or statistical test.

**Minimum observations per cell.** A cell, or a subset of originals used for a paired comparison, needs at least **400 originals with a usable copy**; at the 5% reference rates that is at least 20 expected errors. Below that it is described only: no interval, no test, and no part in the averages. In the full run every cell meets this rule (the smallest, removal at 20%, has 864 originals).

**Analysis P1: axis ceiling (all originals)**

| Step | Method |
| --- | --- |
| 11a. Axis ceiling | Per hash: the 2,000 unrelated-pair distances (mean, median, IQR, 5th and 95th percentiles, minimum, maximum); the spread of the single-reference means; the distances to the pinned photograph, with the table per original; the theoretical 32 bits. Reported as the axis-ceiling table above |

**Analysis P2: error curves and hash comparison (all originals)**

| Step | Method |
| --- | --- |
| 11b. Typical distances | Median, IQR, 5th and 95th percentiles of benign and altering distances, pooled and per cell; histograms and cumulative curves, with the axis ceiling of Analysis P1 drawn as reference lines |
| 11c. Benign transformations | One table per hash, one row per original: the original's hash and its distance to the pinned photograph; then, for each of the 24 benign cells, the copy's hash, its distance to the original (recomputed from the hashes and required to equal step 3's record) and its distance to the pinned photograph. It shows whether a benign copy stays as far from an unrelated photograph as its original does. Descriptive: it enters no error rate, threshold or test |
| 11d. Content-altering transformations | The same table as 11c for each of the 15 editing cells (splice, removal, copy-move at 1, 2, 5, 10, 20%), with the copy's measured mask share (from step 3's `distances.csv`, the area the analysis uses) after its hash; n/a in the four columns of a copy the protocol could not make. It shows whether an edited copy moves toward or away from an unrelated photograph; the change is bounded by the copy's distance to its original (triangle inequality). Descriptive: it enters no error rate, threshold or test |
| 12a. Do edits move the hash more? (P0) | Per original, mean altering distance minus mean benign distance; one-sided Wilcoxon signed-rank test; Bonferroni level 0.05/4 |
| 12b. How well do they separate? (P0) | AUC, pooled and per editing cell against all benign copies, with bootstrap intervals |
| 13. Error curves | FPR, FNR and BER for *t* = 0–64, pooled and per cell, with bootstrap intervals; the four reference points |
| 14. Uncertainty | Reference points recomputed on each bootstrap resample (mode and 95% range); exact Clopper–Pearson interval per cell; beta-binomial fit (n = 64) as a smoothness check, both reported if they differ by more than one bit |
| 15. Cell check | Per benign cell, the share above τ_high; per editing cell, the share at or below τ_low (or at distance 0 when τ_low is undefined); the worst cell is always reported |

| 16. Validate | Not used in this version |
| 17. Error rates against *t*, four hashes | FPR and FNR for *t* = 0–64, with the definitions and bootstrap intervals of step 13, for the four hashes side by side: one table (one row per *t*), one figure of the curves (with each hash's τ_high, the 5% line and the axis ceiling), and one figure of FNR against FPR (one curve per hash), which compares the hashes at equal false-alarm levels. From version 4.3 the figures also mark τ_high without rotations, and a figure per hash draws FPR with and without the rotation cells, FNR and both thresholds as reference lines |
| 17b. FNR against the false-alarm budget α (version 4.5) | α in the grid 1, 2, 5, 10, 20, 30, 40 and 50%, fixed before the step was run. For each α, τ(α) = the smallest *t* with FPR(*t*) ≤ α, the FPR taken over all 24 benign cells and over the 21 cells without rotations. At each τ(α): FNR and detection (1 − FNR) of all edits and of each edit type (splice, removal, copy-move: equal-weight mean of its 5 cells), with 95% bootstrap intervals (τ(α) held fixed); the share flagged per cell with exact intervals; the paired differences between the hashes (Holm over the 6 pairs); the floor FNR(0) and FPR(0). Curves for α = 0–95% in steps of 0.1% are drawn from the same definitions, one figure per scope. At α = 5% every result must equal step 20's. Detection and FNR are the headline; FPR is reported with them as their cost. From version 4.9 the comparison of the hashes rests on these curves and their paired differences over the whole grid, in both views; α = 5% (step 20) is one reading of them and stays the reference |
| 18. Map | Dropped in version 4.2, with the two-threshold sweep of the 2,145 (lower, upper) pairs; the FNR-against-FPR figure of step 17 shows the trade-off between the two errors |
| 19. Break down | Detection by edit type and **mask area**, read from the flag rate of each editing cell at its five target areas (a logistic fit of detection on the mask share, and the area detected 90% of the time, were dropped in version 4.4); false positives by benign cell. A copy counts as detected when its distance exceeds its hash's own τ_high, so the hashes are compared at the same false-alarm budget; the flag rates per cell are also given at τ_high without rotations (version 4.3); the three edit types are also compared on the originals that have all three copies. Q4: logistic regression of each outcome on image characteristics (object count, largest-object share, Canny edge density, grey-level entropy, mean luminance, RMS contrast), standard errors clustered by original, Holm correction; exploratory; the image characteristics are computed by a separate step |
| 20. Compare hashes | Paired, since the same originals go through every hash: paired bootstrap of differences in detection at each hash's τ_high and in AUC (Holm over 6 pairs); per cell, McNemar per pair (Holm); Cochran's Q across hashes was dropped in version 4.4. From version 4.3 the detection and its paired differences are also given at τ_high without rotations. From version 4.9 a ranking of the hashes is stated only where it holds across the α grid of step 17b; a ranking found at α = 5% alone is reported as such |

**Definitions pinned for the hash comparison, steps 17–20** (version 4.3, with step 17b added in version 4.5; written when the P1S5 script was built, after the error curves of the full run had been read)

| Point | Definition |
| --- | --- |
| Detection | A copy is flagged if its distance exceeds its hash's own τ_high (*d* > τ_high), so every hash works at the same false-alarm budget; τ_high is held fixed in the bootstrap. Detection rate = 1 − FNR(τ_high) |
| Flag rate per cell | Share of a cell's usable copies flagged at τ_high: false positives in a benign cell, detection in an editing cell; exact Clopper–Pearson 95% interval |
| Edit types compared (step 19) | For each target area, the originals with a usable copy of all three edit types; descriptive only below 400 originals |
| Paired differences (step 20) | Hash A minus hash B on the same bootstrap resamples; p = min(1, 2 (min(#{Δ ≤ 0}, #{Δ ≥ 0}) + 1) / (B + 1)), so the smallest possible p with 2,000 resamples is 2/2001; Holm over the 6 pairs, separately for detection and for AUC |
| McNemar (step 20) | Per cell and pair of hashes, exact two-sided binomial test on the discordant copies; Holm over the 6 pairs within the cell |
| τ(α), step 17b (version 4.5) | For each α of the grid 1, 2, 5, 10, 20, 30, 40 and 50%: the smallest *t* with FPR(*t*) ≤ α (ties to the smallest *t*, tolerance 10⁻¹²), the rule of τ_high at another α. Two views of the FPR: the equal-weight mean over the 24 benign cells, and over the 21 other than rotate 1°, 2° and 5°; FNR(*t*) is the same in both. τ(α) is held fixed in the bootstrap, as τ_high is in step 20. At α = 5% the two views give τ_high and τ_high without rotations, and the run stops if any number there differs from step 20's |
| Scopes of step 17b (version 4.5) | All edits (the equal-weight mean over the 15 editing cells) and, per edit type, splice, removal and copy-move (the equal-weight mean over its 5 cells). The per-type scopes are unpaired and descriptive: removal and copy-move exist for a non-random part of the originals, so no statement that one edit type is easier than another rests on them |
| Floor, step 17b (version 4.5) | FNR(0): the share of edits whose hash does not change at all, which no threshold can catch. FPR(0): the false-alarm rate at *t* = 0; for every α ≥ FPR(0), τ(α) = 0 and the FNR stops falling |
| Paired differences at α, step 17b (version 4.5) | Hash A minus hash B in detection at the same α, view and scope, on step 4's resamples; p-value and Holm as in step 20 (Holm over the 6 pairs, within each view, α and scope). The 8 values of α and the 4 scopes are read side by side and are not one family of tests; α = 5% is the reference |
| τ_high without rotations | The smallest *t* with FPR(*t*) ≤ 5%, the FPR taken over the 21 benign cells other than rotate 1°, 2° and 5°; FNR unchanged. At it: the FPR over all 24 benign cells and over the 21, detection, the flag rate per cell (rotation cells included) and the paired detection differences. From version 4.8 co-primary with τ_high (rotations excluded next to rotations accepted): every summary reports both side by side. The benign catalogue and τ_high are unchanged, and McNemar stays at τ_high |

**Comparisons between edit types are paired:** they use only originals that have both copies being compared, because removal (and copy-move at 20%) exists only for a non-random subset of originals.

## 8. Software, records and reproducibility

| Script | Repository | Version | Commit used for the full run | Steps | Tests |
| --- | --- | --- | --- | --- | --- |
| P1S1 | [P1S1_COCO_Dataset_Retriever](https://github.com/jdelvalle10/P1S1_COCO_Dataset_Retriever) | 1.1.0 | `96e21ba` | 3 | 49, offline |
| P1S2 | [P1S2_Copy_Generator](https://github.com/jdelvalle10/P1S2_Copy_Generator) | 2.1.0 | `13a690b` | 4–7 | 8, offline |
| P1S3 | [P1S3_Hash_Distances](https://github.com/jdelvalle10/P1S3_Hash_Distances) | 1.0.0 | `b73476d` | 8–10 | 23, offline |
| P1S3b | [P1S3b_Pinned_Reference](https://github.com/jdelvalle10/P1S3b_Pinned_Reference) | 1.0.0 | `cd5ee44` | 9b | 17, offline |
| P1S4 | [P1S4_Analysis_P1_Error_curves](https://github.com/jdelvalle10/P1S4_Analysis_P1_Error_curves) | 2.0.1; 2.1.0 adds the step-11a table per original | `08eb669` (2.0.1, run 1 December 2026); 2.1.0 merged as `c986977`, run 2 December 2026 from `ae8a191` | 11a, 11b, 12–15 | 40 (2.0.1), 44 (2.1.0), offline |
| P1S4b | [P1S4b_Benign_Transformation_Analysis](https://github.com/jdelvalle10/P1S4b_Benign_Transformation_Analysis) | 1.1.0 (Python standard library only; 1.0.0 wrote step 11c only) | `13ee332` (1.0.0); 1.1.0 merged as `c3cbefc`, run 2 December 2026 from `ade3b84` | 11c, 11d | 22, offline |
| P1S5 | [P1S5_Analysis_P2_Hash_Comparison](https://github.com/jdelvalle10/P1S5_Analysis_P2_Hash_Comparison) | 1.0.0; 1.1.0 adds τ_high without rotations; 1.2.0 adds step 17b and stops writing Cochran's Q and the logistic fit; 1.3.0 draws β as a reference in the FNR figures | `8f624bc` (1.2.0); `fa307cb` (1.3.0, pull request #4, not yet merged) | 17, 17b, 19 (without Q4), 20 | 28 (1.0.0), 34 (1.1.0), 39 (1.2.0), offline |

All are open source under the MIT License. Version tags for the commits used in the full run are to be created.

**P1S4 and the two analysis parts.** P1S4 keeps the names it had before version 4.1 (repository P1S4_Analysis_P1_Error_curves, script `analysis_p1_error_curves.py`, outputs `step11_*` to `step15_*`). It carries out step 11a (Analysis P1, axis ceiling) and steps 11b and 12–15 (the error curves of Analysis P2). Steps 11c and 11d are carried out by P1S4b, which reads the same two inputs (P1S3 and P1S3b). Steps 17, 19 and 20 are carried out by P1S5, which reads three (P1S3, P1S3b and P1S4). Analysis P1's outputs are `step11_ceiling.csv`, `step11a_ceiling_by_original.csv` and `.xlsx`, and the unrelated-pair and pinned-photograph rows of `step11_summary.csv` and `step11_distance_counts.csv`; every other output belongs to Analysis P2.

**To reproduce the experiment** (Python 3.12, about 40 GB of free disk for 2,000 originals):

```
python3 -m venv .venv && source .venv/bin/activate
pip install -r P1S1_COCO_Dataset_Retriever/requirements.txt -r P1S2_Copy_Generator/requirements.txt \
            -r P1S3_Hash_Distances/requirements.txt -r P1S4_Analysis_P1_Error_curves/requirements.txt \
            -r P1S5_Analysis_P2_Hash_Comparison/requirements.txt
python3 P1S1_COCO_Dataset_Retriever/generate_dataset.py -n 2000 --split trainval -o ./originals -y
python3 P1S2_Copy_Generator/generate_copies.py --in ./originals --out ./copies
python3 P1S3_Hash_Distances/hash_distances.py --in ./copies --out ./hashes --expect-scipy 1.18.1
python3 P1S1_COCO_Dataset_Retriever/generate_dataset.py -n 2001 --split trainval -o ./pinned_selection -y
python3 P1S3b_Pinned_Reference/pinned_reference.py --selection ./pinned_selection --step2 ./copies --step3 ./hashes --out ./pinned
python3 P1S4_Analysis_P1_Error_curves/analysis_p1_error_curves.py --in ./hashes --pinned ./pinned --out ./analysis_p1
python3 P1S4b_Benign_Transformation_Analysis/benign_transformation_analysis.py --in ./hashes --pinned ./pinned --out ./transformations
python3 P1S5_Analysis_P2_Hash_Comparison/analysis_p2_hash_comparison.py --in ./hashes --pinned ./pinned --analysis ./analysis_p1 --out ./analysis_p2
```

**Records each step writes**

| File | Step | Contents |
| --- | --- | --- |
| `run_metadata.json` | every step | All settings, counts, Python and package versions, SHA-256 of the inputs and of the scripts themselves |
| `selection_log.csv` | 3 | Every image examined, its split, kept or rejected, and why |
| `images_manifest.csv` | 3 | Every saved image: split, licence id, URL, SHA-256 of the bytes, SHA-1 of the pixels |
| `manifest_originals.csv` | 4–7 | Every original: group, size, licence id, SHA-256 of the JPEG and of the PNG reference |
| `manifest_copies.csv` | 4–7 | Every (original, cell): status, parameters, target and mask share, changed-pixel share, donor or source object, attempts, seed, SHA-256 |
| `qa/contact_<id>.png` | 7 | Original and all its copies, for the visual QA |
| `hashes.csv`, `distances.csv`, `reference_pairs.csv`, `cell_counts.csv` | 8–10 | The four hashes of every stored image; every copy's distance to its original; the reference pairs; counts per cell |
| `reference.png`, `pinned_reference.csv`, `pinned_distances.csv` | 9b | The pinned photograph, its record and hashes, and its distance to every original |
| `step11a_ceiling_by_original.csv`, `.xlsx` | 11a | One row per original: its four hashes, the pinned photograph's four hashes and the four distances |
| `benign_transformation_analysis_<hash>.csv`, `benign_transformation_analysis.xlsx` | 11c | One table per hash (one sheet each), one row per original: its hash and distance to the pinned photograph; per benign cell, the copy's hash, its distance to the original and to the pinned photograph |
| `altering_transformation_analysis_<hash>.csv`, `altering_transformation_analysis.xlsx` | 11d | Step 11c's layout for the 15 editing cells, with each copy's measured mask share after its hash; n/a where the copy was not made |
| `reference_points.json`, `step11_*` … `step15_*`, `figures/` | 11a, 11b, 12–15 | Summaries, axis ceiling, separation tests, error curves with intervals, reference points, bootstrap, beta-binomial fit, cell check, figures |
| `step17_error_rates_by_hash.csv`, `figures/step17_*.png` | 17 | FPR and FNR of the four hashes side by side for every *t*, with intervals; the curves; FNR against FPR |
| `*_without_rotations.csv`, `figures/step17_tau_high_with_without_rotations.png` | 17, 19, 20 | FPR without the rotation cells for every *t*; τ_high without rotations, and at it the FPR, detection, flag rate per cell and paired detection differences; both thresholds per hash as reference lines (P1S5 1.1.0) |
| `step17b_*.csv`, `figures/step17b_*.png` | 17b | Per hash, view, α of the grid and scope: τ(α), FNR and detection with 95% intervals; the share flagged per editing cell; paired differences between hashes (Holm); the curves for α = 0–95%; the floor FNR(0) and FPR(0) (P1S5 1.2.0) |
| `step19_*.csv`, `figures/step19_*.png` | 19 | Share flagged at τ_high per cell; the edit types compared on the same originals (the logistic fit written by 1.0.0 and 1.1.0 is not reported, version 4.4) |
| `step20_*.csv` | 20 | Detection and AUC per hash; paired differences between hashes (Holm); McNemar per cell (Cochran's Q, written by 1.0.0 and 1.1.0, is not reported, version 4.4) |

**Reproducibility rules**

- Pinned versions: numpy 2.5.3, Pillow 12.3.0, pycocotools 2.0.11, opencv-python-headless 5.0.0.93; ImageHash 4.3.2, PyWavelets 1.8.0 and SciPy 1.18.1 for hashing; matplotlib 3.11.2 for the analysis figures.
- All steps run in one environment, whose exact package list is published with the results.
- Each script checks the checksums written by the scripts before it and stops on any mismatch.
- P1S2's output does not depend on the number of worker processes, and an interrupted run resumes to identical output.
- On another machine or library version, JPEG/WebP codecs and OpenCV may produce slightly different pixels; this has not been measured. The recorded checksums and versions make any difference detectable and traceable, and the analysis always uses the stored files.

**Reference environment.** Every step of the experiment, from the full run onwards, runs in a single environment:

| Item | Value |
| --- | --- |
| Hardware | Mac Pro, Intel Xeon W-3245 (3.2 GHz, 32 logical cores), 32 GB RAM |
| Operating system | macOS 26.7.1, x86_64 |
| Python | CPython 3.12.0 |
| Packages | numpy 2.5.3, Pillow 12.3.0 (libjpeg-turbo, libwebp 1.6.0), opencv-python-headless 5.0.0.93, pycocotools 2.0.11, ImageHash 4.3.2, PyWavelets 1.8.0, SciPy 1.18.1; matplotlib 3.11.2 for the analysis |

The pilot (section 9) ran on a different machine (Apple silicon, Python 3.12.16); its files are not part of the experiment's data.

**Full run of steps 3–10** (13 November 2026, reference environment, scripts at the commits above, one launch, no failures)

- **Selection (step 3):** 2,866 images examined to keep 2,000 (69.8%): 539 rejected for a short side under 400 px, 327 for no object covering 1–20%. Of the 2,000 originals, 1,932 come from train2017 and 68 from val2017.
- **Grouping (step 4):** 1,000 and 1,000 originals.
- **Copies (steps 5–6):** 72,933 of 78,000 cells written. All 48,000 benign copies and all 10,000 splices were made. 5,067 cells (6.5%) are not applicable: 4,427 removal cells (no object of a suitable size) and 640 copy-move cells (no non-overlapping placement in 30 attempts), 543 of them at 20%.
- **Hashing and distances (steps 8–9):** 74,933 images hashed, each file's SHA-256 re-checked first; 291,732 copy distances and 8,000 reference-pair distances.
- **Sanity checks (step 10):** both passed. Smallest cell: removal at 20%, 864 originals.
- **Repeatability:** an earlier run of steps 3–7 (5 November 2026) produced the same 2,000 originals and the same 78,000 cells, checksum for checksum.
- **Visual QA (step 7):** the researcher inspected the 50 contact sheets; no copy was rejected.
- **Processing time:** 481 s for step 3, 362 s for steps 4–7 and 164 s for steps 8–10, with 32 worker processes.
- **Disk:** 0.8 GB for step 3, 36 GB for steps 4–7, 36 MB for steps 8–10.

## 9. Pilot results

Two pilots have been run.

**Pilot of P1S1 + P1S2** (50 originals from val2017, both scripts as published, no failures)

- **Selection:** 73 images examined to keep 50 (68%): 16 rejected for a short side under 400 px, 7 for no object covering 1–20%. About 2,900 images will be examined to keep 2,000.
- **Copies:** 1,799 written in 7.9 s; 151 of 1,950 cells not applicable (127 removal, 24 copy-move, 17 of them at 20%). All 1,200 benign copies and all 250 splices were made.
- **Integrity:** SHA-256 recomputed for all 1,799 copies: no mismatch, none missing.
- **Disk:** 28 MB for step 3 and 883 MB for steps 4–7, which extrapolates linearly to about 35 GB for 2,000 originals.

| Edit | Copies | Mask share ÷ target, min | Median | Max |
| --- | --- | --- | --- | --- |
| Splice | 250 | 0.986 | 1.000 | 1.022 |
| Copy-move | 226 | 0.979 | 1.000 | 1.017 |
| Removal | 123 | 0.610 | 0.957 | 1.574 |

**End-to-end analysis pilot** (88 originals, prototype code, before the generation parameters were fixed, with the version-3 design: thresholds from one half, graded on the other):

| Hash | τ_high (bits) | Altered copies at distance 0 | τ_low | Test false alarms | Test detection | Escalated overall |
| --- | --- | --- | --- | --- | --- | --- |
| aHash | 3 | 22.5% | undefined | 7.3% | 39.8% | 76.5% |
| dHash | 6 | 12.5% | undefined | 5.3% | 25.8% | 84.5% |
| pHash | 6 | 10.0% | undefined | 5.4% | 48.5% | 73.1% |
| wHash | 4 | 31.8% | undefined | 4.6% | 34.2% | 80.6% |

The lower threshold was undefined for all four hashes, mostly because of 1–2% edits that leave the hash unchanged. The 5° rotation accounted for most false alarms. These pilot rates are too imprecise to rank the hashes.

## 10. Version history

| Version | Date | Changes |
| --- | --- | --- |
| 4.9 | 11 Dec 2026 | The comparison of the hashes rests on the FNR against the false-alarm budget α (step 17b), over the whole grid of 1, 2, 5, 10, 20, 30, 40 and 50% and in both regimes (24 benign cells; 21 without rotations), with the paired differences between the hashes (Holm over the 6 pairs). α = 5% (τ_high, step 20) stays the reference and is one reading of these curves. A ranking is stated only where it holds across the grid. Reason: distances are whole bits, so τ_high does not spend the same budget for every hash (without rotations pHash uses 4.52% and wHash 1.65%). On the 1 December data pHash detects significantly more edits than each other hash at every α without rotations (24 of 24 comparisons) and in 22 of 24 with rotations (no difference from aHash at 2%; aHash ahead by 1.4 points at 30%). Text only: step 17b already computes everything (P1S5 1.3.0); no parameter, data, code or earlier result changes |
| 4.8 | 11 Dec 2026 | Two regimes are reported as co-primary results for every hash: rotations accepted, with τ_high over the 24 benign cells, and rotations excluded, with τ_high over the 21 cells other than rotate 1°, 2° and 5°. The second, introduced in version 4.3 as a second reference, becomes co-primary: every summary, table and conclusion gives both side by side. At τ_high the three rotation cells use 92–99.5% of the false-alarm budget; without rotations pHash leaves 24.8% of edits undetected against 50.0–54.7% for the other three (61.7% against 68.5–71.0% with rotations). A system that normalises orientation, or does not accept rotated inputs, operates in the second regime. Decided after the results had been read, on the same 2,000 originals: descriptive, not validated. Definitions, the benign catalogue, τ_high and every earlier result are unchanged; P1S5 1.3.0 already computes both regimes, so no code changes |
| 4.7 | 11 Dec 2026 | P0 is reworded so that the question names the content-altering edits first: "Can the normalized Hamming distance between perceptual hashes distinguish edits that change the content from benign transformations?" For the same reason Q1 and Q2 exchange places: Q1 is now "Which hash detects content-altering edits best?" and Q2 "Which hash tolerates benign transformations best?"; no question is added, dropped or reworded. The claim of the work is the detection of edits, not the reduction of false alarms, and a false negative costs more than a false positive. Editorial change: P0 was approved on 29 Oct 2026 and is reworded after the 1 Dec data were read, so it is logged; no parameter, data, analysis or result changes, and the tests of step 12 (Wilcoxon, AUC) are symmetric in the two classes |
| 4.6 | 10 Dec 2026 | The figures of the FNR draw β = 5% (the target of τ_low) as a horizontal reference line, mark FNR(0), the lowest FNR any threshold gives, and state τ_low, or that it is undefined. On the 1 December data τ_low is undefined for all four hashes (FNR(0) = 8.3, 23.4, 31.1 and 13.6% for pHash, aHash, wHash and dHash), so no vertical τ_low line exists. Carried out by P1S5 1.3.0, figures only: every table is identical to 1.2.0. β stays 5%; no parameter, data or earlier result changes. The step diagram (here and in each repository's README) is redrawn with every step named by what it does instead of by script code, and without the steps not used (16) or dropped (18); documentation only |
| 4.5 | 10 Dec 2026 | New step 17b in Analysis P2: the FNR and detection of each hash against the false-alarm budget α, with α fixed in advance at 1, 2, 5, 10, 20, 30, 40 and 50%, in two views of the FPR (24 benign cells; 21 without rotations), for all edits and for splice, removal and copy-move; curves for α = 0–95% are descriptive and tables and tests use the grid only. α = 5% stays the reference, and step 17b at α = 5% must equal step 20. Carried out by P1S5 1.2.0, which also stops computing Cochran's Q and the logistic fit. The α part of the planned parametric study is thereby defined; the β part is not. No parameter, data or earlier result changes |
| 4.4 | 8 Dec 2026 | Cochran's Q (step 20) and the logistic fit of detection on mask share with its area detected 90% of the time (step 19) are dropped: neither supports a claim of the study. The size of edit detected is read from the flag rate of each editing cell at its five target areas. No parameter, data or earlier result changes |
| 4.3 | 4 Dec 2026 | Every result at τ_high is also reported at a second reference threshold, τ_high without rotations (the FPR taken over the 21 benign cells other than rotate 1°, 2° and 5°), and both thresholds are drawn as reference lines; at τ_high the three rotation cells had used most of the false-alarm budget. The statistical definitions of steps 19 and 20 are written into the protocol. An area detected 90% of the time that lies outside the observed mask shares is reported as not reached within the tested range. No parameter, data or earlier result changes |
| 4.2 | 3 Dec 2026 | Step 17 becomes the comparison of the four hashes' error rates against the decision distance: false positive and false negative rates side by side, the curves with the axis ceiling, and false negatives against false positives. The two-threshold sweep of the 2,145 (lower, upper) pairs and its map (step 18) are dropped. Steps 17, 19 and 20 are carried out by a new script, P1S5, which reads P1S3, P1S3b and P1S4. In steps 19 and 20 a copy counts as detected when it is flagged at its hash's own τ_high. Q4's image characteristics come from a separate step. No parameter, data or earlier result changes |
| 4.1 | 2 Dec 2026 | Analysis P1 is the axis ceiling (step 11a): the measured distance between unrelated photographs per hash, reported with the theoretical 32 bits and drawn as reference lines on the plots of copy distances; it does not answer P0 or Q1–Q4. The error curves (steps 11b–15) move to Analysis P2, now "error curves and hash comparison"; step numbers kept, step 11 split into 11a and 11b. New table per original (P1S4 2.1.0). New step 11c in Analysis P2: benign transformation analysis (script P1S4b), with each benign copy's distance to the pinned photograph as a new descriptive measurement. New step 11d: the same table for the 15 editing cells, with each copy's measured mask share; copies not made show n/a (P1S4b 1.1.0). No parameter, data or result changes |
| 4 | 1 Dec 2026 | The two parts of the analysis are named "Analysis P1: error curves" and "Analysis P2: hash comparison"; all 2,000 originals in every analysis, no calibration/test split and no held-out validation for now; main result: false positive, false negative and balanced error rates against the decision distance, single threshold first; τ_high, τ_low, equal-error and minimum-BER points read from the curves; axis ceiling from 32 bits, unrelated pairs and one pinned photograph chosen by seed (new step 9b); at least 400 usable originals per cell; criteria table done; visual QA done; full run of steps 3–10 |
| 3 | 3 Nov 2026 | Generation parameters fixed after the pilot, including the inpainting radius and the removal size window applied after dilation; mask area defined as the edited area; comparisons between edit types paired; copy-move at 20% reported as a limitation; copies stored on disk and hashed after checksum verification; one script per step group with auditable records |
| 2 | 29 Oct 2026 | Research questions P0 and Q1–Q4; every original receives every catalogue cell; 2,000 originals from COCO train + val; no compound transformations; partition per original; α = β = 5% |
| 1 | Oct 2026 | One benign and one content-altering copy per original, 1,000 originals |

## 11. Open items

- [x] Criteria table from the literature (step 1).
- [x] Minimum number of observations for a cell to be analysed rather than only described (400 usable originals).
- [x] Visual inspection of 50 contact sheets (step 7).
- [x] Full run of steps 3–10 on 2,000 originals (section 8).
- [x] Pinned reference photograph (step 9b), Analysis P1, axis ceiling (step 11a), and the error curves of Analysis P2 (steps 11b–15), and the benign and content-altering transformation analyses (steps 11c and 11d): written, tested and run on 2,000 originals (1 and 2 December 2026).
- [x] Analysis P2, hash comparison: script P1S5 (steps 17, 17b, 19 and 20; 1.2.0 adds step 17b) written, tested and run on 2,000 originals. Q4's image characteristics: a separate step, to be written.
- [ ] The β part of the study varying the reference rates (the α part is step 17b).
