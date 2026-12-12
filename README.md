# Hi, I'm LanYangYangCN 👋

做 **MCP 生态**、**上下文工程** 和 **LLM 评测门禁** 方向的开源小工具。

这里的每个项目都遵循同一套规矩：**零运行时依赖**（只用 Node.js 内置模块）、MIT 协议、离线可跑 —— clone 下来直接 `npm test` 就能跑，不需要联网、不需要装任何三方包。

## 工具箱

| 项目 | 一句话 |
| --- | --- |
| [ctxguard](https://github.com/LanYangYangCN/ctxguard) | MCP 上下文防火墙：在协议层拦截工具输出，按内容类型智能压缩 + 全文可检索索引 + 按需回源，零 Agent 插件接入 |
| [callguard](https://github.com/LanYangYangCN/callguard) | MCP 工具调用策略网关：在 JSON-RPC 边界做准入控制、密钥脱敏与注入防护、预算限制与可重放审计 |
| [mcpimpact](https://github.com/LanYangYangCN/mcpimpact) | MCP 消费侧影响分析器：算出「server 升版后我实际用到的哪些调用会坏、坏在哪、怎么改」，并用多方签名审批账本做 CI 门禁 |
| [ctxretain](https://github.com/LanYangYangCN/ctxretain) | 上下文压缩保真度契约审计器：算出「这次压缩丢了什么、能不能救回来、是哪一次丢的、到底省没省钱」 |
| [ctxproof](https://github.com/LanYangYangCN/ctxproof) | 上下文压缩保真度审计器：回答「这次压缩丢了什么、丢了会不会坏、怎么用最小代价补回来」 |
| [quorum](https://github.com/LanYangYangCN/quorum) | 多投票者共识仲裁器：算出「多数票是不是被同源投票者堆出来的幻觉」 |
| [promptregress](https://github.com/LanYangYangCN/promptregress) | 提示词回归测试门禁：统计显著才判退化；退化之后还判定「这是谁的锅」（环境漂移 / 提示词改动 / 证据不足） |
| [replayguard](https://github.com/LanYangYangCN/replayguard) | 智能体轨迹回放保真性门禁：证明这次回放真的复现了原始运行，而不是编了一个故事 |

### Agentic RL 方向（2026-12-12 新增）

| 项目 | 一句话 |
| --- | --- |
| [labelbudget](https://github.com/LanYangYangCN/labelbudget) | 有限标注预算下的选点与停手：算清「还能标多少、标哪几条、什么时候该停」 |
| [envelope](https://github.com/LanYangYangCN/envelope) | 同一指令多次采样的行为漂移包络：量出模型在哪些维度上不稳定 |
| [vacuous](https://github.com/LanYangYangCN/vacuous) | 约束审计：哪条规则从来没起过作用，以及删了门禁到底会不会松 |
| [quotasched](https://github.com/LanYangYangCN/quotasched) | 容量可行性诊断：排不下时卡在哪几条任务，给出证明而不只是结论 |

## 早期项目

- [AIAgentTree](https://github.com/LanYangYangCN/AIAgentTree) —— 基于 Python 制作的智能体「树」
- [TRAE-](https://github.com/LanYangYangCN/TRAE-) —— 为每个人带来免费的多智能体团队

## 共同的设计纪律

1. **零运行时依赖**：只用 Node.js 内置模块，MIT 协议，离线可跑。
2. **诚实声明优先于好看**：没有金标就不判定「谁对谁错」；不可识别的边界写进产品，而不是注释。
3. **记录缺失 ≠ 事件没发生**：运行失败一律弃权，不当成负票计入统计。
4. **统计结论必须自审**：带随机性的结论配多种子复跑，「没测过」和「测过且稳定」严格分开。

欢迎提 issue 或直接开 PR。
