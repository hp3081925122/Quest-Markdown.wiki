# Markdown 与图片/GIF 语法

> 语言：[English](Markdown-Syntax) | **中文**

## 引用外部 Markdown 文档

在任意 FTB Quests 任务描述中单独添加一行引用标签：

```text
{quest_markdown:example.md}
{quest_markdown:chapters/chapter1/intro.md}
```

### 多语言目录自动回退
当通用配置 `enableLanguageFallback = true`（默认开启）时，中文客户端（`zh_cn`）请求 `guide.md` 会按以下顺序查找：
1. `<docsDirectory>/zh_cn/guide.md`
2. `<docsDirectory>/guide.md`

所有路径均被严格限制在配置的文档根目录内，防止越权访问上级目录。

---

## 支持的 Markdown 排版语法

| 元素 | 语法示例 | 说明 |
|---|---|---|
| 多级标题 | `# H1` ～ `###### H6` | 自适应字号与粗体渲染，`H1`/`H2` 附带底部分隔线 |
| 文字样式 | `**粗体**`、`*斜体*`、`***粗斜体***`、`~~删除线~~` | 系统字体模式下优先使用独立粗体字形 |
| 行内代码 | `` `config/quest_markdown-common.toml` `` | 等宽字体 + 圆角深色胶囊边框 |
| 颜色代码 | `&6金色 &a绿色 &b浅蓝` | 兼容 Minecraft / FTB `&` 颜色与样式码 |
| 引用块 | `> 提示：修改后重新打开任务即可生效！` | 左侧蓝色高亮条 + 柔和底色卡片 |
| 列表与清单 | `- 项目`、`1. 步骤`、`- [x] 已完成`、`- [ ] 未完成` | 支持缩进嵌套 |
| 代码块 | ```` ```java ... ``` ```` | 等宽字体展示，右上角显示语言标签 |
| 表格 | 标准 GFM 表格（支持 `:---`、`:---:`、`---:` 对齐） | 自动测算列宽并支持单元格内富文本与代码胶囊 |
| 分隔线 | `---` 或 `***` | 全宽柔和分割线 |
| 超链接 | `[访问 GitHub](https://github.com/...)` | 悬停高亮，左键点击打开 |

---

## 图片、资源包贴图与 GIF 动图

统一使用标准 Markdown 图片语法 `![说明文字](路径)`：

### 1. 文档目录本地图片与 GIF（联机自动同步）
将 `.png`、`.jpg`、`.jpeg`、`.gif` 或 `.drawio.png` 放入 `config/quest_markdown/docs/`。
相对路径会优先基于当前 `.md` 所在目录解析（支持 `../` 上级相对路径），找不到时再回退到 `docs/` 根目录：

```markdown
![结构图](images/crafting_tree.png)
![动图演示](../demo_anim.gif)
```

联机时客户端会按需向服务端拉取本地图片和 GIF，并按文件修改时间戳缓存（受 `maxAssetBytes` 上限保护）。

### 2. 直接引用资源包贴图（静态图与 GIF）
支持按命名空间或 `assets/` 路径直接引用原版或模组资源包中的贴图：

```markdown
![钻石块](assets/minecraft/textures/block/diamond_block.png)
![下界之星](minecraft:textures/item/nether_star.png)
![简写路径](minecraft:block/emerald_block)
```

### 3. 物品图标
直接渲染任意已注册物品的图标：

```markdown
![钻石镐](item:minecraft:diamond_pickaxe)
```

### GIF 动图播放
无论是本地 `docs/` 目录还是资源包中的多帧 GIF，模组都会完整解析透明通道、每帧延迟和 GIF disposal 帧合成规则，并在任务面板内流畅逐帧播放。

---

## 嵌入原生 FTB 任务描述组件（` ```ftb `）

使用 ` ```ftb `（别名 ` ```ftbq `、` ```ftbquests `）围栏块，即可在 Markdown 文档中直接复用 FTB Quests 原生解析器与原生控件（`QuestDescriptionField` 与 `ImageComponentWidget`），外观、悬停提示、点击交互以及与 **FTB Quest Enhance** 等其他 FTB 附属模组扩展保持 100% 一致：

````markdown
```ftb
{"text":"[点击跳转指定任务]","color":"gold","bold":true,"clickEvent":{"action":"change_page","value":"1111111111111111"},"hoverEvent":{"action":"show_text","contents":"点击打开目标任务"}}
[
  {"text":"多行 JSON 混排：","color":"gray"},
  {
    "text":"[悬停查看钻石剑 & 点击复制]",
    "color":"aqua",
    "underlined":true,
    "clickEvent":{"action":"copy_to_clipboard","value":"/say hello"},
    "hoverEvent":{"action":"show_item","contents":{"id":"minecraft:diamond_sword","count":1}}
  }
]
{image:minecraft:textures/item/nether_star.png width:32 height:32 align:center click_action:open_quest:1111111111111111}
&e原生 &aFTB &b颜色码 &r与翻译键
```
````

- **单行即一条**（直接从 FTB 任务描述复制粘贴即可使用），同时自动识别并合并跨行格式化的 JSON 对象/数组。
- **完整支持原生能力**：Raw JSON 的全部 `clickEvent`（`change_page`、`open_url`、`run_command`、`suggest_command`、`copy_to_clipboard`）与 `hoverEvent`（`show_text`、`show_item`、`show_entity`）、带点击动作的 `{image:...}`、`{text:...}`、翻译键、`&` 颜色样式码，以及挂载在 `QuestDescriptionField` / `ImageComponentWidget` 上的第三方附属功能（如 Quest Enhance 的思索、视频、表格等）。
- **编辑模式只读保护**：嵌入在 `.md` 内的原生控件在编辑模式下禁用右键/双击行编辑，避免误操作覆盖任务描述里的 `{quest_markdown:...}` 引用行。
- **关于 `{@pagebreak}`**：FTB 分页符由任务顶层描述预先切分，如需分页请直接在任务描述中写 `{quest_markdown:page1.md}` → `{@pagebreak}` → `{quest_markdown:page2.md}`。
