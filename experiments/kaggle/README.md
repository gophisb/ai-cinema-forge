# Wan 2.2 — first free GPU test (Kaggle)

This is an experiment notebook, not an application runtime. It uses Kaggle's free GPU allocation if available, ComfyUI and Wan 2.2 TI2V-5B. No paid API, subscription, credits, Hugging Face token, or public tunnel is used.

## Run from Android

1. Open the notebook file in this repository and download the raw `.ipynb` file:
   [wan22_i2v_smoke_test.ipynb](https://github.com/gophisb/ai-cinema-forge/blob/main/experiments/kaggle/wan22_i2v_smoke_test.ipynb)
2. Open [Kaggle Notebooks](https://www.kaggle.com/code) and create/import the downloaded notebook.
3. In notebook settings, set Accelerator to **GPU T4 x1** (or the free GPU currently offered) and Internet to **On**. Availability is quota/queue dependent.
4. Run cells in order. The model download is about 18 GB; allow time and data.
5. In the upload cell, select the approved story still image. The next cells launch ComfyUI on localhost, submit the Wan workflow, wait for completion, and preview the MP4 inside the notebook.
6. Download the MP4 from Kaggle before the session expires. Kaggle temporary storage is not permanent.

## GitHub → Kaggle sync (safe, no execution)

The repository now includes a manual GitHub Actions workflow at `.github/workflows/kaggle-sync.yml`. Its only action is to save the notebook as a Kaggle version using `kaggle kernels push --no-run`. It does **not** start the notebook, download model weights, allocate a GPU session, or generate a video.

One-time setup:

1. In Kaggle, create/download your API credentials from [Kaggle API settings](https://www.kaggle.com/settings/api). Use the username and key from the downloaded `kaggle.json`; never upload that file to GitHub.
2. In the GitHub repository, open **Settings → Secrets and variables → Actions**.
3. Add two repository secrets named exactly `KAGGLE_USERNAME` and `KAGGLE_KEY`. Put your Kaggle username in the first and the API key in the second.
4. Open the repository's **Actions** tab, choose **Sync Kaggle notebook (no execution)**, and select **Run workflow**.

The workflow fills the Kaggle account name into `kernel-metadata.json` at runtime; the committed metadata contains only a placeholder. The Kaggle notebook is created as private. The workflow is manual-only and uses read-only GitHub repository permissions.

**Important:** a later workflow that actually runs Wan on GPU must be a separate, explicit step with a separate approval. Do not change this sync workflow to remove `--no-run` as a shortcut.

## What this test produces

- Input: one still image and a restrained motion prompt.
- Engine: Wan 2.2 TI2V-5B through native ComfyUI nodes.
- First-pass output: portrait 480x832, 49 frames at 24 fps (about 2 seconds).
- Hardware: intended for Kaggle T4 16 GB with ComfyUI low-VRAM mode. This is a feasibility experiment, not a guarantee that every free session will be allocated or finish successfully.

## Security and cost boundary

- ComfyUI listens only on `127.0.0.1`; no Pinggy/ngrok/Cloudflare public tunnel is created.
- No access token or secret is required for the public model files.
- The notebook clones ComfyUI from its upstream main branch and records the exact checked-out commit when run. This is a smoke-test convenience; pin a reviewed commit before production use.
- No model weights or generated MP4s are committed to this repository.
- Kaggle's free GPU availability is limited and may queue or be unavailable. No paid fallback is configured.
- Kaggle API credentials are supplied only as GitHub Actions secrets; they must never be printed, committed, or pasted into chat.

## Upstream references

- [Wan 2.2 official model](https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B)
- [ComfyUI](https://github.com/Comfy-Org/ComfyUI)
- [Comfy-Org Wan 2.2 repackaged weights](https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged)
- [Kaggle notebook GPU documentation](https://www.kaggle.com/docs/notebooks)
- [Kaggle CLI kernel push reference](https://github.com/Kaggle/kaggle-cli/blob/main/docs/kernels.md)
- [Tested low-VRAM 15 GB workflow reference](https://huggingface.co/myyinyue/wan22-comfyui-workflows)

## Acceptance gate

A test passes only when the MP4 exists, FFprobe can read its codec/dimensions/frame rate/duration, and a human approves motion quality and identity preservation. A notebook starting successfully is not a successful video-generation result.
