# skill-router · 技能总入口

> **English:** One entry point for hundreds of agent skills. skill-router indexes every skill installed for
> **Claude Code** and **OpenAI Codex CLI** — categories, summaries, tags, and side-by-side comparisons of
> look-alike skills — then routes each request to the best one: it invokes the skill directly when the choice is
> clear, or shows a comparison and asks when several fit. Cards and prompts are written in Chinese; it replies in
> the user's language. Zero-dependency Python.

装了几百个技能之后，Claude Code 和 Codex 的技能列表都放不下所有描述：Claude Code 会先删掉最少使用的技能的描述，
Codex 会去掉全部描述、只按字母顺序列出前面一部分。模型只看得到名字，很难选对技能。
skill-router 给所有技能建一份带分类、摘要、标签和同类对比的索引，你只需要调用它一个：

```
/skill-router 给我根据我的结果画一下图      ← Claude Code
$skill-router 给我根据我的结果画一下图      ← Codex
```

它会理解你要做什么 → 检索候选技能 → 只有一个明显合适就直接调用；几个都合适就列出对比表
（做什么 / 适合场景 / 擅长什么）让你选 → 调用你选的技能。

## 安装

需要 Python 3.11 或更新（已在 3.13 上测试），不需要其他依赖。

| 你用的工具 | 装到哪里 |
|---|---|
| 只用 Claude Code | `~/.claude/skills/skill-router` |
| 只用 Codex | `~/.agents/skills/skill-router` |
| 两个都用 | 装到 `~/.agents/skills/skill-router`，再在 `~/.claude/skills/` 里建一个指向它的链接，两边共用一份文件和索引 |

两个都用，macOS / Linux：

```bash
git clone https://github.com/ZhangChristmas/skill-router.git ~/.agents/skills/skill-router
mkdir -p ~/.claude/skills && ln -s ~/.agents/skills/skill-router ~/.claude/skills/skill-router
```

两个都用，Windows PowerShell：

```powershell
git clone https://github.com/ZhangChristmas/skill-router.git "$HOME\.agents\skills\skill-router"
New-Item -ItemType Junction -Path "$HOME\.claude\skills\skill-router" -Target "$HOME\.agents\skills\skill-router"
```

只用其中一个时，把 `git clone` 的目标换成上表里的位置即可。

装好后重启 Claude Code / Codex，建一次索引：

```
/skill-router init
```

init 会把技能每 40 个分成一批，交给子代理写卡片，再把容易混淆的技能整理成"同类簇"。技能多时要启动十几到二十几个子代理，
会消耗相应的用量。两个都用时建议在 Claude Code 里 init（可以并行），之后 Codex 第一次使用时会在后台为它独有的技能补卡。
只用 Codex 时 `$skill-router init` 也可以，但要依次处理每一批，耗时较长。没有 init 时也能用，只是只能按技能自带的描述检索。

以后新装或修改了技能不用管：每次使用时它都会快速检查技能目录，需要建卡就在后台自动补上，当次照常推荐。

## 常用命令

| 命令 | 作用 |
|---|---|
| `/skill-router <想做的事>` | 路由到最合适的技能并调用 |
| `/skill-router <想做的事> --ask` | 总是先给对比、让你选 |
| `/skill-router <想做的事> --auto` | 总是直接用最佳技能 |
| `/skill-router <想做的事> --dry` | 只给方案，不调用 |
| `/skill-router search 降AI率` | 列出相关技能并比较，不调用 |
| `/skill-router list` / `list figures` | 按类别浏览全部技能 |
| `/skill-router nature-figure 是干什么的` | 查看某个技能的卡片 |
| `/skill-router 以后画图都用 nature-figure` | 固定偏好，之后同类请求直接用它 |
| `/skill-router refresh` | 立即在前台更新索引（平时会自动在后台更新） |
| `/skill-router init` | 全部重建 |
| `/skill-router status` | 查看索引状态 |

在 Codex 里把 `/skill-router` 换成 `$skill-router`，其余一样。

## 让它自动接管

技能很多时，模型的技能列表里不一定看得到 skill-router 的描述（Codex 甚至可能不列出它），所以不一定会主动想到用它。
想让模型每次拿不准用哪个技能时都先走它：

- Claude Code：在 `~/.claude/CLAUDE.md` 里加一行

  ```
  需要选择技能、或不确定哪个技能合适时，先调用 skill-router（参数为用户的原始请求）。
  ```

- Codex：在 `~/.codex/AGENTS.md` 里加一行（路径换成你的实际安装位置）

  ```
  需要选择技能、或不确定哪个技能合适时，先读 ~/.agents/skills/skill-router/SKILL.md（PowerShell 读取要加 -Encoding utf8）并按它执行（用户请求即用户的原始消息）。
  ```

## 在 Codex 里有什么不同

- **技能范围**：Codex 有自己的技能清单和索引，覆盖 Codex 能看到的全部技能——`~/.agents/skills`、`~/.codex/skills`、
  Codex 自带的系统技能、已启用插件的技能（如 `pdf:pdf`）和项目里的 `.agents/skills`。
  卡片和同类簇与 Claude Code 共用，只有 Codex 独有、或内容与 Claude 侧不同的技能需要单独建卡（后者显示为 `名字@codex`）。
- **调用方式**：选定技能后，Codex 直接读取那个技能的 SKILL.md 并照做；需要你选择时，它会给出对比表和编号，你回复编号即可。
- **自动刷新**：Codex 没有后台子代理，改由脚本在后台启动一个 `codex exec` 进程建卡（默认中等推理强度，会消耗少量 Codex 用量），
  与 Claude Code 共用同一把锁；失败后 6 小时内不会自动重试。不想要可以关掉（见下面的配置）。

## 工作原理

1. **扫描**（`scripts/sr.py scan`）：找出当前平台能用的全部技能——个人、项目、插件、内置技能；
   读取 frontmatter 和禁用设置，识别只能手动调用的技能和来源套件。
2. **建卡**（子代理）：从每个技能的正文提炼卡片——类别、类型、中文摘要、适用场景、擅长、不适合、依赖、
   中英文触发词、示例请求、常接的下一步。
3. **同类簇**（子代理）：把容易混淆的技能分组，写清每个的差异和"什么情况选哪个"。
4. **检索**（`sr.py route`）：模型先把你的话提炼成中英文检索词，脚本用双语 BM25（中文二元切分）在卡片上检索，
   结合使用频率、历史选择和固定偏好排序；模型再读候选卡片做最终判断。
5. **自动刷新**：每次检索都会快速检查技能目录，新装的技能立即可被检索（先用原始描述），并在后台补卡、更新同类簇、重建索引。
   锁文件防止多个会话同时刷新。

## 配置（可选）

在 `catalog/config.json` 里：

```json
{
  "extra_skill_roots": [{"path": "D:/my-skills"}],
  "source_mirrors": ["~/skill-sources"],
  "codex_refresh": "spawn",
  "codex_refresh_args": ["-c", "model_reasoning_effort=medium"]
}
```

| 键 | 作用 |
|---|---|
| `extra_skill_roots` | 额外扫描的技能目录（Claude Code 侧） |
| `source_mirrors` | 存放技能仓库本地克隆的文件夹（子文件夹按 `作者--仓库` 命名），用来识别以复制方式安装的技能来自哪个套件 |
| `codex_refresh` | Codex 里的后台自动刷新：`"spawn"`（默认）或 `"off"`（之后需要时手动 `$skill-router refresh`） |
| `codex_refresh_args` | 后台 `codex exec` 的额外参数 |
| `codex_command` | 启动 Codex 的命令（数组），自动找不到 Codex 时再设 |

## 隐私

所有数据都留在本机的 `catalog/` 里：你装了哪些技能、生成的卡片、你的固定偏好（`prefs.json`）和选择记录（`history.jsonl`）。
这个文件夹不会被 git 跟踪。后台刷新用的是你自己的 Claude Code 子代理或 Codex，和你平时用它们一样。

## 文件

- `SKILL.md`：给 Claude Code / Codex 的路由流程
- `scripts/sr.py`：零依赖 Python 脚本（扫描、建卡分批、校验入库、索引、检索、偏好）；`--platform codex` 切到 Codex 视角，不写时自动判断
- `references/`：卡片规范、类别表、初始化与刷新流程、Claude Code 内置技能清单、`codex.md`（Codex 里的对照说明）
- `agents/openai.yaml`：Codex 界面里显示的名字和简介
- `catalog/`：生成的数据，首次运行时创建；`CATALOG.md` / `CATALOG-codex.md` 是可直接阅读的完整技能目录

## 许可

[MIT](LICENSE)
