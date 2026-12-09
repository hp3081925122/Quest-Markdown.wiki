# FTB Quest Markdown Wiki

**FTB Quest Markdown** (`quest_markdown`) is an addon for **FTB Quests** that renders external Markdown documents, native quest reference & page-jump links (`[[QUEST_ID/page]]`), offline LaTeX math formulas, Mermaid flowcharts, local images, animated GIFs, resource-pack textures, and embedded native FTB Quests components (` ```ftb `) directly inside quest description panels, along with an interactive **LaTeX Formula Helper (`∑`)**.

English is the default language for this wiki. The complete Chinese entry point is [中文首页](Home.zh-CN).

## Quick Start

1. Place your `.md` files inside the configured docs directory (default: `config/quest_markdown/docs/`).
   - For localized documents, place them under `<lang_code>/`, e.g. `config/quest_markdown/docs/zh_cn/guide.md`. If a client's language file does not exist, Quest Markdown automatically falls back to `config/quest_markdown/docs/guide.md`.
2. In FTB Quests edit mode, open any quest, click **Edit**, and select **Insert Markdown Document** — or manually add a description line:
   ```text
   {quest_markdown:guide.md}
   ```
3. You can also write inline `$...$` and display `$$...$$` LaTeX equations directly in **vanilla FTB Quests description lines** without creating an external `.md` file, or click the **`∑`** button in the multiline description editor toolbar to build equations visually.
4. Edit your `.md` files in VS Code / Typora / IDEA and either reopen the quest or run `/quest_markdown reload` to push instant updates to all connected clients.

## Documentation Pages

- [Markdown & Media Syntax](Markdown-Syntax) — General Markdown formatting, tables, code pills, resource-pack textures, local images (`../` relative paths), and animated GIFs.
- [FTB Quests Interactive Syntax & Native Blocks](FTB-Quests-Syntax) — Quest & page jumps (`[[QUEST_ID/page]]`), inline items (`[[item:id]]`) with tooltips & JEI/EMI recipes, `copy:` / `suggest:` / `command:` / `docs:` / `hover:` links, hex colors (`&#RRGGBB`), `<kbd>` / `{keybind:...}`, callout cards, checklists, sized/clickable images, and wrapping raw FTB editor content with ` ```ftb `.
- [LaTeX Math & Formula Helper](LaTeX-Math) — Offline `$...$` / `$$...$$` rendering in Markdown and vanilla quest descriptions, `&` color inheritance, the `∑` Formula Helper, parameter modals, quick-edit chips, and edit-mode right-click editing.
- [Mermaid Flowcharts](Mermaid-Flowcharts) — Native `mermaid` flowchart syntax, directions, node shapes, arrow styles, edge labels, and `subgraph` groups.
- [Configuration & Commands](Configuration) — Common/client TOML options, smooth system TrueType font configuration, automatic window width (`min_width`), multiplayer sync, and `/quest_markdown reload`.

### 中文页面

- [中文首页](Home.zh-CN)
- [Markdown 与图片/GIF 语法](Markdown-Syntax.zh-CN)
- [FTB 任务书专属语法与原生组件](FTB-Quests-Syntax.zh-CN)
- [LaTeX 数学公式与公式助手](LaTeX-Math.zh-CN)
- [Mermaid 流程图指南](Mermaid-Flowcharts.zh-CN)
- [配置文件与命令说明](Configuration.zh-CN)
