# Wangp — WanGP GPU runner

This repository prepares a GitHub Actions entry point for the upstream [WanGP](https://github.com/deepbeepmeep/WanGP) project.

## What this repository does

- Runs a manual GPU readiness check on a self-hosted Linux runner.
- Verifies that NVIDIA's driver is visible with `nvidia-smi`.
- Clones the official WanGP source into the runner workspace.
- Checks that the WanGP Python entry point is present.
- Uploads generated files from `outputs/` as a GitHub Actions artifact if a later generation step writes them there.

**This first workflow is a setup/compatibility check, not yet a video-generation job.** WanGP's model, prompt, resolution, duration and generation queue need to be configured on the GPU machine before unattended generation can be automated safely.

## Required runner

GitHub-hosted standard runners do not provide the NVIDIA GPU needed for this workflow. Register a Linux x86_64 computer with an NVIDIA GPU as a self-hosted runner for this repository, and add all four labels:

- `self-hosted`
- `linux`
- `x64`
- `gpu`

Install a compatible NVIDIA driver and verify `nvidia-smi` works for the runner service account. Follow the official WanGP installation guide to install its supported Python/PyTorch/CUDA environment and dependencies: [Installation guide](https://github.com/deepbeepmeep/WanGP/blob/main/docs/INSTALLATION.md).

## Run the check

1. Open the **Actions** tab.
2. Select **WanGP GPU readiness check**.
3. Press **Run workflow**.
4. Select the branch and start it.

The workflow fails with a clear message if no matching GPU runner is online or the NVIDIA driver is unavailable.

## Generate videos

WanGP supports its browser UI and headless processing of saved queue/settings files. Once the runner is installed, the next step is to choose and test a specific generation workflow (for example, text-to-video with a selected model and output settings). Do not commit model weights, access tokens, or generated private media to Git.

## Security and costs

- Never place Hugging Face or other access tokens in source files. Use repository Actions secrets.
- Model downloads can be large and may be subject to each model's license.
- A self-hosted GPU machine or cloud GPU provider may incur costs. This repository does not provision paid compute automatically.
