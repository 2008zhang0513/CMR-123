# Week 1 — 23–29 November 2026

**Author:** ffff-ty
**Status:** environment and baseline complete; repository bootstrapped.

## 1. Completed this week

- Installed Git and configured the team identity (`ffff-ty`, Essex email).
- Created the team repository and cloned it locally; `origin` points to
  `2008zhang0513/CMR-123`.
- Built a Python 3.12 virtual environment and installed PyTorch (CPU), torchvision,
  ftfy, regex, tqdm, lmdb and Pillow.
- Downloaded the Chinese-CLIP ViT-B-16 checkpoint and ran the baseline end to end.
- Verified both retrieval directions on a four-image sanity set; all four queries
  returned the correct image at rank 1.
- Drafted the repository README, `.gitignore` and `project/` scaffold.

## 2. Key numbers

| Item | Value |
|---|---|
| Model | Chinese-CLIP ViT-B-16 (CPU) |
| Sanity set | 4 images, 4 Chinese queries |
| Top-1 accuracy (sanity set) | 4 / 4 |
| Text-to-image top-1 score range | 0.348 – 0.439 |
| Image-to-text | 4 / 4 matched |
| MUGE zero-shot | not run yet |

## 3. Blockers and risks

- **No local NVIDIA GPU:** fine-tuning must run on AutoDL.
- **GitHub HTTPS:** fixed locally by setting `http.sslBackend=schannel`; Git can now
  reach `origin` without a proxy.
- **Full MUGE is large:** start with a 2k-pair subset before scaling up.
- **Calendar:** Mini-check 1 is on Friday 4 December; the report draft must be ready
  by Wednesday.

## 4. Next week (Week 2)

- [ ] Run zero-shot Recall@1/5/10 on a 2k MUGE subset.
- [ ] Build the 20-query evaluation set (objects / attributes / scenes).
- [ ] Finish and submit the Mini-check 1 report; prepare the 3-minute talk.
- [ ] Merge the first repository scaffold into `main`.

## 5. Evidence

- [Baseline contact sheet](../evidence/week-01/retrieval_result.png)
- [Run log](../evidence/week-01/demo_run.log)
- [Quick start / environment notes](../evidence/week-01/README_QUICKSTART.md)

## 6. Links

- Repository: https://github.com/2008zhang0513/CMR-123
- Baseline code: local `D:\chinese-clip-retrieval` (to be moved into `project/`)
