# CMR-123 — Chinese Image–Text Cross-Modal Retrieval

CE101 Team Project (TP4) · Chinese-CLIP + MUGE Retrieval · University of Essex

**Status:** Week 1 — environment and baseline ready; repository being bootstrapped.

---

## 1. What this project is

A Chinese cross-modal retrieval system built on a pretrained **Chinese-CLIP** model and the
**MUGE Retrieval** dataset. For a Chinese text query, the system returns the most relevant
images; for an input image, it can also return the most relevant Chinese descriptions.

The core pipeline is:

```text
image  -> ViT-B-16 image encoder -> 512-d L2-normalised feature
text   -> RoBERTa text encoder  -> 512-d L2-normalised feature
       -> cosine similarity -> top-k ranking
```

The project is assessed as a **team product (65%) + team report (35%)**; two Friday
mini-checks in Weeks 2 and 4 contribute to the project-management marks.

## 2. Repository layout (planned)

```text
CMR-123/
├─ project/
│  ├─ data/          # MUGE download, sampling, LMDB, ID checks
│  ├─ features/      # image/text encoding and feature cache
│  ├─ retrieval/     # top-k search, Recall/mR metrics
│  ├─ training/      # R2 freeze-vision and R3 joint fine-tuning
│  ├─ demo/          # Gradio text-to-image / image-to-text UI
│  ├─ configs/       # experiment configs
│  └─ scripts/       # run/eval/demo entry points
├─ docs/
│  ├─ weekly/        # weekly progress records
│  └─ report/        # final report sources
├─ results/          # small metrics/figures only (no checkpoints)
├─ tests/            # smoke and metric tests
└─ README.md
```

The baseline code currently lives outside this repository (local CPU environment).
It will be moved into `project/` in Week 2 after the team agrees on the layout.

## 3. Team and ownership

| GitHub | Role | Owns |
|---|---|---|
| `ffff-ty` | A — Lead / repository admin | README, weekly reports, integration, demo coordination |
| TBD | B — Environment & baseline | environment, dependencies, reproducible baseline |
| TBD | C — Data | MUGE, tsv/jsonl/LMDB, ID alignment |
| TBD | D — Retrieval & evaluation | feature cache, top-k, Recall/mR |
| TBD | E — Training & fine-tuning | AutoDL, R2/R3, experiment log, checkpoints |
| TBD | F — Demo & usability | Gradio, query set, usability, presentation |

One artifact has one owner. Cross-cutting work is agreed in the Friday sync and tracked in
GitHub Issues.

## 4. Data and weights — never committed

These are intentionally excluded by `.gitignore`:

- `datapath/`, `datasets/`, `checkpoints/`, `experiments/`
- `*.pt`, `*.pth`, `*.npy`, `*.lmdb`, `*.zip`

Model weights and full datasets are shared through a release/cloud link with a checksum.
The README will be updated with exact links when the team freezes the data version.

## 5. Milestones (2026–27)

| Date | Milestone | Notes |
|---|---|---|
| Fri 4 Dec 2026 | Mini-check 1 | 1–2 page English report + 3-minute talk; submit to NWU TA by end of Friday |
| Fri 18 Dec 2026 | Mini-check 2 | Same format; contributes to the 10 project-management marks |
| Fri 8 Jan 2027, 23:59 | Team Report (40%) | Submit via FASER |
| Fri 15 Jan 2027 (tbc) | Final demo | Week 6 lab; 8–10 min presentation + Q&A |

Individual deadlines run in parallel: Transferable Skills Quiz (25 Dec 2026) and
Individual Statement (30 Dec 2026).

## 6. Weekly records

Weekly progress is recorded in [`docs/weekly/`](docs/weekly/). Each record should contain:

- what was completed, with links to commits/PRs;
- key numbers (Recall, latency, sample counts);
- blockers and who is needed;
- the plan for the following week.

## 7. Current baseline (external, Week 1)

The CPU baseline was run locally on 2026-11-27 with Chinese-CLIP ViT-B-16:

| Query | Top-1 image | Score |
|---|---|---|
| 一只在草地上奔跑的狗 | dog.jpg | 0.435 |
| 红色的小汽车 | red_car.jpg | 0.368 |
| 学生在图书馆看书 | library.jpg | 0.348 |
| 一只猫 | cat.jpg | 0.439 |

All four queries hit the correct image at rank 1; image-to-text also matched all four.
The run log and contact sheet are kept locally and will be added as evidence in Week 2.

## 8. Contributing

1. Create a branch: `git checkout -b feat/<role>/<topic>`.
2. Keep commits small; use `type(scope): summary` messages.
3. Open a pull request into `main`; at least one teammate reviews.
4. Never commit data, weights, virtual environments or secrets.
