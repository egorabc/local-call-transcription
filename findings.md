# Findings

What we measured running local STT on real Russian-language phone calls, and the
two non-obvious decisions that mattered most. Read this before building.

## 1. The benchmark table

ASR engines, measured on real calls (Russian telephony, mono). RTF =
real-time-factor (lower is faster; 1.0 = transcribes in real time).

| Engine | RTF | Notes |
|---|---|---|
| `whisper-small`, local CPU | ~1.5 | **Unusable.** Whole sentences come out as nonsense on Russian telephony. |
| `whisper-large-v3`, local CPU | ~8-15 | Accurate but **far too slow on CPU.** Needs GPU/ANE. |
| `whisper-large-v3`, GPU/ANE (Apple Silicon, Core ML) | < 1 | **Viable locally.** Same model the big APIs serve, so same quality ceiling. |
| `whisper-large-v3`, cloud API (e.g. Groq) | ~0.04 | Quality on par with paid diarizing APIs; returns segment + word timestamps. Good **fallback**. |

**Two takeaways that save weeks:**

1. **There is no fast-and-good CPU option.** Fast = garbage, good = too slow.
   Either accelerate (Core ML / CUDA) or use an API. Do not waste time tuning
   `small`/`medium` on CPU hoping for both.
2. **Local `large-v3` is not a downgrade from the cloud.** It is the *same model*.
   Cloud APIs win on convenience and speed, not on transcription quality. Once
   you fix the plumbing (next section), local output is equal, and noticeably
   **cleaner on names and place-names**, where cloud diarizing APIs tend to
   mangle proper nouns.

## 2. VAD: the single biggest fix

This is the part most people get wrong, so it gets the most space.

### The failure

Bare `whisper.cpp` on quiet mono telephony (calls with long one-sided pauses: the
agent listening, ring-back tones, hold music) fails two ways:

- **Hallucination over silence.** With no speech to transcribe, the model emits
  high-frequency phrases from its training data (in Russian, the classic is
  *"Продолжение следует..."* / *"Спасибо за просмотр"*, YouTube subtitle
  boilerplate). It invents text that was never spoken.
- **30-second grid collapse.** Without voice-activity boundaries, the decoder
  falls back to a rigid 30 s window and loses whole stretches of the call.

On a sample of ~235 calls (each transcribed two ways for comparison), this hit
**~9% of calls catastrophically**: stop-phrase hallucinations, 30 s collapses,
and low-density outputs, with the worst ~5% losing more than 60% of their text.

### The fix

Front-load a **Silero VAD** so silence is stripped *before* audio reaches the
model:

```
--vad --vad-model /path/to/ggml-silero-v5.1.2.bin
```

Verified on the worst offenders: hallucinations gone, the lost first-30-seconds
restored, and, importantly, on a **genuinely empty call the VAD honestly returns
nothing** instead of inventing a conversation. Word-level quality after VAD is on
par with a paid cloud API, and cleaner in overlap zones.

What VAD does **not** do: it does not assign speaker roles. That is a separate
step (section 3).

### A timestamp gotcha (whisper.cpp + VAD)

With VAD enabled, **use `segment.start/end` for real-timeline timestamps, not
`words[].start/end`.** The word timestamps come back on a *compressed*
(silence-removed) timeline, a known quirk, so if you merge transcripts with
anything else by time (diarization, channels), word timestamps will be off.
Segment timestamps are on the real timeline.

### A failure detector for cloud fallback

If you want a safety net, detect a blown local transcription and retry on a cloud
API. After VAD the signature changed (the 30 s collapse is gone), so the detector
is: **empty / ultra-short output** (text-length divided by duration below a
threshold) **plus residual stop-phrases** (regex on the boilerplate phrases
above). On a trigger, fall back to e.g. Groq `large-v3`.

## 3. Why we removed the diarizer (and you might too)

The instinct for "who said what" is to run a diarizer (pyannote, sherpa-onnx) and
then map `SPEAKER_A/B` to roles. We built that, A/B-tested it against a
**diarizer-free LLM approach**, and **deleted the diarizer.** Here is why.

### The two approaches and how they fail

- **Diarizer-only** fails on *similar voices* (two same-gender speakers collapse
  into one cluster) and *cuts phrases mid-sentence* on acoustic boundaries ("The
  money | will arrive on the account" split across speakers).
- **LLM-only** (feed the plain transcript, ask the model to assign roles by
  meaning) historically failed by *alternation inertia*: it assumes back-and-forth
  and splits one person's consecutive lines between two speakers.

Their errors are **opposite**, which is why a hybrid (diarizer draft, then LLM
corrects by meaning) looked attractive at first. But:

### The A/B result

We ran a hybrid (diarizer-draft + LLM-corrector) against LLM-only on real calls,
scoring distinct role-attribution errors per call. Across 11 calls (4 + 7 in two
rounds), three-way against a paid cloud diarizing API:

- By raw error count, hybrid and LLM-only were **roughly tied.**
- The diarizer **helps on short Q&A / confirmations**, but those roles ("Yes", a
  city name, "Hello") **do not matter for a summary**; the facts are the same
  either way.
- The diarizer **actively hurts on long monologues.** It repeatedly glued a
  customer's monologue ("I'll pay / I'll confirm") onto the *agent's* turn. That
  is an **expensive error for a summary**: it corrupts *who promised what*.
- The original pain that motivated the diarizer (the LLM splitting one person's
  consecutive lines) was **already solved by a better prompt.** An LLM-only pass
  with a sharpened prompt keeps monologues whole.

Summary of the three-way: **LLM-only clean in 6/7**, hybrid wrong in 5/7 (the
acoustic anchor *misled* the LLM on clean alternation), cloud API ~5/7 but with
text defects (mangled names/place-names, shredded overlapping speech).

### Conclusion

For 2-party mono calls where you want a **summary**, drop the diarizer. LLM-only
is **greater than or equal to** the hybrid and the paid cloud diarizing API on
role quality, with cleaner local text, minus an entire service, several pipeline
nodes, a merge step, and a point of failure.

> The meta-lesson: if a simple approach is proposed first (here, "let the LLM
> assign roles by meaning"), **build that to completion first** and only add
> machinery (a diarizer) if the baseline genuinely cannot carry it. We did it
> backwards and spent a day proving the simple thing was right all along.

## 4. Role attribution on mono: what actually works

Since there is no channel separation on mono, role assignment is semantic. Most
reliable signals, in order:

1. **A brand/identity anchor.** The agent speaks *on behalf of the company*. If a
   speaker names *your* company, they are the agent. (The customer often names
   *their own* company, so match your brand specifically, not "any company
   name".)
2. **Call direction (inbound/outbound)** as a hint. On outbound the agent usually
   opens; on inbound the order flips and an IVR "speaker" may appear.
3. **The agent's name**, matched against a known roster, but only *together* with
   the brand anchor, since common first names appear on the customer side too.
4. **The LLM on the tail.** Fold role resolution into the same LLM call that
   produces the summary (input: transcript + hints `{direction, agent_name,
   roster, brand}`; output: structured summary with roles already resolved). No
   separate "+1 LLM call just for roles".

Deterministic signals (1-3) confidently cover the majority; the LLM cleans up the
tail (inbound calls, no-brand calls, IVR noise). Note: even a **paid cloud
diarizing API inverts roles** on hard inbound calls, so the mono tail is
unsolvable for *any* approach. The only thing that kills it outright is **stereo
recording** (one party per channel), if your telephony provider offers separate
channels.

Full approach and a generic prompt template:
[`role-attribution/llm-prompt.md`](role-attribution/llm-prompt.md).

### IVR filter (needed regardless)

Inbound calls open with machine voice-prompt phrases, a third "voice" that
pollutes both diarization and the summary. Strip them with a fixed list *before*
role resolution (or simply do not feed them to the summary). The exact phrases
are provider-specific: build the list from your own IVR.

## 5. Cost levers (in priority order)

If cost is the driver, these matter far more than swapping ASR providers:

1. **Do not transcribe junk.** Pre-filter by call duration and pipeline stage
   before transcribing at all. In our workload this cut volume by 30-60%. This is
   the biggest lever by a wide margin.
2. **Pick the right model for the *summary* step**, not just the ASR step.
3. **VAD-trim silence** before ASR. This also reduces billed audio if you fall
   back to a per-second cloud API.

Swapping one cloud transcription provider for another to save ~$10/month is **not
worth the engineering hours**. The levers above are.
