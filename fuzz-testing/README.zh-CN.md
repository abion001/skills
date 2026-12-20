# Fuzz Testing

[English](README.md) · **简体中文**

让 Agent 对已交付的任务找反例、复现缺陷并验证修复。审核者先根据原始需求检查实物，再核对执行者的完成声明。适用于代码、视觉作品、调研报告等交付物。

> **建议第一次用「只审不改」。** 默认模式会在权限范围内推动返工或直接修复。多轮审核可能消耗多次模型调用额度。

## 让 Agent 安装

```text
帮我安装 abion001/skills/fuzz-testing
```

若不支持短写，请发送完整地址。

```text
帮我安装 https://github.com/abion001/skills/tree/main/fuzz-testing
```

## 安装步骤

1. 从仓库的 `fuzz-testing/` 子目录读取 [SKILL.md](SKILL.md) 和 [references](references/) 下的两份文件。无需运行脚本、安装依赖或启动服务。
2. 只选择当前宿主对应的用户级目录。[Codex](https://developers.openai.com/codex/skills/) 使用 `~/.agents/skills/fuzz-testing/`，[Claude Code](https://code.claude.com/docs/en/skills) 使用 `~/.claude/skills/fuzz-testing/`。其他宿主先核实是否支持 SKILL.md 及实际技能目录。
3. 如果已有同名技能或目标路径，包括失效的软链接，停止并报告位置。否则创建目录，按下方结构复制文件。不要嵌套两层 `fuzz-testing/`。

```text
fuzz-testing/
├── SKILL.md
├── LICENSE
└── references/
    ├── coordination.md
    └── strategies.md
```

4. 逐个核对副本与源文件。有条件时在新会话检查技能列表。分别说明文件是否一致、宿主是否识别。无法验证识别时，把下方只读示例交给用户。

## 第一次审核

在新会话中选择相应命令。示例已包含完整的待审代码。

Codex

```text
$fuzz-testing 只审不改。满 99 元免运费，检查这行代码 free = total > 99
```

Claude Code

```text
/fuzz-testing 只审不改。满 99 元免运费，检查这行代码 free = total > 99
```

预期指出正好 99 元时判断错误，并且不写入文件。需要返工时可说「用 fuzz-testing 审核刚改的结算功能，修复确认的问题并复验」。技能正文使用中文，要求按用户语言汇报。

## 结果与限制

- **PASS** 表示按风险连续通过 2 至 5 轮独立验收，并行分工合计一轮。**FAIL** 表示仍有已确认的阻断缺陷。
- **BLOCKED** 表示缺少必要条件，例如独立审核者。**INCOMPLETE** 表示轮次未足或资源耗尽。
- 允许写入时，最少进度记录保存在被审项目的 `.fuzz-testing/review.md`，建议留在本地。只读审核仅在对话中汇报。
- 工具、权限和独立会话由宿主提供。无法联系其他 Agent 时会给出返工交接内容。技能不附带后台程序。

[MIT 许可证](LICENSE)
