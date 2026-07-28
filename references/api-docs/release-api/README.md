# Qoder Cloud Agents 三层 API — 目录结构（占位）

> 本目录依据 [`Qoder-Cloud-Agents-三层API目录.md`](../Qoder-Cloud-Agents-三层API目录.md) 的**一级目录**生成，
> 用于分工填写各层 API 文档内容。每个子目录下的 `README.md` 为占位说明，待对应同学补充。

## 一级目录一览

| 序号 | 目录 | 说明 | Base URL |
|---|---|---|---|
| 01 | [使用指引](./01-使用指引/) | 两种 Mode 的定位、适用场景与选型指引 | — |
| 02 | [通用约定](./02-通用约定/) | 鉴权、错误参考、通用数据结构 | — |
| 03 | [Forward层](./03-Forward层/) | 面向业务集成 / 被嵌入 | `https://api.qoder.com/api/v1/forward` |
| 04 | [Managed层](./04-Managed层/) | 面向 Agent 开发者 / 编排者 | `https://api.qoder.com/api/v1/cloud` |
| 05 | [Resources层](./05-Resources层/) | 面向资产 / 平台管理员 | `https://api.qoder.com/api/v1/cloud` |

## 端点总数（来源文档）

| 层 | 资源族数 | 端点数 |
|---|:---:|:---:|
| 🟢 Forward | 6 | 47 |
| 🟡 Managed | 4 | 43 |
| 🔵 Resources | 6 | 35 |
| **合计** | **16** | **125** |

## 填写说明

- 请在对应层的目录内补充各资源族的详细 API 文档。
- 具体端点清单见根文档 [`Qoder-Cloud-Agents-三层API目录.md`](../Qoder-Cloud-Agents-三层API目录.md)。
