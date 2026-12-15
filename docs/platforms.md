# 各平台接入细节（Platforms）

主动学习规则本身与平台无关，差异只在两件事：**规则贴在哪里**、**方法库存哪里**。
下表路径为各平台常见约定，**以各平台官方文档为准**，版本更新可能改变位置与格式。

## 有文件系统的智能体（Agent）

这类平台助手能读写本地文件，方法库可长期沉淀，是完整形态。

| 平台 | 规则位置 | Skill / 模块位置 | 方法库建议位置 |
| --- | --- | --- | --- |
| Muse | 全局或项目根目录 `AGENTS.md` | `skills/` 目录下的 skill 文件夹 | `memory/methods.md` |
| Claude Code | 项目根目录 `CLAUDE.md`，或全局 `~/.claude/CLAUDE.md` | `.claude/skills/<name>/SKILL.md` | 项目根目录 `methods.md` |
| Codex（ChatGPT） | 项目根目录 `AGENTS.md` | 规则模块文件 + 在 `AGENTS.md` 登记路由 | 项目根目录 `methods.md` |
| Cursor | `.cursor/rules/*.mdc`（旧版 `.muserules`） | `.cursor/rules/` 下独立规则文件 | 项目根目录 `methods.md` |
| Gemini CLI | `GEMINI.md`（项目或全局） | 独立规则文件 + 在 `GEMINI.md` 登记路由 | 项目根目录 `methods.md` |
| Windsurf | `.windsurfrules` 或 `.windsurf/rules/` | `.windsurf/rules/` 下独立规则文件 | 项目根目录 `methods.md` |
| Cline | `.muserules`（单文件或目录） | `.muserules/` 目录下独立文件 | 项目根目录 `methods.md` |
| Aider | `CONVENTIONS.md`，启动时 `--read CONVENTIONS.md` | 独立 conventions 文件，按需 `--read` | 项目根目录 `methods.md`，同样 `--read` |

接入步骤（通用）：

1. 把 `templates/AGENTS-snippet.md` 内容贴进上表规则文件，并把其中路径改成实际位置；
   或直接把 `RULES.md` 全文贴进去（二选一，snippet 更省上下文）。
2. 把 `templates/methods.md` 复制为方法库文件，放在助手能读写的位置。
3. 支持 skill 的平台，可另把 `SKILL.md` 放进 skill 目录，与规则文件二选一或并存
   （并存时以规则文件里的路由为准，避免重复触发）。

注意：

- **上下文预算**：规则文件每轮都进上下文，优先用精简 snippet，完整 RULES.md 按需引用。
- **方法库增长**：条目多了以后，按场景分文件或只保留索引 + 详情文件，避免整库塞进上下文；
  助手应先搜关键词再读相关条目。
- **多项目共享**：方法库可放全局目录跨项目复用，项目专属方法另建项目内方法库；
  记账时注明适用范围，避免把项目特例当通用招数。

## 无文件系统 / 无长期记忆的平台（降级方案）

纯聊天机器人（网页版 ChatGPT、Claude.ai、Gemini 网页版等）通常没有可写文件，
降级为「规则进指令、方法库随对话走」：

1. **规则**：把 `RULES.md` 全文（或 snippet）贴进 system prompt / 自定义指令 /
   项目指令（Projects、Gems、自定义 GPT 的 instructions 等）。
2. **方法库**：由用户在本地保存 `methods.md`；每次新对话开始时，把方法库内容
   （或相关条目）贴回对话，并说明「这是你的方法库，按主动学习规则使用和更新」。
3. **记账回写**：对话中产生新方法或计数变化时，让助手输出更新后的条目全文，
   用户复制回本地 `methods.md` 保存；下次对话再贴回。
4. **升级**：达标方法提议升级时，产物是独立的指令模块（一段可复用的 prompt /
   自定义 GPT / Gem），方法库原条目替换为一行索引（模块名 + 存放位置）。

降级形态的限制（接入时向用户说明）：

- 计数与沉淀依赖用户手动回写，漏贴回会导致方法丢失或计数不准；
- 方法库太长时只贴相关条目，但要保留条目编号/名称以便回写对齐；
- 平台自带「记忆」功能（如 ChatGPT Memory）可存精简版方法摘要，
  但字段完整性不如文件版，建议以本地文件为准、平台记忆为辅。

## 通用检查清单

装好后，用一个真实小任务验收这四件事，缺一就提醒助手补：

- [ ] 卡住时先查方法库，而不是直接说做不到；
- [ ] 外部搜索前脱敏，推荐时讲清来源/适用性/许可/权限/费用；
- [ ] 新方案经你确认才试用，验收满意才写入方法库并记账；
- [ ] 同一方法用满 5 次、改进 2 次后，只提议一次升级。
