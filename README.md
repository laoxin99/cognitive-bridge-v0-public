# 元力智脑 / YuanAI

> LLM 打开可能，元力智脑校准方向。

## License

CognitiveBridge-v0's selected public offline demo files are available under the [MIT License](LICENSE). The code, examples, test fixtures, and tests covered by this grant are enumerated in [License Scope](LICENSE-SCOPE.md).

## 30 秒看懂

这是一个固定的离线机制演示：当一条候选路径在反馈中暴露证据缺口时，机制层如何标记原路径偏离，在既定目标和边界内重新选择另一条路径，并再次完成验收。

你会看到一条清晰的结果链：

```text
B 先被选择
→ 反馈指出 workflow_action_mapping 缺失
→ B 被标记为 deviated
→ 重选 C
→ 改道后验收通过
→ replay_verified = True
```

这不是让 AI 自主行动的系统，也不是 AGI 或生产级 AI 安全方案；它只展示一个可运行、可测试、可回放的离线 fixture。

## 先看机制图

![CognitiveBridge-v0 机制流程图](MECHANISM_OVERVIEW.svg)

这张图只解释本仓库已公开的固定离线 fixture，帮助快速理解 B → feedback → C；它不代表真实高权限执行环境。

## 先看什么

如果第一次来到这里，建议按下面顺序查看：

1. [先看视频：AI 为何更危险？](https://youtu.be/4LL3pKtgA4Q) — 用两分钟了解问题背景。
2. [运行离线 demo](#运行) — 复制命令，观察 B → C 的路径改道。
3. [查看最小证据](MINIMUM_EVIDENCE.md) — 对照输入、输出和 replay 结果。
4. [查看公开边界](OPEN_SOURCE_BOUNDARY.md) — 了解本包公开与未公开的内容。
5. [返回元力智脑主页](https://laoxin99.github.io/index-zh.html) — 查看背景、入口和后续研究方向。
6. [提交问题或反馈](../../issues/new) — 请尽量附上复现命令、输出和环境。
7. [查看 ZEV-01 / V1](evolution/ZEV-01_V1/README.md) — 了解公开的第一阶段研究问题与边界。
8. [查看 ZEV-02 / V2](evolution/ZEV-02_V2/README.md) — 了解第二阶段关于内部状态进入反应条件的研究问题与边界。

<a id="latest-research-news"></a>

## Latest Research Progress

**ZhiNao L5 · Online learning experiment**

This is the most valuable positive experimental result in ZhiNao’s development so far. We have obtained evidence that autonomous learning can change actual behavior and improve survival performance. The next step is to confirm the stability of these gains, then move on to experiments on autonomous structural evolution.

The result comes from a simulation experiment. The preregistered joint criterion for intelligence growth was not met.

## Published research stages

[Read the published evolution review and reading map](evolution/PUBLISHED_EVOLUTION_REVIEW.md).

Read in order: [V1](evolution/ZEV-01_V1/README.md) → [V2](evolution/ZEV-02_V2/README.md) → [V11](evolution/ZEV-11_V11/README.md) → [V12](evolution/ZEV-12_V12/README.md) → [V13](evolution/ZEV-13_V13/README.md).

| Stage | Question and evidence boundary |
|---|---|
| V1–V2 | E1 / historical reconstruction; not independently validated experimental releases. |
| [V11](evolution/ZEV-11_V11/README.md) | E2 / basic adaptation in a bounded Markov environment; no significant additional advantage from experience reuse in the report. |
| [V12](evolution/ZEV-12_V12/README.md) | E2 / weak positive signal under non-Markov conditions; insufficient for strategy dominance. |
| [V13](evolution/ZEV-13_V13/README.md) | E2 / reported advantage at about 20 steps; the 25-step window did not meet the criterion in the same bounded experiment. |

V3–V10 were skipped in this publication sequence by the owner. Their absence does not establish completion or independent validation. Each linked stage states its own limits.

## 视频入口

两分钟英文介绍： [Why Is AI Becoming More Dangerous — and Why Intelligence May Begin Before Language?](https://youtu.be/4LL3pKtgA4Q)

## 用一个场景理解

可以把它想成一个需要经过检查的工作流：系统先选择 B，随后发现 B 缺少必要的动作映射。反馈不会被当作一句普通提示，而会让 B 进入偏离状态；机制随后在边界内重新选择 C，并再次验收。

这个场景只用于帮助理解固定演示，不代表接入真实高权限执行环境。

## CognitiveBridge-v0 做什么

CognitiveBridge-v0 是一个离线机制演示：外部模型或思想流只提供结构化候选，机制层负责边界检查、选择、反馈改道、低权限承接和回放校验。

```text
候选生成
→ 边界检查
→ 初始选择 B
→ 反馈暴露证据缺口
→ B 标记为偏离
→ 重选 C
→ 再次验收通过
→ 记录与 replay 校验
```

机器可核验的核心结果：

```text
selected_path = B
feedback = workflow_action_mapping_missing
path_status_B = deviated
revision_type = reselection
selected_path = C
validation_after_revision = passed
replay_verified = True
```

## 已验证范围

```text
离线 fixture 可运行
候选与边界检查
低权限 sink
反馈驱动的路径改道
改道后再次验收
JSONL 事件记录
确定性 replay hash 校验
```

## 运行

先运行最小演示：

```powershell
python examples/run_path_revision_demo.py
```

预期会看到与下列证明链相对应的结果：

```text
selected_path = B
feedback = workflow_action_mapping_missing
path_status_B = deviated
revision_type = reselection
selected_path = C
validation_after_revision = passed
replay_verified = True
```

完整检查命令：

```powershell
python -m pytest tests -q -p no:cacheprovider
python -m compileall cognitive_bridge_v0
```

## 当前明确不声称

```text
不接入真实 LLM provider
不调用网络或 API key
不导入 V14 主链
不修改 ReactionCore
不写入 SystemState
不执行外部动作
不自主设定最终目标
不代表 AGI 已实现
不代表生产级 AI 安全方案
```

## 公开研究位置

这不是把智脑包装成已经完成的 AGI，而是先公开一个可以运行、测试和复核的机制原型。长期研究方向是：在既定目标、边界和反馈中，把方向判断、路径修正与受控执行转化为可检查的工程结构。

