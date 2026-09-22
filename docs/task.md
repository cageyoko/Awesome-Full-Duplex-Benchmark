# Task

**[Index](README.md) · [中文](task.zh-CN.md)**

The intelligence radar is cut by **capability**. This half is **job done** and **disfluency**. The content half is in [content](content.md).

This class scores **getting work done while the user is talking** — tools, arguments, chained calls, under disfluency. Chat-only systems should mark the class **N/A**, not zero.

[Content](content.md) Instruction asks “are you still doing the requested thing?”. Task asks “did the API / database / policy step actually fire correctly?”. [Interaction](interaction.md) take-turn on a tool bench is a side signal, not the Task score.

## Subclasses

| Subclass | What it asks | Typical miss | First-class duplex |
|:--|:--|:--|:--|
| **Tool select** | Right function / API | Plausible but wrong tool | FDB v3 Tool F1; τ-Voice (implicit in pass@1) |
| **Args** | Slots filled from speech | Drops a date, swaps a city after ASR noise | FDB v3 argument accuracy; τ-Voice DB state |
| **Chain** | Multi-step calls stay consistent | Step 1 works, step 2 uses a stale id | FDB v3 Pass@1; τ-Voice vs text τ²-bench |
| **Disfluency** | Still correct under filler, pause, hesitation, false start, **self-correction** | Treats a restart as a second intent | FDB v3 real disfluent speech; τ-Voice spoken sim |

**User Correction ≠ self-correction.** “9am → 10am” is [Content](content.md) Correction. “I want— wait, I want the blue one” (same intent, restart) is Task Disfluency.

## Where it shows up (duplex)

| Bench | Protocol | What is actually scored | Caveat |
|:--|:--|:--|:--|
| **FDB v3** | Replay, **real** disfluent speech | Tool F1, arg acc, Pass@1; also take-turn / interrupt / filler / latency | Four domains: travel, finance, housing, e-commerce. Self-correction + chained calls fail most. Housing is hardest in the paper |
| **τ-Voice** | Interactive user sim | pass@1 vs **the same** text τ²-bench tools / policies / DB (278 retail / airline / telecom) | Clean vs Realistic (noise / accent / turn-taking). Interrupt rate / selectivity → Interaction; latency → Timing |

[AA Agentic Performance](https://artificialanalysis.ai/speech-to-speech) **is** τ-Voice. Their composite also folds BBA and an FDB subset — split the legs.

Gemini’s **ComplexFuncBench Audio** is closed. Public [ComplexFuncBench](https://github.com/zai-org/ComplexFuncBench) is text.

## Adjacent (spoken tools, not floor control)

| Bench | Why adjacent |
|:--|:-|
| **VoiceAgentBench** | Spoken tool select / args / chain / safety; TTS; no barge-in scoring |
| **AudioCRAG** | Spoken RAG (web / KG). Stream RAG paper; Human split was promised |
| Text **τ-bench / τ²-bench / BFCL** | Same tasks, no audio. Use as the text ceiling next to τ-Voice, do not list as a duplex row |

OpenAI Cookbook **RUN** is a cousin of τ-Voice (simulated full-duplex caller + tools). It is not a shared public set.

## Protocol traps

1. **Replay real audio ≠ interactive sim.** FDB v3 cannot change the next user event. τ-Voice can, and the user is TTS + noise, not a held-out human.
2. **pass@1 vs Tool F1.** τ-Voice / τ²-bench check final DB state (+ spoken confirmation). FDB v3 also reports per-call Tool F1 / args. Do not average.
3. **Clean vs Realistic** on τ-Voice is a condition, not a subclass.
4. **Chat-only → N/A**, not 0.
5. **AA S2S % is not Task.** Only the Agentic leg is.

## Still missing as a public duplex Task row

- A Chinese grounded tool bench with overlap.
- An open audio ComplexFuncBench (the Gemini number is not rerunnable).
- Tool-use after a *user* correction that is scored as both Content and Task without mixing the two.

See [Metric notes](../README.md#metric-notes) §8, §10 and [Commercial API evals](commercial.md).
