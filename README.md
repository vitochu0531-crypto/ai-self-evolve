# Agent Active Learning · 智能体主动学习

> 让你的 AI 助手遇到不会的事时，不用你教——先翻自己的方法库，没有就去外部现学，
> 讲清理由经你确认后试用，验收满意的方法记下来，用多了自动长成新技能。越用越聪明。

**English summary:** Agent Active Learning is a platform-agnostic ruleset that teaches any AI
assistant to self-improve: when stuck, it first checks its own memory of proven methods, then
searches external sources (official docs / GitHub first, with secrets and personal data stripped),
recommends a solution with reasons and limits, tries it only after your confirmation, and records
what worked — with usage/improvement counters. A method used 5+ times and improved 2+ times gets
proposed (once) for promotion into a standalone skill or rules module. Works with Muse,
Claude Code, ChatGPT / Codex, Cursor, Gemini CLI, Windsurf, Cline, Aider, and plain chatbots.

---

## 这是什么

大多数 AI 助手「卡住就放弃」：要么降低标准凑合交付，要么直接说做不到，要么把问题抛回给你。
本项目给助手装上一套**主动学习循环（active learning loop）**，把每一次卡壳都变成一次进化：

```mermaid
flowchart TD
    A[任务卡住 / 结果不符 / 准备降标准、说做不到、请用户付费或补充信息] --> B{先翻方法库<br/>memory / methods.md}
    B -->|有已确认、仍适用的方法| C[直接复用<br/>使用次数 +1]
    B -->|没有| D[外部搜索<br/>官方文档 / GitHub 优先<br/>搜索前先脱敏]
    D --> E[推荐方案<br/>讲清理由与限制：<br/>来源 / 适用性 / 许可 / 权限 / 费用]
    E --> F{用户确认?}
    F -->|拒绝 / 试用失败| G[有合格备选就确认后再试<br/>用户说暂缓或停止就停]
    F -->|确认| H[试用并验收]
    H -->|用户满意| I[沉淀记账<br/>写入方法库<br/>使用次数 / 改进次数 / 日期]
    I --> J{用满 5 次<br/>且改进 ≥ 2 次?}
    J -->|是，且未提议过| K[提议一次：升级为<br/>独立 skill / 规则模块]
    K -->|用户批准| L[建成 skill<br/>原条目替换为一行索引]
    J -->|否| A
    C --> A
```

ASCII 版（不支持 Mermaid 的平台）：

```
卡住 ──▶ 查方法库 ──命中──▶ 复用（计数+1）──────────────┐
            │未命中                                      │
            ▼                                            │
        外部搜索（脱敏）──▶ 推荐（理由+限制）──▶ 用户确认 │
                                      │拒绝/失败         │
                                      ▼                  │
                              备选再试 / 暂缓停止         │
                                      │确认              │
                                      ▼                  │
                              试用验收 ──满意──▶ 沉淀记账┘
                                                    │
                                        用满5次+改进2次 ──▶ 提议升级为 skill（只提议一次）
```

## 核心机制（一分钟版）

1. **先查记忆，再去搜。** 卡壳先翻方法库里用户已确认、用着满意的方法，能复用就复用。
2. **没招再现学。** 外部搜索以官方文档、GitHub 项目与 Issues 为优先；搜索前去掉密钥、令牌、
   个人信息和内部路径，报错只用可公开的错误码或脱敏片段。
3. **推荐要讲清。** 来源、适用性、许可、所需权限、费用，一项不落；搜到一个可靠方案即可
   推荐，需要比较时再找备选，不为凑数多搜。
4. **确认后才动手。** 新方案涉及新用途、新增权限或新增费用，必须用户点头。拒绝或试用失败，
   有合格备选就确认后再试；用户说暂缓/停止就停。
5. **满意才沉淀。** 用户验收满意的方法才写进方法库，并记账：使用次数、改进次数、日期。
6. **用多了长技能。** 同一方法使用 ≥5 次、改进 ≥2 次且尚未提议过时，主动提议一次升级为
   独立 skill / 规则模块；批准后原条目替换为一行索引，索引失效时本次跳过、继续找其他方法。
7. **不重开流程。** 同一问题已有主动学习流程在走时，从当前步骤继续，不从头再来。

完整规则见 [`RULES.md`](RULES.md)；支持 skill 的平台可直接用 [`SKILL.md`](SKILL.md)。

## 快速开始

### 方式一：把链接发给你的 AI，让它自己装（推荐）

把本仓库链接发给你的助手，并附一句话：

> 请按这个仓库的 README 安装主动学习规则：把 `templates/AGENTS-snippet.md` 的内容加进你的
> 全局规则文件，把 `templates/methods.md` 复制为你的方法库，并告诉我你装在了哪里。

### 方式二：手动三步

1. 把 [`templates/AGENTS-snippet.md`](templates/AGENTS-snippet.md) 的内容粘贴进你平台的
   规则文件（见下表），或把 [`RULES.md`](RULES.md) 全文粘贴进 system prompt。
2. 把 [`templates/methods.md`](templates/methods.md) 复制到助手能读写的位置，作为方法库。
3. 下次助手卡住时，观察它是否先查方法库、再去搜索、推荐时讲清理由与限制——
   如果没有，提醒它一句「按主动学习规则走」。

## 各平台安装对照表

> 下表为常见位置，**以各平台官方文档为准**；版本更新可能改变路径。细节与降级方案见
> [`docs/platforms.md`](docs/platforms.md)。

| 平台 | 规则文件（贴 snippet 或 RULES.md） | 方法库位置 |
| --- | --- | --- |
| Muse | `AGENTS.md`（全局或项目根目录） | `memory/methods.md` 或项目内 `methods.md` |
| Claude Code | `CLAUDE.md`（项目根目录或 `~/.claude/CLAUDE.md`）；skill 放 `.claude/skills/` | 项目内 `methods.md` |
| ChatGPT / Codex | `AGENTS.md`（Codex）；ChatGPT 自定义指令 / 项目指令 | 项目文件或对话内贴回 |
| Cursor | `.cursor/rules/*.mdc`（或旧版 `.muserules`） | 项目内 `methods.md` |
| Gemini CLI | `GEMINI.md` | 项目内 `methods.md` |
| Windsurf | `.windsurfrules`（或 `.windsurf/rules/`） | 项目内 `methods.md` |
| Cline | `.muserules`（文件或目录） | 项目内 `methods.md` |
| Aider | `CONVENTIONS.md`（用 `--read` 加载） | 项目内 `methods.md` |
| 通用聊天机器人 | system prompt / 自定义指令 | 对话开始时贴回方法库（见降级方案） |

## 目录结构

```
ai-self-evolve/
├── README.md                    # 本文件
├── RULES.md                     # 平台无关核心规则（可直接粘贴）
├── SKILL.md                     # skill 版（带 frontmatter）
├── LICENSE                      # MIT
├── templates/
│   ├── AGENTS-snippet.md        # 精简路由规则片段
│   └── methods.md               # 方法库模板
└── docs/
    └── platforms.md             # 各平台接入细节与降级方案
```

## 边界

- 登录、授权、付款等必须用户本人处理的事项，不在主动学习范围内：助手应说明所需操作，
  请用户本人处理，而不是自己想办法绕过。
- 搜索与推荐不等于授权：任何新用途、新权限、新费用，都要用户确认后才能执行。
- 方法库只记「怎么做」，不记密钥、令牌和个人信息。

## 致谢与 License

本项目的思路源自开源项目
[shuo4476-ship-it/muse-active-learning](https://github.com/shuo4476-ship-it/muse-active-learning)
（MIT License），该项目又致谢了 @HoneyBiu 的文章《让 Muse 学会主动性学习》。
本仓库在此基础上把规则抽象为平台无关版本，适用于各类 AI 助手。

License：[MIT](LICENSE)，版权人 Vito Chu (vitochu0531-crypto)。
