# Architecture

## The idea

One file, `storyboard.json`, is the contract. Every stage is a module that reads it and writes files into `outputs/`. No stage calls another stage to get its data; it reads the files that stage left behind. That is what makes it possible to change one shot and regenerate only that shot, or swap the entire story without rewriting the assembly pipeline.

```
storyboard.json
      │ validate (schema + rules)
      ├──► narration ──► timing ──────────────┐
      │    one WAV per shot    cut to the voice │
      ├──► keyframes ──► video (optional) ──► shots ──► film
      │    references first,   Wan 2.2 on      clip per   9:16 and 16:9,
      │    then one image per  chosen shots    shot per   subtitles, end card,
      │    shot per ratio                      ratio      mixed sound
      └──► music ───────────────────────────────────────┘
           score or placeholder bed
```

`uv run film` runs them in that order. `pipeline/run.py` is the only place that knows the order.

## The contract

`schema/storyboard.schema.json` (JSON Schema 2020-12, version 1.1) is checked before every run, and `pipeline/validate.py` adds the rules a schema cannot express:

- shot ids are unique and in order;
- every character a shot names exists;
- every music cue points at a real shot;
- both aspect ratios (`9:16` and `16:9`) are present;
- planned length is 60 to 90 seconds including the end card;
- every shot has a `reason`.

## Stages

| Stage | Module | Reads | Calls | Writes |
|---|---|---|---|---|
| validate | `validate.py` | storyboard, schema | nothing | nothing; stops the run on error |
| script | `script.py` | English lines | Gemini text | Amharic proposals for review |
| narration | `narration.py`, `split.py` | narration text, voice, style | Gemini TTS (with key) or Edge Neural TTS (keyless) | `outputs/narration/<lang>/shot_XX.wav`, `durations.json` |
| timing | `timing.py` | measured durations, tempo | nothing | `outputs/timing_<lang>.json` |
| keyframes | `keyframes.py`, `gpu_jobs/flux_keyframes.py` | characters, style block, prompts, seeds | cached assets or FLUX.2 klein 4B on Kaggle | `outputs/references/`, `outputs/keyframes/shot_XX_<ratio>.jpg` |
| music | `music.py`, `gpu_jobs/acestep_score.py` | caption, tempo, key, film length | ACE-Step 1.5 on Kaggle or FFmpeg bed | `outputs/music/` |
| video | `video.py`, `gpu_jobs/wan_i2v.py` | keyframes, motion prompts | Wan 2.2 TI2V-5B on Kaggle (optional) | `outputs/video/shot_XX_<ratio>.mp4` |
| shots | `shots.py` | keyframes, video clips, timing | FFmpeg | `outputs/clips/shot_XX_<ratio>.mp4` |
| film | `assemble.py`, `subtitles.py` | clips, narration, score, timing | FFmpeg | `outputs/film/<slug>_9x16.mp4` and `_16x9.mp4` |

## Caching

Each output has a SHA-256 cache key stored beside it in `<file>.meta.json`. Unchanged inputs print `cache hit` and skip model calls and re-renders; changing one shot regenerates only what that shot touches.

## Tests

`uv run pytest` runs all 109 unit and integration tests using a frozen sample storyboard (`tests/fixtures/storyboard.json`) and real FFmpeg assembly.
