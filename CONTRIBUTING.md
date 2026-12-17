# Contributing

Thank you for helping improve the voices. `main` is protected: every change goes through a pull request, which a maintainer reviews and merges.

## Report a problem (no audio work needed)

Open an issue with the **Voice problem** template and tell us:
- the voice and language (for example `charon / en`) and the file (`reference.flac` or `emotions/anger.flac`);
- what is wrong: accent, wrong gender or age, noise or clicks, mispronounced words, the emotion sounds like a different person;
- a timestamp if the problem is in one place.

## Submit a better take

1. Generate a new clip with Qwen3-TTS **VoiceDesign** from the voice's `description` in `voice.json` (add the emotion manner for an emotional reference). Synthetic voices only: do not submit recordings of real people or clones of existing voices, commercial voices included.
2. Requirements for a reference:
   - 24 kHz mono FLAC, 8-15 s for a neutral reference, 3-8 s for an emotion;
   - one speaker, no music or background noise, no clipping, short silence at both ends;
   - `*.txt` with the **exact** transcript, including punctuation.
3. Check it:
   - a Whisper transcript matches the `.txt` (character error rate under 5%);
   - for an emotion, ECAPA similarity to the neutral `reference.flac` of the same voice is at least 0.45 (0.30 for joy, 0.25 for anger);
   - it still sounds like the same person when you listen to it right after the neutral reference.
4. Replace the files, update the numbers in `voice.json` (and `voices.json`), and describe in the pull request what was wrong with the old take and how you made the new one (model, description, seed if you have one).

## Add a language

Add `voices/<voice>/<lang>/` with the same files, using the same description with the new language and accent, and a reference text of a similar length.

## Add a new voice

Open an issue first with the description and a sample, so we can check it is not too close to an existing voice.

By submitting a pull request you agree to license your contribution under CC BY 4.0.
