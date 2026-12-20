# 技能卡片规范（card schema v1）

卡片是 skill-router 的检索与介绍依据。每张卡片是一个 JSON 对象，一批卡片写成 JSON 数组。
`sr.py ingest FILE --check` 会校验格式；有错误的卡片不会入库。

## 字段

```json
{
  "name": "nature-figure",
  "source_hash": "3f9a0c1d2e4b5a69",
  "category": "figures",
  "secondary_categories": ["diagrams"],
  "kind": "workflow",
  "summary_zh": "用 Python/R 制作、修改、审计并导出投稿级多面板科研配图",
  "summary_en": "Create, revise, audit and export submission-ready multi-panel scientific figures in Python or R.",
  "use_cases": ["把实验结果做成论文多面板图", "按期刊要求检查和修改已有图", "明确要求时生成图形摘要/机制示意图"],
  "strengths": ["期刊投稿规范（尺寸、字体、色盲友好）", "Python 与 R 双栈", "含审计与导出流程"],
  "not_for": ["交互式仪表盘", "数据清洗", "只做统计分析"],
  "inputs": "数据文件、实验结果或已有图与绘图代码",
  "outputs": "PDF/SVG/PNG/TIFF 图与可复现的绘图脚本",
  "requires": [],
  "triggers": ["论文配图", "科研绘图", "画图", "作图", "出图", "多面板图", "投稿图", "figure", "plot", "publication figure", "multi-panel"],
  "sample_queries": ["帮我把实验结果画成投稿用的多面板图", "按 Nature 要求改一下这张图的字体和配色", "make a publication-ready figure from results.csv"]
}
```

| 字段 | 必填 | 规则 |
|---|---|---|
| `name` | 是 | 技能调用名，必须与 batch 文件里 `## ` 后的名字完全一致（插件技能含前缀，如 `anthropic-skills:pdf`） |
| `source_hash` | 是 | 原样复制 batch 文件中该技能的 `hash` |
| `category` | 是 | `references/taxonomy.json` 里的一个 id，选**用户会因为什么需求找它** 的那个类别 |
| `secondary_categories` | 否 | 0–2 个次要类别 id |
| `kind` | 是 | 见下表 |
| `summary_zh` | 是 | ≤60 字，一句话"做什么 + 产出什么"，不复述名字，不写空话 |
| `summary_en` | 是 | ≤25 词英文版 |
| `use_cases` | 是 | 1–5 条具体场景，每条 ≤30 字 |
| `strengths` | 是 | 1–4 条它的长处/特色，**写能帮用户在相似技能间做选择的点** |
| `not_for` | 否 | 0–4 条常见误用或明确不覆盖的范围（原文写了 "Not for" 的一定要收录） |
| `inputs` / `outputs` | 是 | 各 ≤60 字 |
| `requires` | 否 | 外部依赖：API key、付费/在线服务、GPU、特定软件、账号、联网；没有就 `[]` |
| `triggers` | 是 | 6–20 个用户可能输入的词或短语，**中英文都要有**，包含口语、同义词、缩写（如"出图""作图""PPT""降AI率"） |
| `sample_queries` | 是 | 3–5 条真实口吻的用户请求（中英混合），覆盖不同说法 |
| `next` | 否 | 0–3 个**原文明确提到**的后续技能名（如"完成后运行 /paper-write"），用于多步骤流程；没有就省略 |

`kind` 取值：

| kind | 含义 | 例子 |
|---|---|---|
| `workflow` | 端到端完成一类任务并交付成果 | nature-figure、rebuttal、paper-slides |
| `library` | 某个库/框架/工具的使用指南与代码参考 | matplotlib、scanpy、vllm |
| `service` | 对接外部平台、数据库或在线 API | openalex、benchling、feishu-notify |
| `process` | 方法流程/工作纪律（规划、TDD、调试、评审流程） | writing-plans、systematic-debugging |
| `style` | 写作/设计风格规则，作用于产出物 | humanizer、stop-slop、minimalist-ui |
| `persona` | 以某个人物/思维框架的视角思考 | feynman-perspective |
| `meta` | 关于 Claude、技能、提示词或应用本身 | skill-creator、find-skills、update-config |

## 写法要求

1. **忠于原文**：只依据技能的 description、大纲和正文判断，不臆造能力；拿不准就写得保守。
2. **为检索而写**：`triggers` 和 `sample_queries` 写用户的说法，而不是技能自己的术语；中文用户常说"画个图""做个PPT""查下文献""帮我改改"。
3. **为选择而写**：`strengths` / `not_for` 要突出与同类技能的区别（技术栈、风格标准、深度、是否需要 API、是否全自动等）。
4. **依赖要写清**：需要 Gemini/OpenAI 等 API key、付费服务、GPU、特定账号的，写进 `requires`。
5. **语言**：`summary_zh`、`use_cases`、`strengths`、`not_for`、`inputs`、`outputs` 用中文；专有名词保留英文。
6. 用户只能手动调用的技能（batch 文件标了 `disable-model-invocation`）照常建卡。

## 同类簇（clusters，第二轮）

建完卡片后，按类别把**用户可能为同一需求混淆的技能**归成簇，帮助路由时比较：

```json
{
  "id": "figures/publication-plots",
  "category": "figures",
  "title_zh": "论文数据图",
  "title_en": "Publication data plots",
  "members": ["nature-figure", "paper-figure", "paperfig", "scipilot-figure-skill"],
  "default": "nature-figure",
  "pick_rules": [
    "要期刊投稿级多面板图、需审计导出 → nature-figure",
    "ML 论文、直接从实验结果批量出图表 → paper-figure"
  ],
  "member_notes": {
    "nature-figure": "最全面：Python/R、投稿规范、审计与导出",
    "paper-figure": "ARIS 套件，从实验结果直接生成图和表"
  }
}
```

- 每簇 2–8 个成员；成员必须是该类别（或次要类别）里的技能。
- `default`：用户没有额外偏好时最稳妥的选择。
- `pick_rules`：2–5 条"如果……→ 选 X"，条件要用用户能回答的话来写（用途、风格、技术栈、是否有 API key）。
- `member_notes`：每个成员一句 ≤40 字的差异点。
- 不相似的技能不要硬凑成簇；一个技能可以属于多个簇。
- 一个文件可以包含多个类别的簇；入库时会**替换**这些类别原有的全部簇。
