# Timing

**[Index](README.md) · [中文](timing.zh-CN.md)**

The speed radar has **six axes**: turn / stop / resume / semantic-interrupt latency, first audio, and tempo. Semantic-interrupt latency is SID-Bench IRL, not FDB takeover latency.

This class scores **how fast and on what rhythm**. A system can be fast and still barge in on pauses. Timing is not a substitute for [Interaction](interaction.md).

```
user speaking | user stops | you start | you speaking | user barges in | you stop
              |← Response / First audio →|            |← Stop latency →|
```

## Subclasses

| Subclass | Clock starts | Clock stops | What it asks | First-class duplex |
|:--|:--|:--|:--|:--|
| **Response latency** | User yielded the floor | You start speaking | Slow to take a real turn? | FDB v1 takeover latency; FDB v1.5 / FD-Bench response; HumDial delay (0.2 of Final); τ-Voice; FDB v3 first-word / task-completion |
| **Stop latency** | User starts an interrupt | You go silent | How long until you shut up? | FDB v1.5 stop; FD-Bench FSED / EIT; SID IRL |
| **First audio** | The system is allowed to generate | First audible frame / first packet | Pipeline delay (VAD → model → TTS → net) | Almost no paper bench. FDB v3 first-word / tool-call latency; product TTFB; AA / Coval TTFA; Qwen first-packet 234 ms |
| **Tempo** | A time structure the task imposes | Whether you hit it | Rate, deadlines, intentional overlap / sync | **Game-Time** only |

**Response** vs **First audio**: response is dialogue time (user EOT → mouth). First audio is system time (request → first PCM). Users often hear First audio as “slow” even when Interaction TOR looks fine.

SID **APT** folds false interrupts and slow interrupts into one penalty — part Interaction, part Timing. Do not quote it as a pure latency.

## Where it shows up (duplex)

| Bench | Protocol | What is actually scored | Caveat |
|:--|:--|:--|:--|
| **Game-Time** | Interactive | Instruction following under timing / tempo / sync | Tempo, not Content Instruction. Synthetic games |
| **FDB v1** | Replay | Takeover latency, usually **on takeover samples only** | Silent trials excluded. Different denominator from “all samples” |
| **FDB v1.5** | Replay | Stop and response under overlap | ZH subset. Optional prosody is [Speech](speech.md) |
| **FD-Bench** | Replay | IRD, FSED, ERT, EIT | Synthetic barge-in; sharp onsets |
| **SID-Bench** | Event | IRL (stop); APT mixes errors | Component |
| **HumDial** | Challenge | Delay score, 0.2 of Final | Frozen protocol |
| **FDB v3** | Replay | First-word, tool-call, task-completion latency | Mixed with [Task](task.md) Pass@1 |
| **τ-Voice** | Interactive | Voice-interaction latency, Clean vs Realistic | Headline number is still pass@1 |

Vendor / third-party clocks that are **not** first-class paper rows: [AA](https://artificialanalysis.ai/speech-to-speech) TTFA, [Coval](https://benchmarks.coval.ai/models/gemini-live) voice-to-voice, OpenAI / Grok / Qwen first-packet claims. Report them when comparing APIs; do not drop them into FDB latency tables.

## Protocol traps

1. **Denominators differ.** Takeover-only vs all-trial averages are different numbers.
2. **Response ≠ first audio ≠ stop.** Three clocks. “Latency” without a subclass is not comparable.
3. **Product VAD is part of the system.** Aligning every API to the same `silence_duration_ms` is another product.
4. **AA / Coval TTFA is First audio**, not FDB takeover latency.
5. **Do not merge** Timing with Interaction into one “latency score” (SID APT is the cautionary example).

## Still missing as a public duplex Timing row

- First-audio as a first-class **paper** bench (not a blog TTFA).
- Stop latency on commercial APIs with a shared interrupt clock.
- A Tempo set that is not Game-Time’s synthetic games.
- ZH tempo / first-audio.

See [Metric notes](../README.md#metric-notes) §4, §11.
