# chinese-style（中文自然表达插件）

一个轻量的常驻中文表达规则插件，适用于 Antigravity（也可直接复用 `rules/AGENTS.md` 到 Claude Code、Cursor、Codex 等 AI 助手）。

目标很单纯：让 AI 的日常中文回复更像真人说话，去掉翻译腔、客套废话和打断阅读节奏的装饰性括号，提升扫读速度与信息密度。

## 改前 vs 改后

使用前常见的 AI 写法：

> 【核心结论】这套插件已经【全部启用】了。
> 【注意事项】如果你在 Obsidian 里切到「Claude」，它不会自动读取「中文自然表达」规则，因为 Claude 读取的是「全局配置文件」。建议你进入「设置」→「系统提示词」手动补充。

启用本规则后：

> 这套插件已经全部启用了。
>
> 注意：在 Obsidian 里切到 Claude 时，不会自动读取中文自然表达规则，因为 Claude 读的是自己的全局配置文件。如果想在 Claude 里也生效，直接把规则填进 Claudian 设置里的 System Prompt 就行。

## 核心规则

完整规则位于 [`rules/AGENTS.md`](./rules/AGENTS.md)，共 5 条，控制在 300 字以内，几乎不占上下文预算：

1. 先给结论再展开：去掉寒暄铺垫和套话收尾。
2. 去掉翻译腔和 AI 腔：压缩层叠的“的”、冗长“进行+动词”、假对比和空词。
3. 专业词不硬翻：代码、命令、文件路径、英文软件菜单名保持原样。
4. 排版和标点只为提速：禁用 `【】` 和装饰性 `「」` 套词，用短词加冒号、普通小标题和句首位置标重点，不误伤代码和 Markdown/Obsidian 方括号语法。
5. 长文自动联动：写文章、公众号、评论或改稿时，如已安装 `human-writing` 或 `humanizer-zh` 技能则主动联动。

## 安装方式

### Antigravity（桌面端 / `agy` CLI）

将仓库克隆到全局插件目录即可自动加载：

```bash
git clone https://github.com/Charlesdaimler/chinese-style.git ~/.gemini/config/plugins/chinese-style
```

安装后在 Antigravity 的 Customizations / Plugins 页面中即可一键开关。

### Claude Code / Cursor / 其他工具

直接将 [`rules/AGENTS.md`](./rules/AGENTS.md) 的内容复制到对应的全局规则文件中即可使用（例如 `~/.claude/CLAUDE.md` 或客户端的 System Prompt）。

## License

MIT
