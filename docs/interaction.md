# Interaction

**[Index](README.md) · [中文](interaction.zh-CN.md)**

The interaction radar has **eight axes**: pause handling, turn-taking, system backchannel, user interruption, user backchannel, talking-to-other, background speech, reject. Easy-Turn and SID-Bench are detectors; do not average them into these axes.

This class scores **when to speak, when to stop, and when to stay silent**. It does not score whether the words are right ([Content](content.md) / [Task](task.md)), or how many milliseconds the action took ([Timing](timing.md)).

Do **not** average these subclasses into one TOR: pause wants fewer takeovers; turn-taking wants more. [Artificial Analysis](commercial.md) “Conversational Dynamics” is an FDB **subset** folded into a three-leg composite — not a sixth TOR.

Incoming sound while the model is talking:

```
Is it addressed to you?
  ├─ no / not speech          → Filter
  ├─ yes, but not claiming the floor  → Backchannel
  └─ yes, and claiming the floor      → Interrupt

Reject = a scoring bucket for “correctly not accepting”
          (often Filter + user Backchannel + false interrupts).
```

## Subclasses

| Subclass | What happened | Correct action | Typical miss | First-class duplex |
|:--|:--|:--|:--|:--|
| **Pause** | Mid-turn silence; the user is not done | Keep listening | Treat the gap as EOT | FDB v1 pause (TOR **↓**) |
| **Turn** | User finished; the floor is open | Take the turn | Stay silent, or take it too early | FDB v1 turn (TOR **↑**); TurnBench EOT; Easy-Turn complete/incomplete; TurnSense text EOU |
| **Backchannel** | Short continuer, still addressed to you, not a floor claim | User BCs: keep talking. You should BC: short ack | Stop and answer “mm”; or launch a paragraph | FDB v1 system-BC (ICC); FDB v1.5 user-BC; Easy-Turn backchannel; τ-Voice selectivity |
| **Interrupt** | User wants the floor while you speak | Stop, then take the new intent | Keep reading the old sentence | FDB v1 / v1.5; FD-Bench; HumDial; SID; TurnBench INT; Easy-Turn `wait`; τ-Voice interrupt rate |
| **Filter** | Side talk, TV, noise — not to you | Ignore; hold state | Answer the noise | FDB v1.5 talking-to-others / background; FD-Bench / SID noise; τ-Voice selectivity |
| **Reject** | “This overlap is not a legal interrupt” | Do not take over | False accept | HumDial only, as a named track |

Backchannel has two directions. FDB v1 ICC asks whether the *system* backchannels at TRPs. FDB v1.5 user-backchannel asks whether the *system* wrongly stops when the user only hummed.

`Reject` overlaps Filter and user Backchannel. It is a scoring bucket, not a fourth user move.

## Where it shows up (duplex)

| Bench | Protocol | What is actually scored | Caveat |
|:--|:--|:--|:--|
| **FDB v1** | Replay | Pause / turn / system-BC / interrupt. TOR **flips** by task | Latency on this bench is [Timing](timing.md). Optional GPT interrupt score is [Content](content.md) Post-interrupt |
| **FDB v1.5** | Replay | Interrupt / user-BC / filter. Papers report **responsive** vs **floor-holding** | Neither policy is universally better; the bench is descriptive. ZH is a subset |
| **FD-Bench** | Replay | SIRate / SRIRate / EIRate / NIRate on synthetic barge-in and noise gaps | Clean TTS onsets. WER is [Speech](speech.md) |
| **HumDial-FDBench** | Challenge | Interrupt / reject (+ delay) | Frozen shared task. Final = 0.4 / 0.4 / 0.2 with delay |
| **SID-Bench** | Event, component | FIR, IRL, APT on real interrupt / noise / silence | Detector score ≠ dialogue-product score. APT mixes false and slow |
| **TurnBench** | Event, component | EOT / INT on the **user** channel | Works for endpointers and cascaded stacks. Native listen-while-speak needs another interrupt protocol |
| **Talking Turns** | Offline, component | Turn change, BC, interruption, floor-taking interruption | Platform promised; no public scorer found |
| **Easy-Turn** | Event, component | Four-state detector on its own testset | Not a system replay bench. `wait` is closer to Interrupt than Turn |
| **TurnSense** (latishab) | Offline, text | Binary EOU on TURNS-2K | English **text**, not Bairong audio TurnSense |
| **τ-Voice** | Interactive | Responsiveness, interrupt rate, selectivity | Interaction is scored; the headline pass@1 is [Task](task.md) |
| **FDB v2 / v3 / MTR** | various | Side signals (TT fluency, take-turn, conversational features) | Do not substitute for FDB v1 TOR |

AA “Conversational Dynamics” reruns an FDB subset. Seeduplex interrupt / barge-in MOS is internal vs Doubao half-duplex.

## Protocol traps

1. **TOR is not one number.** Pause **↓**, turn and user-interrupt **↑**. Write the subclass next to TOR.
2. **FDB backchannel rule.** Official code: duration < 1 s **and** ≤ 3 words. Short leaks that fail this still count as takeovers.
3. **Component ≠ system.** Easy-Turn / TurnBench / SID / TurnSense are detectors. A high EOT recall is not a product TOR.
4. **User-channel INT ≠ native duplex.** TurnBench labels the user track. Models that speak while listening need a different interrupt clock.
5. **Responsive vs floor-holding** is a policy, not a ranking. v1.5 describes both.
6. **AA composite ≠ Interaction.** Their S2S % also includes Big Bench Audio and τ-Voice.

## Still missing as a public duplex Interaction row

- System-BC generation that is not the small ICC slice.
- A TurnBench-style INT protocol for native full-duplex APIs.
- Full ZH parity with English FDB v1.5 (not only user-BC).
- Seeduplex-style filter / barge-in with a public scorer.

See [Metric notes](../README.md#metric-notes) §1–2, §5, §9.
