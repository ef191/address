## Setup

```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python cli.py init
```

**The ultralytics pin is load-bearing.** The detector weights come from the
YOLOv12 fork. Version 8.4.x renamed the v12 attention weights (`qkv` → `qk`) and
every `predict()` raises `AttributeError`; 8.3.63 has no v12 blocks at all and
cannot unpickle the checkpoint. `requirements.txt` pins `8.3.203`. Do not relax it.

**The detector weights are not in this repo** — 114 MB, over GitHub's limit.
Ask the project owner for the shared Google Drive link, then put the `.pt` file in
the repo root. `config.py` expects this exact filename:

```bash
uvicorn app:app                            # http://localhost:8000
```

Do not add `--reload`. It runs a second process; on Windows, closing the console
orphans the app, which keeps serving and keeps indexing.

## Moving to AWS

Put `pipeline.run.process` on a worker queue, swap SQLite for RDS (schema
unchanged), add auth, and serve crops from S3. `detect()` and `embed()` are the
two places to swap in GPU models; embedding at ~0.8s per crop on CPU is the
largest single win.

5Em3XUdUdyUgHmGyQWnPzn8w8nXyxSsNF72rrQz9mXaxZXKC
