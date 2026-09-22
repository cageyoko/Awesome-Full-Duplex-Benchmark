# Contributing

**English | [中文](CONTRIBUTING.zh-CN.md)**

This list is for **evaluation**. Model papers that merely report TOR belong on [Awesome-Full-Duplex-SDM](https://github.com/Ruiqi-Yan/Awesome-Full-Duplex-SDM).

Sections follow the three radars:

1. Interaction (when to speak)
2. Speed (how fast)
3. Intelligence (right words, job done)

Ask first: which **axis** of which radar does this data feed? The same audio may appear under interaction and speed. Half-duplex QA and intelligibility go under **Adjacent**.

## Add or fix an entry

1. PRs must update both `README.md` and `README.zh-CN.md`. If you change an axis definition, update `docs/` too.
2. Mark interaction / speed / intelligence in the **dataset map**. The public protocol (FDB / Easy-Turn / SID / τ, …) is a column, not a chapter.
3. Fill Open / language. Do not write ZH without a released Chinese split.
4. Headline metrics must name the axis. If TOR flips by axis, say so. Airline / retail / telecom live under job done — they are not three intelligence radars.
5. Update the dataset map on both sides.

## What we will not merge

- A new chapter by GitHub repo (repos are how you run; radars are how you group).
- A scalar that averages the three radars.
- Training corpora or unreproducible blog scores.
