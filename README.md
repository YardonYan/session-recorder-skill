<div align="center">

# session-recorder-skill

**一个 Agent Skill：把 AI 会话里反复强调的偏好、踩过的坑和可复用经验沉淀成经验账本，下次同类项目直接召回，不用重新说一遍。**

<img src="assets/hero.svg" alt="session-recorder-skill：把会话中的偏好与踩坑沉淀为可召回的经验条目" width="100%">

[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](#许可证)
[![Stars](https://img.shields.io/github/stars/YardonYan/session-recorder-skill?style=social)](https://github.com/YardonYan/session-recorder-skill)
[![平台](https://img.shields.io/badge/平台-任意支持%20Skill%20文件的%20AI%20助手-orange.svg)](#适配平台)
[![依赖](https://img.shields.io/badge/依赖-零外部依赖-brightgreen.svg)](#文件结构)

</div>

---

> 把会话中**下次同类项目大概率还会遇到**的内容留下来：反复强调的口径、审美与排版习惯、被纠正的偏好、通用解法与踩坑判据，按统一四段式写成可召回的经验条目。

An agent Skill that records reusable preferences, pitfalls, and lessons from AI sessions into a consistent four-part ledger, so later sessions can recall what was decided and what was learned without starting over.

## 目录

- [解决什么问题](#解决什么问题)
- [工作方式](#工作方式)
- [核心能力](#核心能力)
- [适配平台](#适配平台)
- [接入与调用](#接入与调用)
- [触发方式](#触发方式)
- [条目格式](#条目格式)
- [记什么 / 不记什么](#记什么--不记什么)
- [文件结构](#文件结构)
- [排错](#排错)
- [许可证](#许可证)

---

<a id="解决什么问题"></a>

## 解决什么问题

用 AI 助手做事时，有三类内容最容易在冷启动后丢掉：

- **反复强调的要求**：这一轮说过的字体、排版、布局、语气，下个会话又变回默认风格。
- **刚踩过的坑**：定位曲折、结论非显而易见，下次换个项目很可能再撞一次。
- **被纠正的偏好**：先前的做法被指出不对，正确口径只留在对话里，没有沉淀下来。

结果是经验散落在聊天记录中，事后翻不出来；就算想记，也常常把一次性操作、临场猜测和噪声一并存进账本。

**session-recorder-skill 解决这两件事**：给出一套清晰的识别清单，判断什么值得留；再用固定的四段式模板和「草稿 → 正式账本」两层落点，让留下来的条目下次能带着症状检索到、照着做。

<a id="工作方式"></a>

## 工作方式

整个沉淀链路分三步，命中候选即记，收尾自查后再归档：

1. **先落草稿**：会话中识别到值得留存的候选，先写进草稿暂存目录，不直接进正式账本，避免半成品混入库。
2. **收尾自查**：会话结束前过一遍本轮对话，判断候选是否满足「下次同类项目大概率再遇到」；依据不足、还在变的留在草稿，下次再判。
3. **移入正式账本**：想清楚、可复用的条目从草稿移入正式账本，供后续会话检索与召回。

<img src="assets/flow-ledger.svg" alt="沉淀链路：会话命中候选 → 草稿暂存 → 收尾自查 → 正式账本召回" width="100%">

> 技能本身是一份规则说明书：被会话加载后，由 AI 按其中规则判断候选、成文、落点。支持钩子（Hook）的助手可在会话收尾自动触发；不支持钩子的助手，靠规则匹配与收尾自查完成。

<a id="核心能力"></a>

## 核心能力

- **六类识别清单**：被纠正的做法、反复强调的要求、审美与习惯、可脱敏的口径约定、通用经验与踩坑判据、明确留存指令。
- **四段式成文**：现象 / 触发条件 / 修法或绕开 / 适用范围，一条一个文件，下次按症状检索。
- **两层落点**：草稿暂存与正式账本平级隔离，半成品不会被归档流程误收。
- **查重优先**：先在现有经验里按关键词检索，命中则补关联，不重复新建。
- **脱敏红线**：客户名、内网地址、价格费率、人名、内部档案名一律不进共享账本，只留方法与判据。
- **轻量无依赖**：核心就是一个 `SKILL.md`，不捆绑脚本、运行时或外部服务。

<a id="适配平台"></a>

## 适配平台

任何会读取 Markdown 指令文件、按规则执行的 AI 助手都可用。常见落点对照：

| 助手 | 全局目录 | 项目内目录 |
| --- | --- | --- |
| Claude Code | `~/.claude/skills` | `.claude/skills` |
| Codex CLI | `~/.codex/skills` | `.codex/skills` |
| CodeBuddy / Qoder / Trae | 对应助手约定的用户技能目录 | 对应项目技能目录 |
| Cursor / 通用 Agent | `~/.cursor/skills` / `~/.agents/skills` | 对应项目 `.cursor` / `.agents` 目录 |
| 其他助手 | 该助手约定的用户技能目录 | 对应项目技能目录 |

技能按「根下一层叶子目录 + `SKILL.md`」扫描，目录名与 `SKILL.md` 内的 `name` 保持一致。

<a id="接入与调用"></a>

## 接入与调用

技能本体是一个 `SKILL.md` 规则文件，不含可执行程序。按你使用的 AI 产品，选下面一种方式接入：

### 方式一：CLI / 桌面 Agent 助手（推荐）

先克隆仓库，再把整个目录放进所用助手的技能目录。

```bash
git clone https://github.com/YardonYan/session-recorder-skill.git
```

**Claude Code**

```bash
cp -r session-recorder-skill ~/.claude/skills/
```

**Codex CLI**

```bash
cp -r session-recorder-skill ~/.codex/skills/
```

**其他 CLI 助手**：把 `session-recorder-skill/` 目录复制到[适配平台](#适配平台)表中对应助手的技能目录即可。

**Windows（PowerShell）**

```powershell
Copy-Item -Recurse session-recorder-skill $env:USERPROFILE\.claude\skills\
```

装完重启会话，让助手重新扫描技能目录。

### 方式二：SDK / 自研 Agent 集成

如果你在自己的 Agent 框架（LangGraph、CrewAI、自研对话循环等）里调用，不需要额外安装包：读取 `SKILL.md` 文本，作为系统规则注入 Agent 上下文即可。

**Python**

```python
from pathlib import Path

# 1. 读取技能规则（SKILL.md 即技能本体）
skill_rules = Path("skills/session-recorder-skill/SKILL.md").read_text(encoding="utf-8")

# 2. 注入系统提示，Agent 即按这套规则识别候选、成文与落点
system_prompt = (
    "你是一名 AI 助手。下面是必须遵循的技能规则，严格按其判断、成文与落点：\n\n"
    f"{skill_rules}"
)
```

**Node.js / TypeScript**

```js
import { readFileSync } from "node:fs";

// 1. 读取技能规则
const skillRules = readFileSync(
  "skills/session-recorder-skill/SKILL.md",
  "utf-8",
);

// 2. 拼进系统提示
const systemPrompt =
  "你是一名 AI 助手。下面是必须遵循的技能规则，严格按其判断、成文与落点：\n\n" +
  skillRules;
```

要点：

- `SKILL.md` 的 frontmatter（`name` / `description` / `triggers`）用于技能路由与触发识别；正文规则用于约束 Agent 行为。
- 框架支持技能目录扫描的，直接把仓库放进对应 `skills/` 目录；不支持的，按上面读取文本注入即可。
- 账本目录（草稿暂存、正式账本）由运行环境按[经验账本目录规范](#经验账本目录规范)选择，技能只规定格式与两级落点，不绑定固定绝对路径。

### 经验账本目录规范

沉淀下来的偏好、踩坑与条目存到哪里，按下面优先级选，技能本身不绑定固定绝对路径：

| 层级 | 优先：助手 / 框架自带记忆目录 | 兜底：通用默认 |
| --- | --- | --- |
| 全局（跨项目偏好、习惯） | 如 Claude Code `~/.claude/projects/<项目>/memory/` | `~/.agents/memories/`（Windows：`%USERPROFILE%\.agents\memories\`） |
| 项目级（本项目踩坑、口径） | 各助手项目内记忆目录 | 项目根 `.agents/memories/` |

目录内部统一两级：`pending/` 草稿暂存 + 正式账本。若运行环境支持自定义记忆目录（如 Claude Code 的 `autoMemoryDirectory`），以其配置为准。

### 方式三：Web 对话 / 通用助手（手动挂载）

在不支持技能目录的网页版助手里，把 `SKILL.md` 全文粘贴进「自定义指令 / 系统规则 / 知识上下文」框即可生效；触发词与识别清单以文件内说明为准。

<a id="触发方式"></a>

## 触发方式

对话中出现下列表达即可触发沉淀判断：

| 中文 | English |
|------|---------|
| 记一下 | note this down |
| 以后都这样 | keep doing it this way |
| 这个偏好要保留 | keep this preference |
| 排版 / 布局 / 字体习惯 | layout / typography / font habit |
| 用户反复强调 | user keeps repeating |
| 沉淀经验 | record this lesson |

<a id="条目格式"></a>

## 条目格式

每条经验一个文件，四段固定顺序，单条 ≤ 1KB：

```markdown
---
session: { platform: <客户端>, sessionId: "<会话ID>" }
skill: "<短标识-kebab-case>"
---

## 现象
<看到的具体问题、报错或偏好场景，一句话讲清，不带客户与内部实体。>

## 触发条件
<什么情况下会出现：场景、前置操作、环境或输入特征。判据写这里，让人能认出同类问题。>

## 修法或绕开
<可照做的处置步骤或偏好口径；偏好类写固定口径（字体、字号、排版、布局、配色、语气）。>

## 适用范围
<哪些项目/场景适用；容易和什么情况混淆，怎么区分。>
```

### 示例条目

```markdown
---
session: { platform: claude-code, sessionId: "demo-2026-12-10" }
skill: "chinese-web-layout"
---

## 现象
中文信息页标题用默认粗黑、正文与按钮间距偏松，整页显得散、层级不清。

## 触发条件
做中文 Web 界面或卡片页，用户多次强调排版整齐、留白克制、按钮与内容对齐。

## 修法或绕开
标题用展示字重而非单纯加大字号；卡片内边距按内容收窄；按钮与内容同基线对齐；先出版式草稿，再细化细节。

## 适用范围
中文网页与卡片类界面；纯数据大屏、沉浸式海报不在此列。
```

文件名用症状标题：`症状标题-YYYY-MM-DD.md`。标题写场景，不写原因——下次是带着症状来找的。

<a id="记什么--不记什么"></a>

## 记什么 / 不记什么

### 记

- 被纠正的口径与正确做法
- 反复强调、跨会话再次出现的要求
- 字体、字号、字重、配色、布局、留白、对齐、信息密度、语气风格等固定偏好
- 可脱敏成通用判据的项目或业务口径
- 非显而易见的解法、根因定位思路
- 用户明确要求留存的内容

### 不记

- 一次性业务操作、单次配置改动，下次不会复现
- 没验证过的猜测、临场发挥的做法
- 现有经验或技能里已经写过的重复内容（先查重）
- 客户名、内网地址、价格费率、收款渠道、人名、内部档案名
- 纯情绪表达、寒暄、与任务无关的题外话

<a id="文件结构"></a>

## 文件结构

```
session-recorder-skill/
├── SKILL.md        # 规则说明、识别清单、四段式模板与红线
├── README.md       # 中文说明（本文件）
├── CONTRIBUTORS    # 署名
├── LICENSE         # MIT 许可证
└── assets/
    ├── hero.svg          # README 顶部横幅插画
    └── flow-ledger.svg   # 沉淀链路流程示意图
```

<a id="排错"></a>

## 排错

### 装好了但对话里没反应

按顺序查三件事：

1. **`SKILL.md` 是否在技能目录根层。** 正确结构是 `<助手技能目录>/session-recorder-skill/SKILL.md`，多套一层目录会扫不到。
2. **重启会话。** 多数助手只在启动时扫描技能目录。
3. **确认目录是该助手真正会扫的落点**，对照[适配平台](#适配平台)表里的路径。

### 半成品被存进了账本

说明草稿层没生效：候选应先写进草稿暂存，收尾自查后再移入正式账本。依据不足、还在变的条目留在草稿，不要提前归档。

### 偏好还是没沉淀下来

触发词要说得明确些，一次点清要留存什么：

```
这条排版偏好记下来，以后做中文页面都按这个口径
```

技能被设计成「先识别、成文、再归档」；如果会话收尾时没有任何草稿或条目产出，说明规则没有真正接管。

### 什么情况下不该用

需要身份验证、支付、后端逻辑的场景不在适用范围——本技能只产出经验条目，不是可运行的应用。

<a id="许可证"></a>

## 许可证

**MIT** —— 自由使用、修改、分发与商用，保留署名与协议声明即可。完整条款见 [LICENSE](LICENSE)。

Copyright 2026 YardonYan
