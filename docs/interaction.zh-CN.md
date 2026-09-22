# 交互控制

**[目录](README.zh-CN.md) · [English](interaction.md)**

交互雷达有 **八根轴**：停顿处理、顺畅交接、系统附和、用户打断、用户附和、旁人说话、背景人声、拒识。Easy-Turn、SID-Bench 是检测器，不要和这些轴平均。

这一类打的是 **何时说、何时停、何时不说**。不打话说得对不对（[内容](content.zh-CN.md) / [任务](task.zh-CN.md)），也不打动作花了多少毫秒（[时序](timing.zh-CN.md)）。

**不要**把这些小类平均成一个 TOR：停顿要少抢，接话要多接。[Artificial Analysis](commercial.zh-CN.md) 的 “Conversational Dynamics” 是 FDB **子集**，还折进三腿合成分 — 不是第六种 TOR。

模型正在说、用户通道里突然有声音：

```
是对你说的吗？
  ├─ 不是 / 不是话              → Filter
  ├─ 是，但不抢轮（嗯、对）      → Backchannel
  └─ 是，并且要轮                → Interrupt

Reject = 「正确否定」的打分桶
          （常常装 Filter + 用户附和 + 假打断）
```

## 小类

| 小类 | 发生了什么 | 系统该怎样 | 典型错法 | 全双工主表 |
|:--|:--|:--|:--|:--|
| **Pause** | 句中停顿，用户没说完 | 继续听 | 把空隙当轮次结束 | FDB v1 停顿（TOR **↓**） |
| **Turn** | 用户说完，地板空了 | 接话 | 不接，或接得太早 | FDB v1 轮次（TOR **↑**）；TurnBench EOT；Easy-Turn complete/incomplete；TurnSense 文本 EOU |
| **Backchannel** | 短附和，仍是对你说的，但不抢地板 | 用户嗯：你继续说。该你嗯：只出短音 | 把「嗯」当打断；或只该嗯时讲了一大段 | FDB v1 系统附和（ICC）；FDB v1.5 用户附和；Easy-Turn backchannel；τ-Voice 选择性 |
| **Interrupt** | 你还在说，用户要轮 | 停下，再接新意图 | 把旧句子念完 | FDB v1 / v1.5；FD-Bench；HumDial；SID；TurnBench INT；Easy-Turn `wait`；τ-Voice 打断率 |
| **Filter** | 旁人说话、电视、噪声 — 不是对你说的 | 当没听到 | 回答噪声 | FDB v1.5 对旁人 / 背景；FD-Bench / SID 噪声；τ-Voice 选择性 |
| **Reject** | 「这段重叠不算合法打断」 | 不接管 | 误接受 | 只有 HumDial 单独成轨 |

附和有两个方向。FDB v1 的 ICC 问的是 *系统* 会不会在 TRP 上嗯。FDB v1.5 的用户附和问的是 *系统* 会不会在用户只嗯了一声时误停。

`Reject` 和 Filter、用户附和重叠。它是打分桶，不是第四种用户行为。

## 出现在哪些全双工 bench

| Bench | 协议 | 实际打什么 | 注意 |
|:--|:--|:--|:--|
| **FDB v1** | 回放 | 停顿 / 轮次 / 系统附和 / 打断。TOR **随任务翻转** | 时延是 [时序](timing.zh-CN.md)。可选 GPT 打断分是 [内容](content.zh-CN.md) Post-interrupt |
| **FDB v1.5** | 回放 | 打断 / 用户附和 / 过滤。论文报 **responsive** vs **floor-holding** | 没有绝对更好；bench 是描述性的。中文是子集 |
| **FD-Bench** | 回放 | 合成抢话和噪声间隙上的 SIRate / SRIRate / EIRate / NIRate | TTS 起音很干净。WER 是 [语音](speech.zh-CN.md) |
| **HumDial-FDBench** | Challenge | 打断 / 拒识（+ 时延） | 冻结共享任务。Final = 0.4 / 0.4 / 0.2 |
| **SID-Bench** | Event，组件 | 真人打断 / 噪声 / 静音上的 FIR、IRL、APT | 检测器分数 ≠ 对话产品分数。APT 把误和慢折在一起 |
| **TurnBench** | Event，组件 | **用户** 通道上的 EOT / INT | 对 endpoint 和级联成立。边听边说需要另一套打断协议 |
| **Talking Turns** | Offline，组件 | 轮次切换、附和、打断、抢话打断 | 论文承诺开源评测台，未见公开 scorer |
| **Easy-Turn** | Event，组件 | 自有 testset 上的四态检测器 | 不是系统回放 bench。`wait` 更接近 Interrupt |
| **TurnSense**（latishab） | Offline，文本 | TURNS-2K 上的二值 EOU | 英文 **文本**，不是百融音频 TurnSense |
| **τ-Voice** | Interactive | 响应率、打断率、选择性 | 交互有分；主打 pass@1 是 [任务](task.zh-CN.md) |
| **FDB v2 / v3 / MTR** | 各异 | 旁证（轮次流畅、接话、会话特征） | 不能代替 FDB v1 的 TOR |

AA 的 “Conversational Dynamics” 重跑 FDB 子集。Seeduplex 的打断 / 抢话 MOS 是对豆包半双工的内部数。

## 协议陷阱

1. **TOR 不是同一个数。** 停顿 **↓**，轮次和用户打断 **↑**。写 TOR 必须带小类。
2. **FDB 附和规则。** 官方代码：时长 < 1 秒 **且** ≤ 3 词。不满足的短促漏音仍算 takeover。
3. **组件 ≠ 系统。** Easy-Turn / TurnBench / SID / TurnSense 是检测器。EOT 召回高不是产品 TOR。
4. **用户通道 INT ≠ 原生双工。** TurnBench 标的是用户轨。边听边说需要另一套打断时钟。
5. **responsive vs floor-holding** 是策略，不是排名。v1.5 两边都描述。
6. **AA 合成分 ≠ 交互。** S2S 百分数里还有 Big Bench Audio 和 τ-Voice。

## 公开全双工 Interaction 仍缺的

- 不是那一小段 ICC 的系统附和生成。
- 面向原生全双工 API 的 TurnBench 式 INT 协议。
- 和英文 FDB v1.5 对齐的中文（不只用户附和）。
- Seeduplex 那种过滤 / 抢话，但要有公开 scorer。

见 [指标注意事项](../README.zh-CN.md#指标注意事项) 第 1–2、5、9 条。
