# Wangp — WanGP on Kaggle via GitHub Actions

This repository uses GitHub Actions as the **automation/control plane** and Kaggle as the **GPU execution environment**. GitHub-hosted Actions runners do not provide the Kaggle T4 GPUs; Actions uploads the notebook to Kaggle, and Kaggle executes it on its own accelerator.

## Current workflows

### 1. Send WanGP notebook to Kaggle

Workflow: `.github/workflows/kaggle-wangp.yml`

- Runs manually from the Actions tab.
- Installs the official Kaggle CLI.
- Uses the repository secret `KAGGLE_API_TOKEN`.
- Pushes `kaggle/wan-gp-kaggle-preflight.ipynb` using `kaggle/kernel-metadata.json`.
- Requests Kaggle's `NvidiaTeslaT4` accelerator (the Kaggle GPU T4 ×2 option) and internet access.

The notebook currently performs a **safe preflight only**: it reports Python/PyTorch/CUDA/GPU/disk information and clones the official WanGP repository to verify that `wgp.py` exists. It does not install all WanGP dependencies, download model weights, launch generation, or claim to create videos. Those steps must be validated separately against the actual Kaggle image and its available disk/quota.

### One-time Kaggle setup

1. Sign in to Kaggle and open **Settings → API**.
2. Create a Kaggle API token. Treat it like a password; never commit it.
3. In this GitHub repository, open **Settings → Secrets and variables → Actions → New repository secret**.
4. Name the secret exactly `KAGGLE_API_TOKEN` and paste the token value.
5. Open **Actions → Send WanGP notebook to Kaggle → Run workflow**.

The workflow creates/updates the private Kaggle kernel `xsuperwarriorx/wangp-kaggle-preflight`. Kaggle may still enforce account verification, accelerator quota, queue availability, and its own notebook limits.

### 2. Legacy self-hosted GPU check

Workflow: `.github/workflows/wangp-gpu-check.yml`

This separate workflow still requires a self-hosted Linux x86_64 runner with labels `self-hosted`, `linux`, `x64`, and `gpu`. It is **not** the Kaggle workflow and does not use Kaggle's GPUs.

## Next step after the preflight

Inspect the Kaggle run output first. Then choose a WanGP model and compatible dependency set for the actual Kaggle runtime. Do not assume the two T4 cards combine into one 30 GB GPU: normal model placement and multi-GPU support are model/application dependent. Model weights can exceed Kaggle's available working disk, so downloads should be planned before running them.

## Security and cost

- Keep `KAGGLE_API_TOKEN` in GitHub Actions Secrets only.
- Do not commit model weights, credentials, or private generated media.
- Kaggle free accelerator availability, quotas, session duration, and queueing are controlled by Kaggle and can change.
- GitHub Actions automates submission; Kaggle consumes the GPU quota when its notebook runs.
