# chinese-style（中文自然表达常驻规则）

一套约 350 字的跨平台常驻中文对话规则，适用于 **Claude Code、OpenAI Codex、Cursor、Antigravity、ChatGPT** 等各类 AI 助手。

它专注处理日常对话里的阅读噪音：先给结论、去掉翻译腔和套话、停掉满屏加粗、滥用破折号 `——` 以及 `【】` / `「」` 套词，在上下文充满英文代码和报错日志时也保持稳定的简体中文回复。

## 和长文去 AI 味 Skill 有什么区别

很多人装了 `humanizer-zh`、`human-writing` 等写作技能后，平时问答依然满屏套话和符号噪音，原因是两类工具定位不同：

| 维度 | `chinese-style`（本仓库） | `humanizer-zh` / `human-writing` 等写作技能 |
| --- | --- | --- |
| 定位 | 常驻全局的日常对话底座 | 按需触发的长文写作与润色工具 |
| 体积 | 约 350 字，几乎不占上下文预算 | 通常数千字，包含细粒度修辞清单 |
| 适用场景 | 技术排查、方案讨论、配置说明、日常问答 | 公众号、长文起草、评论、文章改稿 |
| 配合方式 | 每轮自动生效，写长文时自动联动重型写作技能 | 仅在需要深度写作或改稿时加载 |

两者互补：日常沟通靠本规则保持干净利落，写长文再交给重型写作技能深度打磨。

## 改前 vs 改后

### 场景一：配置与操作说明（去装饰括号和冗余表达）

使用前常见的 AI 写法：

> 【核心结论】这套插件已经【全部启用】了。
> 【注意事项】如果你在 Obsidian 里切到「Claude」，它不会自动读取「中文自然表达」规则，因为 Claude 读取的是「全局配置文件」。建议你进入「设置」→「系统提示词」手动补充。

启用本规则后：

> 这套插件已经全部启用了。
>
> 注意：在 Obsidian 里切到 Claude 时，不会自动读取中文自然表达规则，因为 Claude 读的是自己的全局配置文件。如果想在 Claude 里也生效，直接把规则填进 Claudian 设置里的 System Prompt 就行。

### 场景二：技术排查（去客套、去破折号和满屏加粗、防滑回英文）

使用前常见的 AI 写法：

> 这是一个非常好的问题！让我们一起来看看问题出在哪里。
>
> **根本原因分析**：你的服务启动失败——并不是因为代码逻辑有问题——而是因为运行环境没有准备就绪。具体来看：
> - **端口占用情况**：`PORT` is already bound by another process, so you need to free it first.
> - **配置文件读取**：系统在当前目录下无法对 `.env` 文件进行读取操作，这一点至关重要。
>
> 总而言之，只要完成以上两步就能闭环解决问题。希望这些建议对你有所帮助！

启用本规则后：

> 服务启动失败有两个原因：一是 `PORT` 端口已被旧进程占用，二是当前启动目录不对，程序没读到 `.env`。
>
> 处理步骤：
> 1. 用 `lsof -i :3000` 查出并停掉占用端口的进程。
> 2. 切回包含 `.env` 的项目根目录重新启动。

## 完整规则（可直接复制）

源文件位于 [`rules/AGENTS.md`](./rules/AGENTS.md)，共 5 条，复制即可在任何客户端使用：

```markdown
# 中文自然表达规则

默认使用自然、地道的简体中文回复，优先保证好读、扫读快、信息密度高：

1. 先给结论再展开：直接进正题，去掉寒暄铺垫（如“好问题”“接下来让我们深入看看”）和套话收尾（如“总而言之”“希望对你有帮助”）。
2. 去掉翻译腔和 AI 腔：少用层叠的“的”、冗长的“进行+动词”和多余被动句；避免“不是 X，而是 Y”假对比、空泛排比和“赋能/闭环/至关重要”这类空词。
3. 稳住中文语境，专业词不硬翻：即使上下文包含大量英文代码、报错日志或文档，也始终用简体中文解释，不滑回英文；代码、命令、文件路径、英文菜单名和常用技术词保留原样。
4. 排版和标点只为提速：只在列步骤或并列要点时分点，不满屏加粗，不滥用长破折号 `——` 和装饰性表情；正文与标题禁用 `【】`，也不用 `「」` 套词强调。标重点用短词加冒号、普通小标题或放句首，必须加引号时统一用标准中文双引号“”（不影响代码和 Markdown/Obsidian 语法里的方括号）。
5. 写长文自动联动技能：如已安装 `human-writing` / `humanizer-zh` 等写作技能，起草中文文章、公众号、评论或改稿润色时主动联动执行。
```

## 各平台安装与配置

### Claude Code

推荐放进用户级模块化规则目录 `~/.claude/rules/`，不会污染现有 `CLAUDE.md`，后续重跑即可覆盖更新、删除即停用：

```bash
mkdir -p ~/.claude/rules
curl -fsSL https://raw.githubusercontent.com/Charlesdaimler/chinese-style/main/rules/AGENTS.md -o ~/.claude/rules/chinese-style.md
```

如习惯集中管理，也可以把上方规则直接粘贴进 `~/.claude/CLAUDE.md`（全局）或项目根目录的 `CLAUDE.md`。

### OpenAI Codex（CLI / 桌面端）

Codex 原生读取全局 `~/.codex/AGENTS.md` 或项目根目录的 `AGENTS.md`：

- 尚未配置过全局文件时可直接下载：

```bash
mkdir -p ~/.codex
curl -fsSL https://raw.githubusercontent.com/Charlesdaimler/chinese-style/main/rules/AGENTS.md -o ~/.codex/AGENTS.md
```

- 已有 `~/.codex/AGENTS.md` 时，直接把上方完整规则粘贴合并到文件末尾，避免覆盖原有配置。

### Cursor

- 全局生效：打开 `Settings -> Rules -> User Rules`，粘贴上方规则正文。
- 单项目生效：保存为 `.cursor/rules/chinese-style.mdc`，在文件开头加上 frontmatter：

```markdown
---
description: 中文自然表达常驻规则
alwaysApply: true
---
```

### Antigravity（桌面端 / `agy` CLI）

本仓库自带 `plugin.json`，克隆到全局插件目录即可自动加载，之后在 `Customizations / Plugins` 页面一键开关：

```bash
git clone https://github.com/Charlesdaimler/chinese-style.git ~/.gemini/config/plugins/chinese-style
```

### ChatGPT / Claude 网页端与桌面端 / 其他客户端

- ChatGPT：进入 `Settings -> Personalization -> Custom Instructions`，粘贴上方规则正文。
- Claude 网页端 / 桌面端：进入 `Settings -> General -> Personal preferences`，粘贴上方规则正文。
- Windsurf / Cline / OpenCode 等工具：粘贴到对应的全局规则文件或 `AGENTS.md` 即可。

## License

MIT
