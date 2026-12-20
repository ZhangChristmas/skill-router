# 在 Codex 中使用 skill-router

Codex CLI 读取的是同一个 SKILL.md，但它不会替换 `$ARGUMENTS`、`${CLAUDE_SKILL_DIR}`，也没有 Claude Code 的
Skill / Agent / AskUserQuestion 工具。照 SKILL.md 的第 0–5 步走，遇到下表左列的内容时按右列做。

| SKILL.md 里 | 在 Codex 中 |
|---|---|
| 用户请求 `$ARGUMENTS` | 用户消息里 `$skill-router` 后面的文字；没有的话，就是用户刚提出的任务 |
| `SR` = `python "${CLAUDE_SKILL_DIR}/scripts/sr.py"` | `python "<本技能目录>/scripts/sr.py" --platform codex`。本技能目录 = 这个 SKILL.md 所在的文件夹（技能列表或注入信息里给出的路径）。**每条 SR 命令都带 `--platform codex`** |
| 读取文件（本文件、目标技能的 SKILL.md 等） | 一律按 UTF-8 读：Windows PowerShell 5.1 的 `Get-Content` 要加 `-Encoding utf8`，否则中文会变成乱码 |
| 第 2 步用 heredoc 传原话 | bash/zsh 可照用 heredoc。PowerShell 没有 heredoc，而且管道会把中文变成 `?`：改用 `--raw "用户原话"`（先去掉原话里的双引号） |
| 自动刷新（启动 Agent 子代理） | 不需要你做：route 发现有技能需要建卡时，脚本会自己在后台启动一个 `codex exec` 进程刷新，并在输出里写明日志位置；给用户的话里带一句"已在后台更新索引"即可 |
| AskUserQuestion 让用户选 | 有向用户提问的工具（如 `request_user_input`）就用它；否则在回复里给出对比表和编号选项（推荐项放第一个并标"推荐"），请用户回复编号或技能名，**然后结束本轮**。用户回复后从第 4 步继续 |
| 第 5 步用 Skill 工具调用 | 读取 route 输出里该技能的「文件」（SKILL.md 的绝对路径），完全按它的说明完成任务。它提到的相对路径（`scripts/`、`references/`、`assets/` …）都相对于那个 SKILL.md 所在的文件夹 |
| ⚠ 仅用户可调用 | 该技能设置了不允许模型自行启用（`allow_implicit_invocation: false`）：请用户自己输入 route 给出的 `$名字 请求内容`，不要替他读取执行 |
| `init` 时并行启动子代理建卡 | 依次处理每一批（技能多时耗时较长、用量较大）。同时装了 Claude Code 的话，建议在 Claude Code 里 init，两边共用卡片，之后 Codex 只需为它独有的技能补卡 |
| 多步骤流程（把后续计划写进 args） | 不需要：Codex 里你一直在同一个上下文中，按"步骤 → 技能 → 产出"依次读取并执行各个技能即可 |
| `/skill-router …`、`/名字` | `$skill-router …`、`$名字` |

## 补充

- Codex 有自己的技能清单与索引（`catalog/inventory-codex.json`、`index-codex.json`），覆盖 Codex 能看到的全部技能：
  `~/.agents/skills`、`~/.codex/skills`、Codex 自带的系统技能、已启用插件的技能（名字形如 `pdf:pdf`），
  以及当前项目里的 `.agents/skills`。卡片和同类簇与 Claude Code 共用。
- 名字带 `@codex` 的，是与 Claude Code 里同名技能内容不同的 Codex 版本；带 `@<文件夹>` 的，是嵌在另一个技能文件夹里的同名副本。
  用户手动调用时用 route 输出里给出的 `$名字`。
- Codex 的技能列表有长度预算：技能很多时会去掉描述，排在字母表后面的技能甚至不会出现在你的列表里。
  这不影响使用——以 route 的结果为准，按路径读取即可。
- 沙箱不允许写 skill-router 的目录时，`record` 和自动刷新会跳过并给出提示，不影响路由本身。
- 想关掉 Codex 里的自动后台刷新：在 `catalog/config.json` 里设 `"codex_refresh": "off"`（之后需要时手动 `$skill-router refresh`）；
  后台刷新默认用 `-c model_reasoning_effort=medium`，可用 `"codex_refresh_args": [...]` 覆盖。
