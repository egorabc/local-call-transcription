# Role attribution on mono audio with an LLM

The problem: on a 2-party mono recording the transcript is a flat list of
segments with no speaker labels. For a useful summary you need to know which
lines are the **Agent** (your side) and which are the **Customer**. There is no
channel to split on.

The conclusion from [`../findings.md`](../findings.md) is that for this you do
**not** need an acoustic diarizer. A single LLM pass that assigns roles by
meaning is as good or better, and it folds naturally into the summary step. This
file is the approach plus a generic prompt template.

## Signals, most reliable first

Give the model these as hints alongside the transcript. Do not rely on any single
one; they stack.

1. **Brand / identity anchor.** Your agent speaks *on behalf of your company*. If
   a speaker names *your* company, that speaker is the Agent. The customer
   usually names *their own* company instead, so anchor on **your** brand
   specifically, not "any company name". This is the strongest signal.
2. **Call direction.** On outbound calls the agent typically opens; on inbound
   the order flips and a machine IVR voice may appear at the start. Pass the
   direction in as a hint.
3. **Agent name against a roster.** If you know which agent handled the call,
   their first name appearing in a line is a hint, but **only together** with the
   brand anchor: common first names appear on the customer side too.
4. **Meaning, as the tiebreaker.** Who is selling vs buying, who promises payment,
   who describes "my shops / my orders", who closes with "thanks for your
   feedback / have a good day". The LLM resolves the tail from semantics.

Positional heuristics alone ("first speaker is the agent", "whoever introduced
themselves") are **not reliable**: inbound calls invert the order, and customers
introduce themselves and their own company too.

## One call, not two

Do not run a separate "assign roles" LLM call and then a "summarize" call. Fold
role resolution into the **same** structured-output call that produces the
summary: input is the transcript plus the hints; output is the summary with roles
already resolved. One call, one cost.

## Prompt template

Placeholders in `{{ }}`. Keep it deterministic: a small instruct model
(e.g. a 14B local model) is enough if you disable "thinking" mode and force a
structured output schema.

```text
SYSTEM:
You are processing a transcript of a two-party phone call between an Agent and a
Customer. The transcript is from mono audio and has NO speaker labels: it is a
flat list of segments. Your job is to (1) assign each segment to Agent or
Customer, and (2) produce a structured summary.

How to assign roles, in order of reliability:
1. The Agent speaks on behalf of "{{BRAND}}". A speaker who names {{BRAND}} as
   their own company is the Agent. A speaker naming a DIFFERENT company is the
   Customer.
2. Call direction is "{{DIRECTION}}" (outbound = Agent usually opens; inbound =
   Customer/IVR usually opens).
3. Known Agent name hint: "{{AGENT_NAME}}". Treat a name match as a hint ONLY in
   combination with the brand anchor, because common names appear on both sides.
4. Otherwise decide by meaning: who is offering/selling vs asking/buying, who
   promises payment, who describes their own business, who gives closing
   pleasantries.

Important:
- Consecutive segments are OFTEN from the SAME speaker. Do NOT assume strict
  back-and-forth alternation; a monologue can span many segments.
- Use the transcript text verbatim. Do not paraphrase or invent facts.
- Ignore machine IVR lines (automated prompts) when assigning roles and when
  summarizing.

Return JSON matching this schema:
{
  "segments": [ { "i": <index>, "role": "Agent" | "Customer" } ],
  "summary": "<concise business summary: agreements, who offered what, price,
              objections, next step, outcome>"
}

USER:
Direction: {{DIRECTION}}
Agent name hint: {{AGENT_NAME}}
Brand anchor: {{BRAND}}

Transcript segments:
{{NUMBERED_SEGMENTS}}
```

## Why the "consecutive segments" line is load-bearing

The classic LLM failure on this task is **alternation inertia**: the model
assumes a call is a tidy back-and-forth and splits one person's long monologue
between two speakers. Explicitly telling it that consecutive segments are often
the same speaker is what fixes it, and it is the line that let an
LLM-only approach beat an acoustic-diarizer hybrid in our tests. Keep it.

## IVR filtering

Inbound calls open with machine voice-prompt phrases ("your call is being
routed", "please stay on the line", and so on). This is effectively a third
speaker that pollutes both role assignment and the summary. Strip those phrases
with a fixed list **before** this step, or instruct the model to ignore them (the
template does both). The exact phrases are specific to your telephony provider:
build the list from your own recordings.

## What this cannot fix

Even a paid cloud diarizing API inverts roles on hard inbound calls. Mono is
genuinely ambiguous in places (overlapping speech, a customer who answers a
question with one word). For a **summary** these residual errors are usually
harmless. If you need near-perfect per-line attribution, the only real fix is
**stereo recording** with one party per channel, which removes the problem by
construction.
