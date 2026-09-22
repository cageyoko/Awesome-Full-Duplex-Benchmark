# 时序

**[目录](README.zh-CN.md) · [English](timing.md)**

速度雷达有 **六根轴**：交接延迟、停止延迟、恢复延迟、语义打断延迟、首音、节奏。语义打断延迟来自 SID-Bench 的 IRL，不是 FDB 自己的 takeover 时延。

这一类打的是 **快慢和节奏**。一个系统可以很快，同时很爱在停顿上误抢。时序不能代替 [交互](interaction.zh-CN.md)。

```
用户还在说 | 用户停 | 你开口 | 你在说 | 用户抢话 | 你停
           |← 接话 / 首音 →|        |← 停话时延 →|
```

## 小类

| 小类 | 起点 | 终点 | 在问什么 | 全双工主表 |
|:--|:--|:--|:--|:--|
| **Response latency** | 用户该交轮了 | 你开口 | 该接的时候慢不慢 | FDB v1 takeover 时延；FDB v1.5 / FD-Bench 响应；HumDial delay（Final 的 0.2）；τ-Voice；FDB v3 首词 / 任务完成 |
| **Stop latency** | 用户开始抢话 | 你静音 | 被打断后多久把音停掉 | FDB v1.5 stop；FD-Bench FSED / EIT；SID IRL |
| **First audio** | 系统可以开始生成 | 第一帧可听 / 首包 | 链路时延（VAD → 模型 → TTS → 网络） | 几乎没有论文 bench。FDB v3 首词 / 调工具时延；产品 TTFB；AA / Coval TTFA；Qwen 首包 234 ms |
| **Tempo** | 任务规定的时间结构 | 有没有踩上 | 语速、限时、故意叠说 / 同步 | 只有 **Game-Time** |

**接话** vs **首音**：接话是对话时钟（用户 EOT → 开口）。首音是系统时钟（请求 → 第一帧 PCM）。交互 TOR 好看时，听感慢往往是首音。

SID 的 **APT** 把误打断和慢打断折在一起 — 一半交互、一半时序。不要当纯时延报。

## 出现在哪些全双工 bench

| Bench | 协议 | 实际打什么 | 注意 |
|:--|:--|:--|:--|
| **Game-Time** | Interactive | 时限 / 语速 / 同步下的指令遵循 | 是 Tempo，不是 Content Instruction。合成游戏 |
| **FDB v1** | 回放 | takeover 时延，通常 **只在 takeover 样本上** | 没开口的不算。和「全部样本平均」不是同一个数 |
| **FDB v1.5** | 回放 | 重叠下的停止 / 响应 | 中文子集。可选韵律是 [语音](speech.zh-CN.md) |
| **FD-Bench** | 回放 | IRD、FSED、ERT、EIT | 合成抢话，起音利落 |
| **SID-Bench** | Event | IRL（停话）；APT 混了对错 | 组件 |
| **HumDial** | Challenge | 时延分，Final 的 0.2 | 冻结协议 |
| **FDB v3** | 回放 | 首词、调工具、任务完成时延 | 和 [任务](task.zh-CN.md) Pass@1 写在一起 |
| **τ-Voice** | Interactive | Clean vs Realistic 下的语音交互时延 | 主打数仍是 pass@1 |

厂商 / 第三方时钟、**不成**论文主行的：[AA](https://artificialanalysis.ai/speech-to-speech) TTFA、[Coval](https://benchmarks.coval.ai/models/gemini-live) V2V、OpenAI / Grok / Qwen 的首包宣称。对比 API 时要报；不要塞进 FDB 时延表。

## 协议陷阱

1. **分母不一样。** 只算 takeover vs 全部样本，是两个数。
2. **接话 ≠ 首音 ≠ 停话。** 三座钟。不写小类的 “latency” 不能比。
3. **产品 VAD 是系统的一部分。** 把每家 `silence_duration_ms` 拧成一样是另一个产品。
4. **AA / Coval 的 TTFA 是 First audio**，不是 FDB 的 takeover 时延。
5. **不要**把时序和交互合成一个「latency 总分」（SID 的 APT 就是反面教材）。

## 公开全双工 Timing 仍缺的

- 首音作为论文主 bench（不要只报博客 TTFA）。
- 商业 API 上、共享打断时钟的停话时延。
- 不是 Game-Time 合成游戏的 Tempo 集。
- 中文节奏 / 首音。

见 [指标注意事项](../README.zh-CN.md#指标注意事项) 第 4、11 条。
