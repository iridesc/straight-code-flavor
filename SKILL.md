---
name: straight-code-flavor
description: 维护和应用「直白代码味觉」原则库，包含三个模式：审计、采集、归并。每当用户要求对代码做风格审查 / code review / 按项目准则调整代码 / 清理极简或异常处理问题（审计）；要求把本次会话中人工改动的代码经验总结成原则、记录 review 意见、采集到 staging 目录（采集）；要求整理合并 staging 文档、去重对照主原则、把多条原则升级进 flavor.md（归并）时，主动使用本 skill。用户提到 flavor、代码味觉、极简、确定性、显式异常、原则沉淀、原则归并、staging 文档整理等关键词时也适用，即使用户没有明确说“使用 skill”。
---

# Straight Code Flavor

本 skill 管理一套「直白代码味觉」原则库：`flavor.md` 是主原则（Single Source of Truth），`staging/` 存放从实际会话中采集的原始原则稿。三个模式职责互不重叠：

| 模式 | 何时用 | 细则 |
|---|---|---|
| **审计** | 对已有代码 / 改动做风格审查，找出问题并调整 | `references/audit.md` |
| **采集** | 会话中人工调整了代码，把背后的原则记入 `staging/` | `references/capture.md` |
| **归并** | 整理 `staging/` 文档，去重、对照主原则，确认后升级进 `flavor.md` | `references/consolidate.md` |

## 定位与路径约定

- **原则库根目录** = 本 `SKILL.md` 所在目录（skill 若通过软链安装，指向实际仓库根）。
- 主原则：`<根目录>/flavor.md`
- 采集稿：`<根目录>/staging/YYYY-MM-DD-<主题>.md`（`staging/` 已被 gitignore，不提交）
- 进入任一模式前，先读 `flavor.md` 建立基线；采集和归并还必须通读 `staging/` 下全部现有文档，理解已有章节结构。

## 通用约束

- 用简体中文回复；代码示例必须脱敏（不含项目标识、真实客户数据、密钥、内网地址）。
- **判据优先**：每条审计问题、每条采集原则都必须能回答「什么输入 / 什么场景会让它产生作用」。答不上来的不报、不采集。
- **不越权**：
  - 采集模式只写 `staging/`，**不改** `flavor.md`。
  - 归并修改 `flavor.md` 必须逐条得到用户确认，不得擅自合并或提交。
  - 审计默认先输出报告、由用户确认后再改；用户明确要求“直接改”时才动手，且只改问题范围。
- **提交前审计**：任何 git commit / push 之前，按仓库规范检查改动是否含敏感信息（密码、Token、密钥、内网地址、真实客户数据等）。

## 模式路由

1. 用户给出一段代码、diff、PR 或文件，要求 review / 风格调整 / 按原则检查 → **审计**，读 `references/audit.md`。
2. 用户在会话中刚经过人工 review 或代码调整，要求“沉淀/记录/总结原则”，或你识别到本轮有值得保留的调整原则 → **采集**，读 `references/capture.md`。
3. 用户要求整理 `staging/` 里的文档、合并重复、与主原则对照、更新 `flavor.md` → **归并**，读 `references/consolidate.md`。
