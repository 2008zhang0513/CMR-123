# project/

Team code lives here. The folders are a scaffold agreed in Week 1; owners fill them in
Weeks 2–6.

| Folder | Owner | Purpose |
|---|---|---|
| `data/` | C | MUGE download, sampling, tsv/jsonl/LMDB conversion, ID alignment |
| `features/` | D | image/text encoding, L2 normalisation, `.npy` feature cache |
| `retrieval/` | D | top-k search (t2i / i2t), Recall@1/5/10, mR, MRR |
| `training/` | E | R2 freeze-vision and R3 joint fine-tuning wrappers, hard negatives |
| `demo/` | F | Gradio UI, query set, reverse retrieval mode |
| `configs/` | E | experiment YAML files (R2/R3) |
| `scripts/` | B/E/F | run, evaluate, demo entry points |

Rules:

- One artifact, one owner; ask the owner before changing their module.
- No datasets, checkpoints, `.npy` caches or virtual environments in Git.
- Every module gets a short README or docstring explaining inputs/outputs.
- New dependencies go into `requirements.txt` (owner: B).
