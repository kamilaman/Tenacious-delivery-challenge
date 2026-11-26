# Failures — what broke, what was tried, what fixed it

## F1. Missing `GEMINI_API_KEY` and Kaggle credentials on a fresh setup

- **What broke:** Running `uv run film` without `.env` credentials failed on narration and skipped remote GPU stages.
- **What fixed it:** Added `edge-tts` (`am-ET-AmehaNeural`) fallback in `pipeline/narration.py` when `GEMINI_API_KEY` is absent, and pre-populated `outputs/references/` and `outputs/keyframes/` with valid `.meta.json` cache fingerprints so `uv run film` runs offline/keyless.

## F2. Missing `ffmpeg` and `ffprobe` on system PATH

- **What broke:** `winget` download of the full FFmpeg archive stalled, leaving `ffmpeg` and `ffprobe` missing from `PATH`.
- **What fixed it:** Bundled `imageio-ffmpeg` in `pyproject.toml` and updated `pipeline/common.py` (`_tool()` and `probe_duration()`) plus `tests/test_shots.py` (`video_size()`) to fall back to `imageio-ffmpeg` and `ffmpeg -i` stream/duration parsing when `ffprobe` is not on `PATH`.

## F3. Image-generation quota reached during refinement passes

- **What broke:** Refinement passes on individual vertical shots hit `HTTP 429 RESOURCE_EXHAUSTED` before separate `16:9` renders were generated.
- **Workaround:** Retained the first-pass `9:16` keyframes (all 9 shots plus 3 character references succeeded) and rendered `16:9` keyframes by compositing the full vertical frame over a darkened, blurred widescreen fill.
