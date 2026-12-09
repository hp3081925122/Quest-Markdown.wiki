# FTB Quest Markdown Wiki（中文）

**FTB Quest Markdown**（`quest_markdown`）是一款面向 **FTB Quests** 的附属模组，支持在任务详情页中直接渲染外部 Markdown 文档、原生任务引用与页码跳转（`[[任务ID/页码]]`）、离线 LaTeX 数学公式、Mermaid 流程图、本地图片、GIF 动图、资源包贴图以及原生 FTB 任务书组件块（` ```ftb `），并内置可视化 **LaTeX 公式助手（`∑`）**。

英文是本 Wiki 的默认语言，英文入口见 [Home](Home)。

## 快速上手

1. 将 `.md` 文档放入配置的文档目录（默认路径：`config/quest_markdown/docs/`）。
   - 如需多语言文档，可放入对应语言子目录（例如 `config/quest_markdown/docs/zh_cn/guide.md`）。当客户端当前语言目录下找不到文件时，会自动回退读取根目录 `config/quest_markdown/docs/guide.md`。
2. 开启 FTB Quests 编辑模式，打开任意任务详情页，点击 **编辑** → **插入 Markdown 文档**，或手动在任务描述中写入一行：
   ```text
   {quest_markdown:guide.md}
   ```
3. **即使不创建外部 `.md` 文件**，也可以直接在 FTB 原生任务描述行里写 `$...$` 行内公式与 `$$...$$` 块级公式，或点击多行描述编辑器工具栏的 **`∑`** 按钮打开公式助手可视化编辑。
4. 在 VS Code / Typora / IDEA 中保存修改后，重新打开任务或执行 `/quest_markdown reload` 即可将最新文档与图片同步到所有在线玩家客户端。

## 文档目录

- [Markdown 与图片/GIF 语法](Markdown-Syntax.zh-CN)：通用 Markdown 排版、自适应表格、行内代码胶囊、资源包贴图、本地图片（含 `../` 相对路径）与 GIF 动图。
- [FTB 任务书专属语法与原生组件](FTB-Quests-Syntax.zh-CN)：任务与指定页码跳转（`[[任务ID/页码]]`）、行内物品图标与 JEI/EMI 配方（`[[item:ID]]`）、`copy:` / `suggest:` / `command:` / `docs:` / `hover:` 交互协议、真彩色 `&#RRGGBB`、按键胶囊与动态键位、Callout 提示卡片、清单复选框、尺寸/对齐/可点击图片，以及 ` ```ftb ` 原生编辑内容包裹块。
- [LaTeX 数学公式与公式助手](LaTeX-Math.zh-CN)：Markdown 与 FTB 原生描述中的 `$...$` / `$$...$$` 离线渲染、`&` 颜色继承、`∑` 公式助手、可视化填参弹窗、结构快改胶囊与编辑模式右键直编。
- [Mermaid 流程图指南](Mermaid-Flowcharts.zh-CN)：原生 `mermaid` 代码块流程图语法、方向、节点形状、箭头样式、连线标签与 `subgraph` 子图分组。
- [配置文件与命令说明](Configuration.zh-CN)：通用/客户端 TOML 配置项、系统平滑 TrueType 字体配置、任务窗口自动宽度（`min_width`）、联机同步与 `/quest_markdown reload`。

### English Pages

- [Home](Home)
- [Markdown & Media Syntax](Markdown-Syntax)
- [FTB Quests Interactive Syntax & Native Blocks](FTB-Quests-Syntax)
- [LaTeX Math & Formula Helper](LaTeX-Math)
- [Mermaid Flowcharts](Mermaid-Flowcharts)
- [Configuration & Commands](Configuration)
