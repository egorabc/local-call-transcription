# whisper.cpp + Core ML + VAD on Apple Silicon

Build notes for running `whisper-large-v3` locally on an Apple Silicon Mac, fast
enough for batch call transcription (~9x realtime on an M4 Pro), with the Silero
VAD that makes it usable on quiet telephony.

These are sanitized notes from a working production setup. Paths, ports and
tokens are placeholders: substitute your own.

## Why Core ML matters

`whisper.cpp` can run the encoder on the Apple Neural Engine via Core ML. On
`large-v3` this is the difference between "viable" and "too slow": without ANE
acceleration the model runs at RTF 8-15 on CPU (unusable for batch work); with
the Core ML encoder plus the Metal backend it runs at roughly 9x realtime (a
15-minute file in ~1.5-2 minutes).

You need two model artifacts:

1. the standard GGML weights (`ggml-large-v3.bin`), and
2. a Core ML encoder bundle (`ggml-large-v3-encoder.mlmodelc`, ~1.2 GB) that
   `whisper.cpp` loads automatically when it sits next to the GGML file.

## 1. Toolchain

```bash
xcode-select --install          # Command Line Tools (clang, make)
brew install cmake
```

The Core ML encoder is generated with a small Python environment (Apple's
`coremltools`). A throwaway venv is fine:

```bash
python3 -m venv /tmp/coreml && source /tmp/coreml/bin/activate
pip install ane_transformers openai-whisper coremltools
```

## 2. Build whisper.cpp with Core ML + Metal

```bash
git clone https://github.com/ggml-org/whisper.cpp
cd whisper.cpp
# Pin a known-good commit rather than tracking HEAD, so a future upstream
# change cannot silently break your build.
git checkout <commit-you-tested>

cmake -B build -DWHISPER_COREML=1
cmake --build build -j --config Release
```

`-DWHISPER_COREML=1` turns on the Core ML encoder path. Metal and the Accelerate
(BLAS) backend are picked up automatically on macOS. The binaries you want are
`build/bin/whisper-server` (the HTTP server) and `build/bin/whisper-cli` (handy
for debugging a single file).

## 3. Get the models

GGML weights:

```bash
sh ./models/download-ggml-model.sh large-v3
```

Core ML encoder (this is the step people miss). Generate it from the
upstream helper; it converts the encoder and compiles a `.mlmodelc` bundle:

```bash
./models/generate-coreml-model.sh large-v3
```

Leave the resulting `ggml-large-v3-encoder.mlmodelc/` directory next to
`ggml-large-v3.bin`. `whisper.cpp` finds it by name.

> First run compiles the Core ML model and caches it under
> `~/Library/Caches/com.apple.e5rt.e5bundlecache/`. The first inference after a
> reboot is slow (~10 s of model + Core ML load); subsequent calls are fast.

VAD model (Silero, ~885 KB):

```bash
sh ./models/download-vad-model.sh silero-v5.1.2
# produces ggml-silero-v5.1.2.bin
```

## 4. Run the server with VAD

```bash
./build/bin/whisper-server \
  --model      /path/to/models/ggml-large-v3.bin \
  --vad \
  --vad-model  /path/to/models/ggml-silero-v5.1.2.bin \
  --language   ru \
  --host 127.0.0.1 --port 19090 \
  --threads 8
```

Bind to **loopback only** (`127.0.0.1`). The server has no auth of its own;
expose it through a reverse proxy that checks a bearer token (see
[`caddy-launchd.md`](caddy-launchd.md)), or keep it strictly local.

Transcribe a file:

```bash
curl http://127.0.0.1:19090/inference \
  -F file=@call.wav \
  -F response_format=verbose_json \
  -F language=ru
```

`verbose_json` returns segments with timestamps (and word timestamps). Use the
**segment** timestamps for anything time-aligned, not the word ones (see the VAD
timeline gotcha in [`../findings.md`](../findings.md)).

## 5. VAD tuning

The defaults are good for telephony. If you see the VAD clipping real speech or
letting silence through, the two knobs that matter:

- `--vad-threshold` (default `0.5`) - higher = more aggressive silence removal.
- `--vad-min-silence-duration-ms` (default `100`) - shorter gaps are not treated
  as silence boundaries. Nudge up if a brief pause at the very start of a call
  triggers a micro-hallucination.

## Preprocessing input

Normalize loudness and convert to 16 kHz mono before sending. Telephony levels
vary a lot call to call, and `whisper.cpp` wants 16 kHz:

```bash
ffmpeg -i call.mp3 -af loudnorm -ar 16000 -ac 1 call.wav
```

## Performance reference (M4 Pro, 24 GB)

- Model + Core ML load: ~10 s cold, cached afterward.
- Inference: ~9x realtime. An 11-second clip in ~1.2 s; a 15-minute file in
  ~1.5-2 min.
- The server handles **one request at a time** (single Metal context). Concurrent
  files queue at the HTTP layer rather than running in parallel.

## Operational gotcha: Metal OOM lockup

If GPU memory runs short (for example a heavy LLM loaded alongside whisper on the
same unified-memory machine), the Metal backend can enter an error state and
return **HTTP 500 forever** while the process stays alive. A `KeepAlive`
supervisor will not catch this, because the process did not die. Symptoms in the
log:

```
kIOGPUCommandBufferCallbackErrorOutOfMemory
backend is in error state ... recreate the backend to recover
```

Mitigations: keep co-resident models small enough to leave headroom, and run a
**watchdog** that pings the server with a tiny inference on a timer and restarts
it on a 500 (see [`caddy-launchd.md`](caddy-launchd.md)).
