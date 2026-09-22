# 任务与工具

**[目录](README.zh-CN.md) · [English](task.md)**

智力雷达按 **能力** 切。任务这一半是 **办成事** 和 **不流畅**。内容那一半见 [content](content.zh-CN.md)。

这一类打的是 **用户还在说话时把事办成** — 工具、参数、多步调用、不流畅。纯闲聊应标 **N/A**，不要打 0。

[内容](content.zh-CN.md) 的 Instruction 问「还在不在办这件事」。Task 问「API / 数据库 / 政策这一步有没有做对」。工具 bench 上的 [交互](interaction.zh-CN.md) 接话率只是旁证，不是 Task 分。

## 小类

| 小类 | 在问什么 | 典型错法 | 全双工主表 |
|:--|:--|:--|:--|
| **Tool select** | 调对了哪个函数 / API | 看起来像、其实调错 | FDB v3 Tool F1；τ-Voice（折在 pass@1 里） |
| **Args** | 从语音里填对槽位 | ASR 一糊就丢日期、换城市 | FDB v3 参数准确率；τ-Voice 数据库状态 |
| **Chain** | 多步调用还能对上 | 第一步对，第二步用了过期 id | FDB v3 Pass@1；τ-Voice 对文本 τ²-bench |
| **Disfluency** | 填充词、停顿、犹豫、假开始、**自我修正**下仍然对 | 把改口当成第二个意图 | FDB v3 真人不流畅；τ-Voice 语音模拟 |

**用户改口 ≠ 自我修正。** 「9 点 → 10 点」是 [内容](content.zh-CN.md) 的 Correction。「我想— 不对，我要蓝色那件」（同一意图重来）是 Task Disfluency。

## 出现在哪些全双工 bench

| Bench | 协议 | 实际打什么 | 注意 |
|:--|:--|:--|:--|
| **FDB v3** | 回放，**真人** disfluency | Tool F1、参数、Pass@1；也报接话 / 打断 / 填充词 / 时延 | 四个领域：出行、金融、住房、电商。自我修正 + 多步链最容易挂。论文里住房最难 |
| **τ-Voice** | 现场用户模拟 | 相对 **同一套** 文本 τ²-bench 工具 / 政策 / 数据库的 pass@1（278 道零售 / 航司 / 电信） | Clean vs Realistic（噪声 / 口音 / 轮次）。打断率 / 选择性 → 交互；时延 → 时序 |

[AA Agentic Performance](https://artificialanalysis.ai/speech-to-speech) **就是** τ-Voice。合成分里还有 BBA 和 FDB 子集 — 三腿要拆开。

Gemini 的 **ComplexFuncBench Audio** 闭源。公开的 [ComplexFuncBench](https://github.com/zai-org/ComplexFuncBench) 是文本。

## 相邻（会调工具，不考地板）

| Bench | 为什么是相邻 |
|:--|:-|
| **VoiceAgentBench** | 语音选工具 / 填参 / 多步 / 安全；TTS；不打抢话 |
| **AudioCRAG** | 语音 RAG（网页 / 知识图谱）。Stream RAG 论文；Human 集当时说会放 |
| 文本 **τ-bench / τ²-bench / BFCL** | 同一套题，没有音频。当作 τ-Voice 旁边的文本天花板，不要当成双工行 |

OpenAI Cookbook 的 **RUN** 是 τ-Voice 的近亲（全双工模拟主叫 + 工具）。不是放出的共享集。

## 协议陷阱

1. **回放真人 ≠ 现场模拟。** FDB v3 改不了下一轮用户事件。τ-Voice 能改，而且用户是 TTS + 噪声，不是冻结的真人。
2. **pass@1 vs Tool F1。** τ-Voice / τ²-bench 对最终库状态（+ 口头确认）。FDB v3 还报每次调用的 Tool F1 / 参数。不要平均。
3. **τ-Voice 的 Clean vs Realistic** 是条件，不是小类。
4. **纯闲聊标 N/A**，不要打 0。
5. **AA S2S 百分数不是 Task。** 只有 Agentic 那一腿是。

## 公开全双工 Task 仍缺的

- 带重叠的中文接地工具 bench。
- 开放的音频 ComplexFuncBench（Gemini 那个数复跑不了）。
- 用户改口之后既打 Content 又打 Task、还不把两个数搅在一起。

见 [指标注意事项](../README.zh-CN.md#指标注意事项) 第 8、10 条和 [商业 API 主打评测](commercial.zh-CN.md)。
