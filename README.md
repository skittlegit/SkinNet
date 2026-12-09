# SkinNet

A small skin cancer detector: does this skin photo show a cancer? Our own convolutional network (2.8 million parameters), trained from random weights and distilled from DermFM, a fine-tuned dermatology foundation model about 100 times larger (skittlegit/DermFM).

**Status (9 Dec 2026):** `skinnet`, distilled from DermFM, is the kept base model. It beats the same network trained without the teacher on six of twelve test sets and loses on none (AUC 0.898 on the main test set, DermFM 0.991), at 2.8 million parameters and 8 ms a photo on a laptop CPU. Plan and results: [DECISIONS.md](DECISIONS.md), sections 19 and 20.

## The models

| Name | What |
| --- | --- |
| `skinnet` | The base model: SkinNet taught by DermFM's three seeds on DermFM's data and 60 / 20 / 20 splits. |
| `skinnet-noteacher` | The control: the same without the teacher. Shows what distilling gained. |

Later ideas are `skinnet-idea-<letter>`, kept ones `skinnet-c<n>`.

## Run

```bash
python -m skincancer.train --config configs/skinnet.yaml --seed 0     # one seed; needs ../DermFM/checkpoints/dermfm
bash scripts/queue.sh start skinnet-noteacher@none skinnet/0          # detached queue, logs to runs/queue.log
bash scripts/queue.sh status
python -m pytest -q tests
```

## The old SkinNet series

From 12 to 26 Nov 2026 SkinNet was trained on labels alone, on its own splits (checkpoints 1 to 5). That work is kept:
- in git, at tag `old-skinnet-final`;
- its record in [docs/old-skinnet/](docs/old-skinnet/);
- its weights, runs and full history in the backup folder `backups/skinnet-before-distillation-2026-12-07/`.

## Data

The images are not in this repository. Data tables and splits are DermFM's; they hold DDI metadata, so the repository stays private. DDI-2 is for research use only and never shared.
