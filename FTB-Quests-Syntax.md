# FTB Quests Interactive Syntax & Native Blocks

> Language: **English** | [中文](FTB-Quests-Syntax.zh-CN)

This page documents all **FTB Quests & Minecraft-specific Markdown extensions** built into **FTB Quest Markdown**, plus the **` ```ftb ` native wrapper block** for embedding raw content copied directly from the FTB Quests description editor.

---

## 1. Quest References & Page Jumps

Jump directly to another quest, quest link, chapter, or a specific 1-based page without writing raw FTB Quests JSON `change_page` events.

Replace `55C9E55BF95DA6E8` with the target quest/chapter hex ID (in edit mode, right-click a quest or chapter → **Copy ID**), and replace `Custom Label` with any text you want to display.

| Syntax | Example | Behavior |
|---|---|---|
| `[[<ID>]]` / `[[#<ID>]]` | `[[55C9E55BF95DA6E8]]` | Auto-displays the target quest/chapter's localized title; click to open |
| `[[<ID>/<page>]]` | `[[55C9E55BF95DA6E8/2]]` | Auto-displays the target title and jumps directly to page `2` (1-based) |
| `[[<ID>\|<Label>]]` | `[[55C9E55BF95DA6E8\|ME Interface]]` | Custom display text (supports `**bold**`, `&` / `&#RRGGBB` colors; safe inside tables) |
| `[[<ID>/<page>\|<Label>]]` | `[[55C9E55BF95DA6E8/2\|**Page 2 Guide**]]` | Custom display text + jump to page `2` |
| `[<Label>](#<ID>)` / `[<Label>](#<ID>/<page>)` | `[ME Interface](#55C9E55BF95DA6E8/1)` | Standard Markdown link syntax |
| `[<Label>](quest:<ID>/<page>)` / `ftbq:` | `[ME Interface](quest:55C9E55BF95DA6E8/2)` | Explicit scheme syntax (case-insensitive) |
| `[](#<ID>)` / `[](quest:<ID>/<page>)` | `[](#55C9E55BF95DA6E8/2)` | Empty label auto-resolves the target title |

- **Works everywhere**: Paragraphs, headings, blockquotes/callouts, list items, and tables.
- **Hover tooltip**: Shows the target localized title, target page number (if set), and parent chapter name.
- **Missing ID hint**: Unresolved IDs render in coral-red with a warning tooltip so pack authors can catch broken links immediately.
- **No false positives**: Bare `[[...]]` requires 8–16 hex characters, so normal text like `[[1234]]` or `[[Note]]` stays plain text.

---

## 2. Inline Items, Item Tooltips & JEI/EMI Recipes

Render real Minecraft item icons inline inside sentences or tables, show real `ItemStack` hover tooltips, and open JEI / EMI / REI recipes on left-click (using FTB Quests' `RecipeModHelper`).

The `minecraft:` namespace may be omitted for vanilla items (e.g., `diamond_sword` → `minecraft:diamond_sword`).

| Syntax | Example | Behavior |
|---|---|---|
| `[[item:<id>]]` | `[[item:minecraft:diamond_sword]]` | Inline mini icon + auto localized item name + real ItemStack tooltip + click opens recipes |
| `[[item:<id>\|<Label>]]` | `[[item:diamond\|**Shiny Gem**]]` | Inline mini icon + custom label (safe inside Markdown tables) |
| `[<Label>](item:<id>)` | `[Nether Star](item:nether_star "Boss Drop")` | Inline mini icon + custom label + ItemStack tooltip (+ optional extra note) + click opens recipes |
| `[](item:<id>)` | `[](item:minecraft:emerald)` | Empty label auto-resolves mini icon + localized item name |
| `![alt](item:<id>)` *(inline)* | `Craft ![Diamond](item:diamond) blocks` | Inline mini item icon only (great inside table cells) + ItemStack tooltip + click opens recipes |
| `[<Label>](recipe:<id>)` / `jei:<id>` | `[View Crafting](recipe:diamond_pickaxe)` | Text link without icon; hover shows ItemStack tooltip, click opens JEI/EMI recipes |

- Invalid or unregistered item IDs render in coral-red (`#modid:item`) with a missing-item tooltip.

---

## 3. Interactive Click Actions & Hover Tooltips

All interactive link protocols work across paragraphs, headings, blockquotes/callouts, list items, tables, and clickable images:

| Action | Syntax Example | Behavior |
|---|---|---|
| **Copy to Clipboard** | `[Copy Command](copy:/locate structure #minecraft:village)` | Copies text to clipboard on click (alias: `clipboard:`); tooltip confirms once copied |
| **Suggest in Chat** | `[Fill Command](suggest:/tp ~ ~10 ~)` | Opens the chat input pre-filled with the command (safer than immediate execution) |
| **Run Command** | `[Run Command](command:/say hello)` | Executes client/server command via FTB Library |
| **Open Mod Docs** *(1.21.1+ / 26.1.2+)* | `[Open AE2 Guide](docs:ae2:me_network)` | Opens GuideME / Patchouli / FTB Docs entry via FTB Quests `SHOW_DOCS` |
| **Custom Click Event** | `[Trigger Event](custom:modid:event_id)` | Dispatches FTB Library `CustomClickEvent` |
| **Pure Hover Tooltip** | `[Term](hover:Detailed explanation\n&eSecond line)` | Shows formatted multi-line tooltip on hover (supports `\n` & `&` / `&#RRGGBB` color codes); click does nothing intrusive |
| **Anchor Hover Tooltip** | `[Term](# "Detailed explanation")` | Standard Markdown shorthand for pure hover tooltip |
| **Link + Custom Hover** | `[Open Wiki](https://example.com "Official docs")` | Standard Markdown link title displayed above the URL on hover |

> Free-text payload schemes (`copy:`, `clipboard:`, `suggest:`, `command:`, `hover:`) preserve spaces, quotes, and balanced parentheses inside the payload (e.g., `[Copy JSON](copy:/tellraw @a {"text":"hi"})`).

---

## 4. True-Color Hex Codes, Keycaps, Dynamic Keybinds, Callouts & Checklists

### Hex RGB True Color (`&#RRGGBB`)
Alongside vanilla `&0`–`&f` codes, FTB Library's 6-digit hex color syntax works directly in Markdown:

```markdown
&#FF8800Warm Orange&r and &#38BDF8Sky Cyan&r text!
```

### Keycaps & Dynamic Minecraft Keybinds
- **Static keycap**: `<kbd>Shift</kbd> + <kbd>Right-Click</kbd>` renders beveled keyboard keycap pills.
- **Dynamic keybind**: `{keybind:key.jump}` or `{key:key.ftbquests.quests}` automatically resolves the player's current key binding in Minecraft settings and renders it as a keycap pill.

### Callout Cards (GitHub / Obsidian Style)
Use `> [!TYPE]` on the first line of a blockquote (optional custom title on the same line; omitting it uses the localized default title):

```markdown
> [!NOTE]
> General background information.

> [!TIP] Pro Tip
> Press {keybind:key.sneak} while hovering to inspect extra details.

> [!IMPORTANT]
> Essential prerequisite before continuing.

> [!WARNING] Overheating Risk
> Do not leave the reactor uncooled!

> [!CAUTION]
> Irreversible action — back up your world first.
```

### Task Checklists
Standard GFM task list syntax renders vector checkboxes:

```markdown
- [x] Craft [[item:minecraft:iron_pickaxe]]
- [ ] Mine [[item:minecraft:diamond]] and jump to [[55C9E55BF95DA6E8/2]]
```

---

## 5. Sized, Aligned & Clickable Images

Match native FTB `{image:...}` sizing, alignment, and click behavior directly in Markdown:

```markdown
![Small Left-Aligned](images/crafting.png =120x80#left)
![Width Only, Right-Aligned](images/diagram.png =160#right "Hover note")
![Large Item Icon](item:minecraft:nether_star =48#center)

[![Jump to Page 2](images/banner.png =200)](quest:55C9E55BF95DA6E8/2 "Open Page 2")
[![View Recipe](item:minecraft:diamond_sword =36)](recipe:minecraft:diamond_sword)
```

- **Size tokens**: `=WxH` (exact size), `=W` (keep aspect ratio), `=xH` (keep aspect ratio) — always clamped within panel bounds.
- **Alignment**: `#left`, `#center` (default), `#right` — aligns both the image and its caption.
- **Clickable images**: Wrap any image in `[![alt](img)](action)` to attach any link action (quest/page jump, recipe, copy, suggest, command, docs, URL, or hover tooltip). Standalone `item:` images also display the real ItemStack tooltip on hover and open JEI/EMI recipes on click.

---

## 6. Wrapping Native FTB Quests Editor Content (` ```ftb `)

If you want to embed content **directly from the vanilla FTB Quests description editor** — such as complex Raw JSON `hoverEvent` (`show_item` with custom NBT/DataComponents, `show_entity`), native `{image:...}`, `{text:...}`, translation keys, or custom elements added by other FTB Quests addons (such as **FTB Quest Enhance**'s Ponder scenes, videos, or enhanced widgets) — wrap them inside a ` ```ftb ` fenced block (aliases: ` ```ftbq `, ` ```ftbquests `).

Quest Markdown passes each entry directly to FTB Quests' own parser and native widgets (`QuestDescriptionField` and `ImageComponentWidget`), preserving **100% identical appearance, hover tooltips, and click behavior**:

````markdown
```ftb
{"text":"[Custom NBT Sword]","color":"aqua","bold":true,"hoverEvent":{"action":"show_item","contents":{"id":"minecraft:diamond_sword","count":1}}}
[
  {"text":"Multi-line JSON: ","color":"gray"},
  {
    "text":"[Hover & Copy]",
    "color":"gold",
    "underlined":true,
    "clickEvent":{"action":"copy_to_clipboard","value":"/say hello"},
    "hoverEvent":{"action":"show_text","contents":"Click to copy command"}
  }
]
{image:minecraft:textures/item/nether_star.png width:32 height:32 align:center click_action:open_quest:1111111111111111}
&eNative &aFTB &bcolor codes &rand translation keys
```
````

### Rules & Notes for ` ```ftb `
- **One entry per line**: Paste lines straight out of the FTB Quests description editor; pretty-printed multi-line JSON objects/arrays (`{...}` / `[...]`) are automatically merged into a single entry.
- **100% native & addon compatible**: Supports every Raw JSON `clickEvent` / `hoverEvent`, `{image:...}`, `{text:...}`, translation keys, and third-party hooks registered on `QuestDescriptionField` / `ImageComponentWidget` (e.g., **FTB Quest Enhance**).
- **When to use native MD vs ` ```ftb `**: Use native Markdown syntax above for quest/page jumps (`[[ID/2]]`), items (`[[item:id]]`), copy/recipe/docs links, callouts, and sized clickable images; use ` ```ftb ` whenever you need complex NBT/component `show_item`, `show_entity`, or third-party FTB addon directives.
- **Edit-mode safety**: Embedded native widgets inside `.md` files are read-only in edit mode, so right-clicking or double-clicking them never accidentally overwrites the `{quest_markdown:...}` line in the quest.
- **About `{@pagebreak}`**: FTB page breaks are pre-indexed on the quest's top-level description list; to split Markdown across pages, use separate `{quest_markdown:page1.md}` → `{@pagebreak}` → `{quest_markdown:page2.md}` lines in the quest description.
