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
| 颜色代码 | `&6金色 &a绿色`、`&#FF8800暖橙色` | 兼容 Minecraft `&` 格式码与 FTB Library `&#RRGGBB` 真彩色 |
| 引用块与提示卡片 | `> 引用`、`> [!TIP] 标题` | 支持 `NOTE` / `TIP` / `IMPORTANT` / `WARNING` / `CAUTION` 彩色卡片 |
| 列表与清单 | `- 项目`、`1. 步骤`、`- [x] 已完成`、`- [ ] 待办` | 支持缩进嵌套与矢量复选框 |
| 按键胶囊与动态键位 | `<kbd>Shift</kbd>`、`{keybind:key.jump}` | 立体按键胶囊（动态键位随玩家设置自动更新） |
| 代码块 | ```` ```java ... ``` ```` | 等宽字体展示，右上角显示语言标签 |
| 表格 | 标准 GFM 表格（支持 `:---`、`:---:`、`---:` 对齐） | 自动测算列宽，支持单元格内富文本、行内物品与任务链接 |
| 分隔线 | `---` 或 `***` | 全宽柔和分割线 |
| 链接与 FTB 交互 | `[GitHub](https://...)`、`[[任务ID/2]]`、`[[item:diamond]]` | 支持网页、任务/页码跳转、物品/配方、复制/预填/指令/文档/悬停提示 |

---

## FTB 任务书专属语法与 ` ```ftb ` 原生组件块

所有面向 **FTB Quests / Minecraft** 的专属交互扩展——包括任务与指定页码跳转（`[[任务ID/页码]]`）、行内物品图标与 JEI/EMI 配方（`[[item:ID]]`）、`copy:` / `suggest:` / `command:` / `docs:` / `hover:` 交互协议、真彩色 `&#RRGGBB`、`<kbd>` / `{keybind:...}` 按键胶囊、Callout 提示卡片、图片尺寸/对齐/可点击跳转，以及用 **` ```ftb `** 原样包裹 FTB 编辑界面内容——均已整理至独立专题页：

- **[FTB 任务书专属语法与原生组件块](FTB-Quests-Syntax.zh-CN)**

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

### 图片尺寸、对齐与可点击图片
支持在路径后附加 `=WxH` / `=W` / `=xH` 缩放参数、`#left` / `#center` / `#right` 对齐参数，或使用 `[![说明](路径)](链接协议)` 绑定点击动作；完整示例见 [FTB 任务书专属语法与原生组件块](FTB-Quests-Syntax.zh-CN#5-图片尺寸缩放左中右对齐与可点击图片)。
