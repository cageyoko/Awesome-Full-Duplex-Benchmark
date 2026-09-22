# Speech

**[Index](README.md) · [中文](speech.zh-CN.md)**

This class scores **whether the audio is usable**. Papers under-cover it; a product report still needs the row. It is **not a fourth radar** — rows sit under [Adjacent](../README.md#adjacent-not-on-these-charts).

It is not [Interaction](interaction.md) (should you speak) and not [Timing](timing.md) (when). A model that stops on time can still be unintelligible or die mid-utterance.

## Subclasses

| Subclass | What it asks | First-class duplex | Easy to confuse with |
|:--|:--|:--|:--|
| **Intelligibility** | Can a person / ASR hear **model** speech? | FD-Bench WER on model audio | [AA-WER](https://artificialanalysis.ai/articles/aa-wer-v2) is **user/ASR** (`VoxPopuli-Cleaned-AA`, `Earnings22-Cleaned-AA`, held-out AgentTalk) |
| **Prosody** | After overlap, do volume / rate / cut-off sound human? | Optional FDB v1.5 prosody judge | VocalBench / Grok human pref (accent, pronunciation) — adjacent or vendor MOS |
| **Noise** | Background speech, echo, channel bleed | SID noise/silence APT & FIR; FD-Bench NIRate | Filter ([Interaction](interaction.md)) asks “should you answer?”, Noise asks “is the channel dirty?” |
| **Stability** | No-response, hang, dropout mid-stream | Almost no paper bench | τ-Voice “no response” errors are logged in trajectories, not a standalone Speech row |

Judge / MOS numbers need extra credentials. Do not mix judged Speech rows with timing-only Interaction leaderboards.

## Where it shows up (duplex)

| Bench | Protocol | What is actually scored | Caveat |
|:--|:--|:--|:--|
| **FD-Bench** | Replay | WER on model audio; NIRate on noise gaps | Synthetic. WER ≠ AA-WER |
| **FDB v1.5** | Replay | Optional prosody under overlap | Skip if you have no judge credentials; timing-only is valid |
| **SID-Bench** | Event | Noise / silence false interrupts | Component. Also Interaction Filter |

Vendor / third-party that are **not** first-class here: Seeduplex fluency MOS (closer to Interaction / Timing), Grok blind human vs OpenAI (pronunciation / accent / prosody), VocalBench acoustics, URO “oral” quality.

## Adjacent (usable audio, wrong object)

| Bench | Object | Keep it out of duplex Speech |
|:--|:--|:--|
| **AA-WER** | User speech → text | Transcription of the caller, not the model’s mouth |
| **VocalBench / URO Oral** | Half-duplex voice quality | No overlap protocol |
| **Big Bench Audio** | Audio **reasoning** | [Content](content.md) adjacent, not intelligibility |

## Protocol traps

1. **Model WER ≠ user WER.** FD-Bench vs AA-WER.
2. **Noise vs Filter.** Dirty channel (Speech) vs “not to you” (Interaction).
3. **Optional judges.** v1.5 prosody is skippable. Do not mix judged and unjudged boards.
4. **Product MOS** (Seed, Grok human pref) has no public items.

## Still missing as a public duplex Speech row

- Echo / channel bleed as a first-class set.
- No-response rate and mid-stream dropout (Stability) as a shared protocol.
- A standalone intelligibility set for **model** speech under overlap, not just FD-Bench WER.
- ZH model-speech WER.

See [Metric notes](../README.md#metric-notes) §12.
