# Synthetic-Media Disclosure

**All audio artifacts in this repository were generated using artificial intelligence. They are provided solely for educational and research purposes. No real person's voice was cloned or impersonated.**

# Task 06: Constructing and Evaluating Synthetic Media

## Project Description

This project converts a data-supported narrative from the Urban Air Quality and Climate Analysis project into synthetic audio. The experiment compares two text-to-speech configurations and evaluates their clarity, pacing, prosody, naturalness, and limitations.

## Source Material

The narration is based on research examining urban air quality and climate conditions across ten U.S. cities. The complete narration is available in `source_script.txt`.

## Synthetic Artifacts

- `synthetic_audio_attempt1_edge_AI_GENERATED.mp3`
  - Voice: `en-US-AriaNeural`
  - Speaking rate: `-5%`

- `synthetic_audio_attempt2_edge_AI_GENERATED.mp3`
  - Voice: `en-US-JennyNeural`
  - Speaking rate: `0%`

## Reproduction Instructions

1. Install Python.
2. Open a terminal inside the project folder.
3. Install Edge TTS:

```powershell
py -m pip install edge-tts
Generate Attempt 1:py -m edge_tts --file source_script.txt --voice en-US-AriaNeural --rate=-5% --write-media synthetic_audio_attempt1_edge_AI_GENERATED.mp3

Generate Attempt 2:py -m edge_tts --file source_script.txt --voice en-US-JennyNeural --rate=+0% --write-media synthetic_audio_attempt2_edge_AI_GENERATED.mp3

An internet connection is required. No payment card was required for this experiment.

Evaluation Summary

Attempt 2 was more convincing because the Jenny neural voice and normal speaking rate produced smoother and more efficient narration. Both attempts remained identifiable as synthetic upon careful listening because of their consistent rhythm, limited emotional variation, and occasional unnatural emphasis.

Detection and Provenance Check

A separate AI model was asked to evaluate whether the transcript showed characteristics commonly associated with AI-generated writing. The complete method, result, limitations, and evidence are documented in detection_check.md.

Key Learning

Voice selection, speaking rate, punctuation, and sentence length significantly affect synthetic-audio quality. Although neural voices can communicate research clearly, human review remains necessary to identify unnatural cadence, emphasis, and emotional delivery.

Repository Contents
README.md — Project overview and reproduction instructions
source_script.txt — Complete research narration
process_log.md — Tools, settings, attempts, failures, and reflections
detection_check.md — Detection and provenance-check results
Two clearly labeled AI-generated MP3 files
artifacts/screenshots — Evidence screenshots