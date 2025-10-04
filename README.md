# pytorch-starter

A minimal, production-minded PyTorch starter with:
- Clean training loop (MNIST by default, with `--fake-data` for offline tests)
- Tests (pytest)
- Pre-commit (ruff, black, isort, basic hygiene hooks)
- Dockerfile (runs CPU by default; GPU with `--gpus all` if NVIDIA toolkit installed)
- GitHub Actions CI

## Quickstart

```bash
# 1) Create and activate a virtualenv (example: uv or venv)
python -m venv .venv && source .venv/bin/activate

# 2) Install deps and git hooks
pip install --upgrade pip
pip install -r requirements.txt
pre-commit install

# 3) Run tests
pytest -q

# 4) (Optional) Login to Weights & Biases for experiment tracking
wandb login  # or export WANDB_API_KEY=...

# 5) Train (CPU)
python -m pytorch_starter.train --epochs 1 --fake-data 1

# 6) Train (GPU, if available)
python -m pytorch_starter.train --epochs 1 --batch-size 256
```

### Docker (CPU by default)
```bash
docker build -t pytorch-starter:latest .
docker run --rm -it pytorch-starter:latest
```

### Docker (GPU, if you have NVIDIA Container Toolkit)
```bash
docker run --rm -it --gpus all pytorch-starter:latest   python -m pytorch_starter.train --epochs 1 --batch-size 256
```

### Repo layout
```
pytorch-starter/
  ├── src/pytorch_starter/
  │   ├── __init__.py
  │   ├── data.py
  │   ├── model.py
  │   └── train.py
  ├── tests/
  │   ├── test_shapes.py
  │   └── test_train_step.py
  ├── scripts/train_mnist.sh
  ├── .pre-commit-config.yaml
  ├── .github/workflows/ci.yml
  ├── requirements.txt
  ├── pyproject.toml
  ├── Dockerfile
  ├── .gitignore
  └── README.md
```

### Notes
- Tests and CI use `--fake-data` to avoid network downloads and to keep runs fast.
- Replace MNIST with your task later; keep the CLI and logging structure intact.
- W&B is optional; enable with `--use-wandb` and `wandb login`.
# pytorch-starter
