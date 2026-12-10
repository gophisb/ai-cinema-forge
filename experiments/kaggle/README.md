# Wan 2.2 — fox and turtle first MP4 test (Kaggle)

The single-notebook route for the first real video sample is:

- Notebook: `wan22_i2v_smoke_test.ipynb`
- Engine: ComfyUI native nodes + Wan 2.2 TI2V-5B
- Input: one portrait reference still showing a red fox and a tortoise; the notebook supplies the scene prompt
- First output target: portrait 480×832, 73 frames at 24 fps (about 3.04 seconds)
- Output: `/kaggle/working/ai_cinema_forge_fox_turtle.mp4`
- Provenance: `ai_cinema_forge_first_video_provenance.json`

## Run from Android

1. Download the notebook as a raw `.ipynb` file from this repository.
2. Open [Kaggle Notebooks](https://www.kaggle.com/code) and import/upload that notebook.
3. In notebook options, set **Accelerator = GPU T4 x1** (or another available NVIDIA GPU) and **Internet = On**.
4. Run the cells from top to bottom.
5. In the upload cell, choose the approved still image for the shot.
6. Wait for generation and MP4 validation. Download `ai_cinema_forge_first_video.mp4` from the notebook output or `/kaggle/working` file browser before the session expires.

The notebook pins the ComfyUI source commit, resolves and records exact Hugging Face model revisions at runtime, downloads model files once into their final storage, checks required native nodes, and validates the MP4 with FFprobe. It does not use the GitHub Actions Kaggle-sync workflow.

## Hardware, storage and free-compute limits

- The model files total about 17 GB. The notebook stops before download if free working storage is below 19.5 GiB.
- The first test is deliberately short and low-resolution to reduce compute demand; quality is not representative of a final film.
- Kaggle free GPU allocation and quotas are variable. A GPU session is not guaranteed.
- No paid fallback, paid API, subscription, credit purchase, public tunnel, Kaggle API key, or GitHub secret is used.
- A phone is the control/review device; it does not run the video model locally.

## Security and recovery

- ComfyUI binds to `127.0.0.1` only.
- No credentials are requested or printed.
- Model weights and generated media stay outside Git.
- The generated MP4 and provenance JSON are separate output files; a failed generation does not overwrite repository assets.

## GitHub → Kaggle sync (optional, no execution)

The separate `.github/workflows/kaggle-sync.yml` workflow only uploads a private Kaggle notebook version using `kaggle kernels push --no-run`. It does not allocate a GPU or generate video. It is not required for the manual import/run path above. Never remove `--no-run` as a shortcut.

## Acceptance gate

A run counts as a generated sample only when:
1. An MP4 file exists and can be opened.
2. FFprobe reads its duration, dimensions, frame rate and codec.
3. The creator reviews motion, identity preservation and visual artifacts.
4. The prompt, input-image checksum, model revisions, ComfyUI revision and output checksum are recorded.

A notebook starting, downloading weights, or queueing a job is not by itself a successful video-generation result.


## Seven-shot Duaa story notebook

For the user's seven-scene fictional story, use `duaa_story_7shots.ipynb` instead of the single-image smoke test:

- Text-to-video: no uploaded reference image is required; the optional Wan start-image input is omitted.
- Seven short portrait clips: 480×832, 65 frames each, 24 fps.
- Assembly: FFmpeg.
- Arabic narration: `edge-tts==7.4.2`, Microsoft online voice `ar-DZ-IsmaelNeural` (no API key; narration text is sent to the service).
- Background: locally synthesized soft bowed-string-like ambient bed, not a real cello recording.
- Final output: `/kaggle/working/ai_cinema_forge_duaa_story.mp4`.

Import this notebook into Kaggle, enable GPU and Internet, then run all cells from top to bottom. It does not use the GitHub Actions sync workflow or Kaggle API credentials. The notebook is configured for the fox-and-turtle shot. It still requires a reference still to be uploaded in Kaggle. The notebook has not yet been executed on a live Kaggle GPU; output quality and runtime remain unverified.
