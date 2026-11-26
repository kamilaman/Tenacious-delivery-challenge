# The Lion's Share (የአንበሳው ድርሻ)

A short dramatic Amharic fable (about 75 seconds) of a lion, a hyena, and a fox, with burned-in English subtitles and the reproducible pipeline that builds it.

A lion, a hyena, and a fox go hunting together and catch a fat gazelle, a bushbuck, and a small hare. When the lion asks how to divide the meat, the hyena proposes an equal share and is struck down by the lion's paw. Turning to the fox, the lion asks the same question — and the clever fox gives everything to the king, revealing he learned such wisdom from the fate of his fallen friend.

The pipeline turns one file, `storyboard.json`, into Amharic narration, pictures, music, and finished edits in vertical (`9:16`) and horizontal (`16:9`) formats.

## Run it

You need [uv](https://docs.astral.sh/uv/) and [FFmpeg](https://ffmpeg.org/) on your PATH.

```bash
uv run film
```

`uv run film` validates `storyboard.json` and runs every stage in order: narration, timing, keyframes, video, shots, and film. The finished films are written to `outputs/film/the_lions_share_9x16.mp4` and `outputs/film/the_lions_share_16x9.mp4`.

**No API keys are required to run locally:**
- If `GEMINI_API_KEY` is set in `.env`, narration uses Gemini TTS; otherwise it uses free Microsoft Edge Neural Amharic TTS (`am-ET-AmehaNeural`).
- Cached keyframes in `outputs/keyframes/` and references in `outputs/references/` are reused automatically via `.meta.json` fingerprints; if `KAGGLE_USERNAME` and `KAGGLE_API_TOKEN` are set, changed shots are sent to FLUX.2 klein 4B on Kaggle.
- If no Kaggle music candidate is chosen, FFmpeg synthesizes a clean ambient bed.

## Useful commands

```bash
uv run film --radio-cut             # Amharic voice + English subtitles over a black screen
uv run film --only narration        # one stage: validate, narration, radio-cut, keyframes, music, video, shots, film
uv run film --aspect 16:9           # build one aspect ratio only
uv run film --force --only film     # re-assemble the final film
uv run pytest                       # run the test suite
```

## Where things are

| File | What it is |
|---|---|
| `storyboard.json` | The contract: story, characters (`lion`, `hyena`, `fox`), Amharic narration, English subtitles, keyframe prompts, seeds, and camera moves |
| `schema/storyboard.schema.json` | JSON Schema checked before every run |
| `pipeline/` | One module per stage, plus `common.py` (cache, log, retries), `kaggle_jobs.py`, and `run.py` |
| `outputs/film/` | Finished MP4 films (`the_lions_share_9x16.mp4`, `the_lions_share_16x9.mp4`, `radio_cut_am.mp4`) |
| `index.html`, `site/` | Static showcase page loading `storyboard.json`, `runs.jsonl`, and the films directly |
