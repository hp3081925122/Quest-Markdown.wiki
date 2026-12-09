# Markdown & Media Syntax

> Language: **English** | [中文](Markdown-Syntax.zh-CN)

## Embedding External Documents

Add a standalone reference line inside any FTB Quests description:

```text
{quest_markdown:example.md}
{quest_markdown:chapters/chapter1/intro.md}
```

### Multi-Language Fallback
When `enableLanguageFallback = true` (default), requesting `guide.md` on a `zh_cn` client resolves in this order:
1. `<docsDirectory>/zh_cn/guide.md`
2. `<docsDirectory>/guide.md`

Relative paths are strictly sandboxed inside `<docsDirectory>` to prevent directory traversal outside the configured folder.

---

## Supported Markdown Features

| Element | Syntax Example | Notes |
|---|---|---|
| Headings | `# H1` .. `###### H6` | Scaled bold headings with underline dividers for `H1` / `H2` |
| Emphasis | `**bold**`, `*italic*`, `***bold italic***`, `~~strike~~` | Uses dedicated bold TrueType face when available |
| Inline Code | `` `config/quest_markdown-common.toml` `` | Rendered with monospace font inside bordered pill boxes |
| Color Codes | `&6Gold &aGreen`, `&#FF8800Hex` | Compatible with Minecraft `&` codes and FTB Library `&#RRGGBB` true colors |
| Blockquotes & Callouts | `> Quote`, `> [!TIP] Title` | Accent-bar cards; supports `NOTE`, `TIP`, `IMPORTANT`, `WARNING`, `CAUTION` |
| Lists & Checklists | `- item`, `1. step`, `- [x] done`, `- [ ] todo` | Supports nested indentation and vector checkboxes |
| Keycaps & Keybinds | `<kbd>Shift</kbd>`, `{keybind:key.jump}` | Beveled keycap pills (dynamic keybinds follow player settings) |
| Code Blocks | ```` ```java ... ``` ```` | Monospace block with language badge |
| Tables | Standard GFM pipe tables (`:---`, `:---:`, `---:`) | Automatic column width balancing, inline items/links, and alignment |
| Horizontal Rule | `---` or `***` | Full-width subtle divider |
| Links & FTB Actions | `[GitHub](https://...)`, `[[ID/2]]`, `[[item:diamond]]` | Clickable URLs, quest/page jumps, items/recipes, copy/suggest/command/docs/hover |

---

## FTB Quests Interactive Syntax & Native Blocks (` ```ftb `)

For all **FTB Quests / Minecraft-specific Markdown extensions** — including quest & page jumps (`[[QUEST_ID/page]]`), inline item icons with tooltips & JEI/EMI recipes (`[[item:id]]`), `copy:` / `suggest:` / `command:` / `docs:` / `hover:` links, `<kbd>` / `{keybind:...}`, callout cards, sized/aligned/clickable images, and wrapping raw FTB Quests editor content with **` ```ftb `** — see the dedicated guide:

- **[FTB Quests Interactive Syntax & Native Blocks](FTB-Quests-Syntax)**

---

## Images, Resource-Pack Textures & Animated GIFs

Use standard Markdown image syntax `![Caption](source)`:

### 1. Local Images & GIFs in `docs/` (Multiplayer Synced)
Place `.png`, `.jpg`, `.jpeg`, `.gif`, or `.drawio.png` files inside `config/quest_markdown/docs/`.
Relative paths are resolved from the current `.md` file's folder first (supporting `../` parent segments), then from the `docs/` root:

```markdown
![Diagram](images/crafting_tree.png)
![Animation](../demo_anim.gif)
```

In multiplayer, clients automatically fetch local images and GIFs from the server on demand and cache them by file modification timestamp (respecting `maxAssetBytes`).

### 2. Resource-Pack Textures (Static & GIF)
Reference Minecraft or mod resource-pack assets directly by namespace or `assets/` path:

```markdown
![Diamond Block](assets/minecraft/textures/block/diamond_block.png)
![Custom Texture](minecraft:textures/item/nether_star.png)
![Short Path](minecraft:block/emerald_block)
```

### 3. Item Icons
Render any registered item icon inline as an image block:

```markdown
![Diamond Pickaxe](item:minecraft:diamond_pickaxe)
```

### Animated GIF Playback
Multi-frame GIFs (from either `docs/` or resource packs) are decoded with full transparency, per-frame delay, and GIF disposal handling, then played smoothly inside the quest panel.

### Sizing, Alignment & Clickable Images
Add `=WxH` / `=W` / `=xH`, `#left` / `#center` / `#right`, or wrap an image in `[![Caption](source)](target)` to make it clickable. Full examples are documented on [FTB Quests Interactive Syntax & Native Blocks](FTB-Quests-Syntax#5-sized-aligned--clickable-images).
