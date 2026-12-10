# Decisions

The rules this project runs by. The code enforces them. New decisions are added as numbered sections at the end, written before the run they govern.

**Contents**

- [Sections 1 to 18: the teacher's rules](#sections-1-to-18-the-teachers-rules)
- [19. A fresh start: SkinNet distilled from DermFM (7 Dec 2026)](#19-a-fresh-start-skinnet-distilled-from-dermfm-7-dec-2026)
- [20. Results: distilling helps; `skinnet` kept (9 Dec 2026)](#20-results-distilling-helps-skinnet-kept-9-dec-2026)
- [21. Idea A: the patient teacher (9 Dec 2026)](#21-idea-a-the-patient-teacher-9-dec-2026)
- [22. Idea A's result: kept as checkpoint 1 (10 Dec 2026)](#22-idea-as-result-kept-as-checkpoint-1-10-dec-2026)

## Sections 1 to 18: the teacher's rules

SkinNet learns from DermFM, on DermFM's data and splits. The rules for those are DermFM's (skittlegit/DermFM, `DECISIONS.md`, sections 1 to 18; the repository was named PanDerm until 7 Dec 2026) and apply here unchanged. Code comments that cite sections 1 to 18 point there. Where those sections name the base model or the reference (`panderm`, now `dermfm`), here it is `skinnet`.

The ones that matter most here:
- **The task (1):** does this skin photo show a cancer? Two classes, `cancer` and `not_cancer`.
- **The splits (2, 10, 12):** every dataset trained on is split 60 / 20 / 20, by patient where known. Training: 16,325 photos (Fitzpatrick17k and PAD-UFES-20, MIDAS, DDI, MILK10k, DDI-2, Derm1M's mycosis fungoides).
- **No leakage (3):** no photo, lesion or patient in more than one part.
- **Test sets (7):** each is scored once per model, and every look is recorded in the ledger, `runs/final_ledger.csv`. The test-set ledgers of the old SkinNet series are in the backup (section 19).
- **Judging (8):** step 1 on the validation sets, step 2 on the test sets once, with paired 95% intervals. The step 1 rule here is `unseen`: `midas_val` and combined `ddi_val` decide (section 11 of DermFM's).
- **The threshold (15):** the largest P(cancer) at which the sensitivities on `midas_val`, `ddi_val` and `milk10k_val`, each counted equally, average 90%.

## 19. A fresh start: SkinNet distilled from DermFM (7 Dec 2026)

**Asked for by the user (7 Dec):**
- "well do a proper distill into skinnet to get a great model which is small";
- "the new skinnet which is getting distilled should be the baseline and fresh and it should have fresh naming scheme and everything because it is technically from scratch anyway";
- the names: `skinnet`, with the numbers restarted; the model trained without the teacher kept as a control;
- this repository, not DermFM's, as its home; the old series kept in backups and in git.

Written before training. The plan was first written in DermFM's repository (its section 19, commit de9f83e) and moved here the same day, before any model trained with the teacher.

**The old SkinNet series** (12 to 26 Nov 2026: `skinnet` and checkpoints `skinnet-c1` to `skinnet-c5`, trained on labels alone on its own splits):
- git tag `old-skinnet-final` (commit 200141d) holds the repository exactly as it was;
- its record is copied to [docs/old-skinnet/](docs/old-skinnet/) (`DECISIONS.md`, sections 1 to 39, and its docs);
- its weights, runs, results, data tables and a bundle of the full git history are in `backups/skinnet-before-distillation-2026-12-07/` beside the repositories (with a README).
- It is not scored here: its training photos include some of DermFM's test photos.

**What the repository now holds:** DermFM's code at 7 Dec 2026 (data pipeline, training, evaluation, the idea queue), DermFM's data tables and splits, and SkinNet's network (`models/skinnet.py`, from the old series). The images, cache and extra tables are shared with DermFM's repository.

**Names:**
- `skinnet`: the base model, distilled from DermFM. Later ideas are `skinnet-idea-<letter>`, checkpoints `skinnet-c<n>`.
- `skinnet-noteacher`: the control. The same, trained on the labels alone. It shows what distilling gained and never becomes a checkpoint.

**The goal.** A model about 100 times smaller than DermFM (2.8 million parameters against 304 million) that keeps as much of DermFM's score on the unseen hospitals as it can.

**Why DermFM's splits.** The teacher must never have trained on a photo the student is tested on. DermFM trained on its 60 / 20 / 20 splits, which are now this repository's; the old SkinNet splits differed, so a student there would have been tested on photos DermFM learned.

**The network:** SkinNet, width 32, blocks [2, 2, 2, 2], 2.8 million parameters, from random weights: nothing in it is pretrained. **Training** (the old series' checkpoint 5 recipe):

| Setting | Value |
| --- | --- |
| Epochs | 60, warm-up 3, no early stopping; the best epoch on `val` + `milk10k_val` kept |
| Optimiser | AdamW, learning rate 1e-3, weight decay 0.05, batch 32, cosine schedule |
| Flat minima | SAM, rho 0.05; running average of the weights, decay 0.9995 (validated and kept) |
| Sampling | cancer and not cancer drawn equally inside each dataset (`source_class`), as DermFM |
| Augmentation | DermFM's, the same as the old SkinNet's (crop 224, flips, rotation, brightness and contrast, blur, cut-outs; no colour shifts), ImageNet's mean and std |
| Prediction | four flips averaged; the threshold by DermFM's section 15 rule on SkinNet's own validation predictions |

**The teacher** (Beyer et al., "Knowledge distillation: A good teacher is patient and consistent", CVPR 2022):
- **Who:** the final DermFM (its section 17), its three seeds' probabilities averaged, frozen, in half precision, read from `../DermFM/checkpoints/dermfm/`. No flips: the student's view is already augmented.
- **Consistent:** the teacher scores the very crop the student trains on that step (the student's normalisation undone and DermFM-Zero's applied), not a fixed clean copy of the photo.
- **Cost, measured on this laptop (7 Dec):** the three seeds score 59 photos a second together and use 2.1 GB of the GPU's 8, about 4.6 minutes per epoch.

**The loss of `skinnet`:** 0.5 × cross-entropy with the labels (label smoothing 0.1) + 0.5 × KL divergence from the teacher's probabilities to the student's, temperature 1.
- **Why not the teacher alone,** as Beyer et al. do: DermFM trained on these same photos, so on them it is surer than on new photos, and the labels guard against its mistakes.
- **Why 0.5:** set here once, not tuned; another weight would be a new idea.

**How the two are compared.** `skinnet` is the base model by the user's decision; the comparison measures what distilling gained and does not decide it.
- Validation: three seeds each, compared on `midas_val` and combined `ddi_val` with paired intervals (the `unseen` rule's table), and on `val` and `milk10k_val`.
- Tests: both scored once on every test set (the ledger records each look) and compared.
- Also reported: the gap to DermFM on each set, the missed-cancer rates at the threshold, and size and speed (parameters, megabytes, milliseconds per photo on the laptop's CPU and GPU).

**Order and time** (a status after every seed):
1. `skinnet-noteacher`, three seeds: about 50 minutes each. Its seed 0 had run 6 epochs in DermFM's repository under the name `skinnet-labels`; it resumes from its saved state.
2. `skinnet` seed 0: about 5.5 hours. If it is below all three `skinnet-noteacher` seeds on both `midas_val` and `ddi_val`, the user is asked before seeds 1 and 2 run.
3. `skinnet` seeds 1 and 2 (about 11 hours), then both models scored on the test sets.

**For later, each planned here first if the first result is good:** a longer schedule (Beyer et al. find distillation keeps improving for hundreds of epochs); mixup with the teacher scoring the mixed image; Derm1M's unlabelled photos labelled by the teacher alone, leaving out every photo in a Derm1M validation or test part.

## 20. Results: distilling helps; `skinnet` kept (9 Dec 2026)

Both models trained as section 19 planned (7 to 9 Dec; the user paused `skinnet` seed 0 after epoch 9 on 8 Dec and it resumed from its saved state). `skinnet` seed 0 was not below all three controls on both `midas_val` and `ddi_val`, so seeds 1 and 2 ran; the user said "go" before they started.

**Validation, each seed's best epoch:**

| | `skinnet` (distilled) | `skinnet-noteacher` (control) |
| --- | --- | --- |
| `val` + `milk10k_val` (selection) | 0.866 / 0.856 / 0.863 | 0.847 / 0.846 / 0.843 |
| `midas_val` | 0.737 / 0.752 / 0.731 | 0.739 / 0.727 / 0.703 |
| `ddi_val` | 0.697 / 0.704 / 0.692 | 0.704 / 0.719 / 0.709 |

**Tests, scored once each** (three seeds averaged; AUC; difference with its paired 95% interval, `python -m skincancer.compare --a skinnet-noteacher --b skinnet`). DermFM's own scores (its section 17) for the gap.

| Test set | DermFM | `skinnet` | `skinnet-noteacher` | Difference [95%] |
| --- | --- | --- | --- | --- |
| `test` | 0.991 | 0.898 | 0.888 | +0.009 [0.005, 0.014] |
| `milk10k_test` | 0.898 | 0.836 | 0.819 | +0.017 [0.008, 0.026] |
| `ext_asan` | 0.940 | 0.794 | 0.774 | +0.020 [0.017, 0.023] |
| `ext_mcrsl` | 0.899 | 0.808 | 0.773 | +0.035 [0.010, 0.064] |
| `ext_derm7pt` | 0.864 | 0.742 | 0.723 | +0.019 [0.006, 0.032] |
| `ext_isic2019` | 0.929 | 0.681 | 0.646 | +0.035 [0.030, 0.041] |
| `ext_hiba` | 0.953 | 0.846 | 0.828 | +0.018 [-0.000, 0.036] |
| `ext_mednode` | 0.930 | 0.815 | 0.799 | +0.015 [-0.012, 0.043] |
| `dermacon_test` | 0.888 | 0.833 | 0.825 | +0.008 [-0.020, 0.037] |
| `midas_test` | 0.835 | 0.745 | 0.741 | +0.005 [-0.021, 0.028] |
| `derm1m_test` | 0.810 | 0.643 | 0.641 | +0.002 [-0.016, 0.021] |
| `ddi_hold` | 0.771 | 0.686 | 0.686 | +0.000 [-0.024, 0.025] |

- Better on six sets, worse on none. The gains are largest on unseen sources (ISIC 2019, MCR-SL).
- On ISIC 2019 without the 2,138 photos DermFM-Zero saw in pretraining: +0.037 [0.030, 0.045] (2,857 photos), so the gain is not the teacher's memory.
- No gain on dark skin (`ddi_hold`) or MIDAS.
- The gap to DermFM stays large: 0.09 on `test`, 0.25 on ISIC 2019. On `test` at the section 15 threshold: missed cancers DermFM 3.8 %, `skinnet` 6.9 %, control 6.3 %; false alarms 5.2 %, 41.6 %, 47.4 %.

**Size and speed** (one seed, one view, 224 px, this laptop: RTX 4060 Laptop GPU, half precision on the GPU):

| | Parameters | Size (fp32) | CPU, 1 photo | GPU, 1 photo | GPU, batch 32 |
| --- | --- | --- | --- | --- | --- |
| `skinnet` | 2.80 M | 11 MB | 8.2 ms | 3.3 ms | 0.18 ms |
| DermFM | 303 M | 1,213 MB | 324 ms | 17.8 ms | 6.5 ms |

The scored prediction averages three seeds and four flips, twelve passes: about 100 ms a photo on the CPU for `skinnet`, 3.9 s for DermFM.

**Decision (user, 9 Dec):** "Yeah do it": `skinnet` is the kept base model. Its weights, configs, seed average and score table are copied to `checkpoints/skinnet/` (local). The control stays in `runs/` for comparison and never becomes a checkpoint. The user also asked for better results: the next ideas are planned in their own section before any runs.

## 21. Idea A: the patient teacher (9 Dec 2026)

**Asked for by the user (9 Dec):** "I want better results too". Offered four ideas (the patient teacher; a wider SkinNet; Derm1M's unlabelled photos labelled by the teacher; a small network pretrained on ImageNet), the user chose the patient teacher. Written before training.

**What changes from `skinnet`** (`configs/skinnet-idea-a.yaml`; everything else as section 19):
- **Mixup on every batch, scored by the teacher.** Two photos of the batch are blended with a weight drawn uniformly between 0 and 1; the teacher scores the blend and the student learns the teacher's answer on it, and the blended labels (still with label smoothing 0.1). Beyer et al. call this "function matching": the blends show the student far more images between the training photos than the photos themselves, which is where a student most often disagrees with its teacher.
- **150 epochs instead of 60** (warm-up 3, cosine). Beyer et al. find a distilled student keeps improving for hundreds of epochs, and that mixup only pays off on a long schedule.
- **One teacher seed: DermFM's seed 1** (its validation AUC 0.957; seeds 0 and 2: 0.955 and 0.957), in place of the three averaged. Three seeds cost about 4.6 minutes an epoch, which would make 150 epochs 13 hours a seed; one costs about a third.

These are three changes at once: the idea is the recipe as a whole, not each part.

**How it is judged:** seed 0 first, as a first look (about 6 hours; no verdict, no test sets). Its `val`, `midas_val` and `ddi_val` are compared with `skinnet`'s three seeds and the result reported to the user, who decides whether seeds 1 and 2 run. With all three seeds, step 1 under the `unseen` rule against `skinnet` (sections 8 and 11 of DermFM's), then step 2 on the test sets once if it passes.

## 22. Idea A's result: kept as checkpoint 1 (10 Dec 2026)

Seed 0 ran 9 Dec as a first look (validation 0.893, `midas_val` 0.801, `ddi_val` 0.702, against `skinnet`'s seeds 0.856 to 0.866, 0.731 to 0.752 and 0.692 to 0.704); the user said "yeah do it" and seeds 1 and 2 ran (9 to 10 Dec, about 140 s an epoch, 5.8 hours a seed). Best epochs: 146, 139, 139.

**Step 1** (`unseen` rule, against `skinnet`, three seeds averaged each): **passed**. `midas_val` +0.051 [0.000, 0.112], `ddi_val` +0.021 [-0.035, 0.076]; also `val` +0.027 [0.019, 0.035], `milk10k_val` +0.023 [0.010, 0.037], `derm1m_val` +0.028 [-0.014, 0.069].

**Step 2,** every test set once (AUC; paired difference against `skinnet` with its 95% interval):

| Test set | DermFM | `skinnet` | Idea A | Difference [95%] |
| --- | --- | --- | --- | --- |
| `test` | 0.991 | 0.898 | 0.927 | +0.029 [0.021, 0.038] |
| `ext_asan` | 0.940 | 0.794 | 0.838 | +0.045 [0.040, 0.049] |
| `milk10k_test` | 0.898 | 0.836 | 0.855 | +0.018 [0.004, 0.033] |
| `ext_derm7pt` | 0.864 | 0.742 | 0.697 | **-0.044 [-0.069, -0.020]** |
| `ext_isic2019`, photos DermFM-Zero never saw (2,857) | 0.930 | 0.717 | 0.702 | **-0.015 [-0.028, -0.002]** |
| `ext_isic2019`, all (4,995) | 0.929 | 0.681 | 0.695 | +0.014 [0.005, 0.023] |
| `ext_mednode` | 0.930 | 0.815 | 0.863 | +0.048 [-0.006, 0.105] |
| `ext_mcrsl` | 0.899 | 0.808 | 0.835 | +0.028 [-0.043, 0.089] |
| `ext_hiba` (all 279 seen by DermFM-Zero) | 0.953 | 0.846 | 0.852 | +0.006 [-0.023, 0.039] |
| `midas_test` | 0.835 | 0.745 | 0.753 | +0.008 [-0.042, 0.056] |
| `ddi_hold` | 0.771 | 0.686 | 0.681 | -0.006 [-0.053, 0.042] |
| `dermacon_test` | 0.888 | 0.833 | 0.840 | +0.007 [-0.045, 0.057] |
| `derm1m_test` | 0.810 | 0.643 | 0.631 | -0.013 [-0.050, 0.027] |

- Better on the main test set, Asan (12,144 photos) and MILK10k; worse on derm7pt and on the ISIC 2019 photos the teacher's pretraining never saw. No difference on MIDAS and DDI, which decided step 1 on validation.
- ISIC 2019's gain over all its photos comes from the 2,138 that DermFM-Zero saw in pretraining: matching the teacher more closely also copies what the teacher memorised. Only the unseen photos count.
- On `test` at the section 15 threshold: missed cancers 7.5 % (`skinnet` 6.9 %), false alarms 27.2 % (41.6 %; DermFM 5.2 %).
- What derm7pt and ISIC 2019 share is melanoma against moles: derm7pt's photos here are its clinical ones, not its dermoscopic ones, and ISIC 2019 is dermoscopy. Melanomas are about 5 % of SkinNet's training photos (857).
- Correction, 10 Dec: the missed-cancer and false-alarm rates first written in sections 20 and 22 were at P(cancer) 0.5, not at the section 15 threshold; corrected above.

**Decision (user, 10 Dec):** "yeah adopt it", on the recommendation to keep it for the gains on the main set and Asan and to record the two losses. Idea A is checkpoint 1, `skinnet-c1` (`scripts/adopt_checkpoint.py`: config, runs, results and ledger renamed; weights copied to `checkpoints/skinnet-c1/`). It is the reference for later ideas (`scripts/run_idea.sh`, `scripts/step2.sh`). The losses on derm7pt and unseen ISIC 2019 photos are the next target.
