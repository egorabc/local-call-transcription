# Local Call Transcription - field notes

Practical, empirically-tested notes on running **fully local speech-to-text for
phone calls** (Russian-language mono telephony) on Apple Silicon, and getting
**speaker-attributed call summaries** out of it, without sending audio to a SaaS
transcription API.

This is **not a library**. It is a writeup of what worked, what did not, and the
two non-obvious things that turned a hallucinating toy into something that
matches a paid cloud API on quality. If you are about to point `whisper.cpp` at
call recordings, read [`findings.md`](findings.md) first. It will save you a week.

## TL;DR

- **CPU-only ASR is a dead end.** Fast models (`whisper-small`) produce garbage
  on Russian telephony; accurate ones (`large-v3`) run at RTF 8-15 on CPU, which
  is unusable. You need GPU/ANE acceleration or a cloud API. On Apple Silicon the
  **Core ML encoder** makes `large-v3` viable locally.
- **`large-v3` locally is the same model the big APIs serve.** The quality
  ceiling is identical. The only difference is the plumbing around it. Once the
  plumbing is right, local output matches (and on proper nouns slightly beats) a
  paid cloud diarizing API.
- **VAD is mandatory for telephony, and it is the single biggest fix.** Bare
  `whisper.cpp` hallucinates training-data phrases over silence (hold music,
  one-sided pauses) and collapses onto a rigid 30-second grid, dropping large
  chunks of the call. Front-loading a **Silero VAD** to strip silence *before*
  the model fixes both. In our sample it eliminated a ~9% catastrophic-failure
  rate.
- **You probably do not need diarization.** For 2-party mono calls, running a
  diarizer (pyannote / sherpa-onnx) and then resolving roles is *worse* than
  asking an LLM to assign speakers by meaning. We A/B-tested it and **dropped the
  diarizer**. Details and numbers in [`findings.md`](findings.md).

## The stack that worked

```
audio (mono, mp3/wav)
  -> ffmpeg: loudnorm + convert to 16 kHz mono wav
  -> whisper.cpp + large-v3 + Core ML encoder + Silero VAD   (verbose/segment JSON)
  -> [optional] failure detector -> cloud fallback (e.g. Groq large-v3)
  -> LLM role attribution (assign Agent/Customer by meaning, not acoustics)
  -> LLM summary (structured output)
```

Everything before the LLM steps runs **on-device**. The LLM steps can also be
local (we used a local `qwen3` via Ollama) or any API you like.

## What is in here

- [`findings.md`](findings.md) - the benchmark table (RTF / quality / cost), the
  VAD hallucination fix in detail, and the "why we removed the diarizer" A/B
  story. **Start here.**
- [`setup/whisper-coreml.md`](setup/whisper-coreml.md) - build `whisper.cpp` with
  Core ML on Apple Silicon, get the models, run the server with VAD, tuning and
  the Metal-OOM gotcha.
- [`setup/caddy-launchd.md`](setup/caddy-launchd.md) - put a bearer-auth reverse
  proxy in front, run it as an always-on service with launchd, and a watchdog for
  the one failure mode launchd cannot catch.
- [`role-attribution/llm-prompt.md`](role-attribution/llm-prompt.md) - the
  approach and a generic LLM prompt template for assigning speaker roles by
  meaning on mono audio.

## Scope and honesty

- Tested on **Russian-language sales/support phone calls**, mono, ~48 kHz source
  (telephony). The VAD and role-attribution findings should generalize to any
  two-party mono telephony; exact numbers will differ on your audio.
- The "skip diarization" conclusion is specifically for **2-party mono calls
  where roles matter for a summary**. If you need word-level diarization across
  many speakers, that is a different problem and these notes will not help.
- Numbers come from a real production workload (a few thousand call-minutes per
  month). They are reported as we measured them, not idealized.

## License

MIT (notes and prompt templates). No audio, no customer data, no infrastructure
secrets are included.
