# Truth Weaver

Truth Weaver is a modular system (Auditory Cortex → Reasoning Engine). It takes corrupted interview audio, produces robust transcripts, performs multi-document contradiction analysis with an LLM, and synthesizes a single, structured “revealed truth” JSON.

## What it does

* Converts noisy/corrupted audio sessions to transcripts using a robust ASR + preprocessing pipeline.
* Extracts claims across multiple sessions, detects contradictions and weighs evidence (including acoustic/prosodic metadata).
* Produces a single, constrained JSON object representing the most likely truth.

## Highlights / Features

* Audio-as-metadata approach: transcriptions are augmented with acoustic/prosodic signals (pitch, energy, whisper vs shout) to help the reasoning stage.
* Two-stage modular pipeline:
    1.  **Auditory Cortex** — preprocessing + ASR (Whisper large-v3 recommended).
    2.  **Reasoning Engine** — LLM-based multi-document analysis with constrained JSON output.
* Schema-first JSON generation and constrained decoding to guarantee syntactically-valid results.

## Architecture overview

A short summary of each stage:

* **Stage 1 — Auditory Cortex:** audio standardization → noise reduction (classical + generative enhancement) → loudness normalization (LUFS) → VAD-based segmentation → ASR (Whisper large-v3 by default).
* **Stage 2 — Reasoning Engine:** transcripts + acoustic metadata → instruction-tuned LLM (function-calling / constrained decoding) → claim extraction, contradiction identification, evidence weighting → final JSON.