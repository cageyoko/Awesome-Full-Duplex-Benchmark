# 语音与稳健

**[目录](README.zh-CN.md) · [English](speech.md)**

这一类打的是 **音频能不能用**。论文覆盖薄，产品报告里仍应占一格。它 **不是第四张雷达** — 条目在 [相邻](../README.zh-CN.md#相邻不上这三张图)。

它不是 [交互](interaction.zh-CN.md)（该不该说），也不是 [时序](timing.zh-CN.md)（何时说）。停得及时的模型仍可能听不清，或说到一半掉线。

## 小类

| 小类 | 在问什么 | 全双工主表 | 容易混成 |
|:--|:--|:--|:--|
| **Intelligibility** | 人 / ASR 能不能听清 **模型** 语音 | FD-Bench 对模型音频的 WER | [AA-WER](https://artificialanalysis.ai/articles/aa-wer-v2) 打的是 **用户/ASR**（`VoxPopuli-Cleaned-AA`、`Earnings22-Cleaned-AA`、未公开的 AgentTalk） |
| **Prosody** | 重叠之后音量、语速、切停像不像人 | FDB v1.5 可选韵律 judge | VocalBench / Grok 对人偏好（口音、发音）— 相邻或厂商 MOS |
| **Noise** | 背景音、回声、串音 | SID 噪声/静音 APT 与 FIR；FD-Bench NIRate | Filter（[交互](interaction.zh-CN.md)）问「该不该答」，Noise 问「通道脏不脏」 |
| **Stability** | 无响应、卡死、播到一半掉线 | 几乎没有论文 bench | τ-Voice 轨迹里会记 no-response，但不是独立 Speech 行 |

Judge / MOS 需要额外凭证。不要把有 judge 的 Speech 行和只跑时序的交互榜混在一起。

## 出现在哪些全双工 bench

| Bench | 协议 | 实际打什么 | 注意 |
|:--|:--|:--|:--|
| **FD-Bench** | 回放 | 模型音频 WER；噪声间隙上的 NIRate | 合成。WER ≠ AA-WER |
| **FDB v1.5** | 回放 | 重叠下可选韵律 | 没有 judge 凭证就跳过；只跑时序仍然有效 |
| **SID-Bench** | Event | 噪声 / 静音上的误打断 | 组件。也是交互 Filter |

厂商 / 第三方、**不成**主行的：Seeduplex 流畅 MOS（更接近交互 / 时序）、Grok 对人盲测 vs OpenAI（发音 / 口音 / 韵律）、VocalBench 声学、URO 的 oral 质量。

## 相邻（音频能用，对象不对）

| Bench | 对象 | 不要算进全双工 Speech |
|:--|:--|:--|
| **AA-WER** | 用户语音 → 文本 | 转写的是主叫，不是模型的嘴 |
| **VocalBench / URO Oral** | 半双工声音质量 | 没有重叠协议 |
| **Big Bench Audio** | 音频 **推理** | [内容](content.zh-CN.md) 相邻，不是可懂度 |

## 协议陷阱

1. **模型 WER ≠ 用户 WER。** FD-Bench vs AA-WER。
2. **Noise vs Filter。** 通道脏（语音）vs「不是对你说的」（交互）。
3. **可选 judge。** v1.5 韵律可以跳过。有 judge / 没 judge 的榜不要混。
4. **产品 MOS**（Seed、Grok 对人偏好）没有公开题目。

## 公开全双工 Speech 仍缺的

- 回声 / 串音作为独立集。
- 无响应率和中途掉线（Stability）的共享协议。
- 针对 **模型** 语音、带重叠的独立可懂度集，而不只是 FD-Bench WER。
- 中文模型语音 WER。

见 [指标注意事项](../README.zh-CN.md#指标注意事项) 第 12 条。
