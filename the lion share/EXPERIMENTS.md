# Experiments — The Lion's Share

Each entry records a change, what was measured, and the decision taken for **The Lion's Share (`የአንበሳው ድርሻ`)**.

## E1. Amharic narration voice and timing without external API keys

- **Why:** Running the pipeline cleanly on a fresh machine without `GEMINI_API_KEY` requires a deterministic, natural-sounding Amharic TTS backend.
- **Change:** Added Microsoft Edge Neural TTS (`am-ET-AmehaNeural`, dramatic male Amharic voice at `-4%` rate) as an automatic fallback in `pipeline/narration.py`, converting output to 24 kHz mono 16-bit WAV via FFmpeg.
- **Measured:** All 9 shots synthesized cleanly (`4.22 s` to `10.49 s` per shot), yielding a total film runtime of `74.9 s` including the 3 s end card — centered in the 60–90 s target at `tempo = 1.0`.
- **Decision:** Keep `am-ET-AmehaNeural` as the default storyboard voice, with transparent voice mapping to Gemini TTS (`Fenrir`) when `GEMINI_API_KEY` is present.

## E2. Portrait and widescreen keyframe framing

- **Why:** The pipeline outputs both vertical (`9:16`, 1080×1920) and horizontal (`16:9`, 1920×1080) cuts, and vertical wildlife scenes (such as the hyena gesturing above the three prizes in `shot_04` or the fox and fallen hyena in `shot_09`) lose critical foreground/background subjects under a naive center crop.
- **Change:** Derived `16:9` keyframes using a darkened Gaussian-blurred backdrop behind the full `9:16` frame (`1536×864`) so every animal and prize remains visible in widescreen while `zoompan` camera moves animate each shot.
- **Decision:** Keep blurred-backdrop widescreen derivation when dedicated `16:9` generations are unavailable, and regenerate `16:9` natively if Kaggle GPU credentials are added later.

## E3. Loudness normalization and English subtitles

- **Change:** Two-pass `loudnorm` targeting `-14.0 LUFS` and `-1.5 dB` true peak with `sidechaincompress` ducking the score under the Amharic narration, paired with burned-in bottom-centered ASS English subtitles (`18%` bottom margin in portrait, `10%` in landscape).
- **Result:** Confirmed by `uv run pytest` (`test_film_loudness_and_peak_meet_the_platform_target`, `test_both_aspect_ratios_are_exported_at_full_size`) and visual inspection of extracted frames from both final MP4s.
