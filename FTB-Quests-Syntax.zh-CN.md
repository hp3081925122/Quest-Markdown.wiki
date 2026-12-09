# FTB 任务书专属语法与原生组件块

> 语言：[English](FTB-Quests-Syntax) | **中文**

本页汇总 **FTB Quest Markdown** 为 **FTB Quests / Minecraft** 专门适配的全部交互式 Markdown 语法，以及用于在 `.md` 中原样包裹 FTB 编辑界面内容的 **` ```ftb ` 原生组件块**。

---

## 1. 任务引用与指定页码跳转

无需手写 FTB 原生 JSON `change_page` 点击事件，可直接在 Markdown 中跳转到其他任务、链接任务、章节及指定页码（页码从 `1` 开始）。

下表中的 `55C9E55BF95DA6E8` 请替换为目标任务/章节的 16 进制 ID（编辑模式下右键任务或章节 → **复制 ID** 即可获取），`显示文字` 可替换为你想显示的任意中英文内容。

| 通用写法 | 示例 | 效果说明 |
|---|---|---|
| `[[<任务ID>]]` / `[[#<任务ID>]]` | `[[55C9E55BF95DA6E8]]` | 自动读取目标任务/章节的当前本地化标题，点击直接跳转 |
| `[[<任务ID>/<页码>]]` | `[[55C9E55BF95DA6E8/2]]` | 自动读取目标标题，点击直接跳转到第 `2` 页 |
| `[[<任务ID>\|<显示文字>]]` | `[[55C9E55BF95DA6E8\|网络接口]]` | 自定义显示文本（支持 `**加粗**`、`&` / `&#RRGGBB` 颜色码，在表格内不会误拆列） |
| `[[<任务ID>/<页码>\|<显示文字>]]` | `[[55C9E55BF95DA6E8/2\|**第 2 页指南**]]` | 自定义显示文本并跳转到第 `2` 页 |
| `[<显示文字>](#<任务ID>)` / `[<显示文字>](#<任务ID>/<页码>)` | `[网络接口](#55C9E55BF95DA6E8/1)` | 标准 Markdown 链接写法 |
| `[<显示文字>](quest:<任务ID>/<页码>)` / `ftbq:` | `[网络接口](quest:55C9E55BF95DA6E8/2)` | 显式协议写法（大小写不敏感） |
| `[](#<任务ID>)` / `[](quest:<任务ID>/<页码>)` | `[](#55C9E55BF95DA6E8/2)` | 空标签自动读取目标任务/章节标题 |

- **全控件生效**：段落、标题、引用块/提示卡片、列表项与表格单元格内均支持悬停提示与点击跳转。
- **悬停提示**：显示目标任务的当前本地化标题、目标页码（如有）以及所属章节名。
- **失效 ID 红字预警**：引用的任务/章节 ID 不存在时以珊瑚红色显示，并在悬停时提示未找到目标任务，方便整合包作者排查坏链。
- **不误伤普通文本**：简写 `[[...]]` 仅识别 8～16 位十六进制 ID，`[[1234]]`、`[[备注]]` 等普通双括号文本保持原样。

---

## 2. 行内物品图标、真实物品 Tooltip 与 JEI/EMI 查配方

支持直接在句子或表格单元格中嵌入迷你物品图标，鼠标悬停显示原版完整 `ItemStack` 提示框，左键点击自动调用 FTB Quests 内置 `RecipeModHelper` 打开 JEI / EMI / REI 配方。

原版物品可省略 `minecraft:` 命名空间（例如 `diamond_sword` 会自动补全为 `minecraft:diamond_sword`）。

| 通用写法 | 示例 | 效果说明 |
|---|---|---|
| `[[item:<物品ID>]]` | `[[item:minecraft:diamond_sword]]` | 迷你图标 + 自动本地化物品名 + 真实物品 Tooltip + 点击查配方 |
| `[[item:<物品ID>\|<显示文字>]]` | `[[item:diamond\|**璀璨钻石**]]` | 迷你图标 + 自定义文字（在表格内不会误拆列） |
| `[<显示文字>](item:<物品ID>)` | `[下界之星](item:nether_star "凋灵掉落")` | 迷你图标 + 自定义文字 + 物品 Tooltip（可附带自定义补充说明）+ 点击查配方 |
| `[](item:<物品ID>)` | `[](item:minecraft:emerald)` | 空标签自动解析为「迷你图标 + 物品本地化名称」 |
| `![alt](item:<物品ID>)` *(行内使用)* | `准备 ![钻石](item:diamond) 与铁锭` | 仅绘制行内迷你物品图标（非常适合表格列），悬停看物品、点击查配方 |
| `[<显示文字>](recipe:<物品ID>)` / `jei:<物品ID>` | `[查看合成](recipe:diamond_pickaxe)` | 纯文字链接（不带图标），悬停看物品 Tooltip，点击直达 JEI/EMI 配方 |

- 若物品 ID 未注册或拼写错误，会自动显示珊瑚红色 `#物品ID` 并提示未找到物品。

---

## 3. 交互式点击协议与自定义悬停提示

以下协议均可在段落、标题、引用块/提示卡片、列表项、表格与可点击图片中直接使用：

| 功能 | 写法示例 | 效果说明 |
|---|---|---|
| **点击复制文本** | `[复制定位指令](copy:/locate structure #minecraft:village)` | 左键复制到剪贴板（别名 `clipboard:`），悬停提示会短暂反馈“已复制到剪贴板” |
| **预填聊天栏指令** | `[填入传送指令](suggest:/tp ~ ~10 ~)` | 打开聊天输入框并预填文本（比直接执行更安全） |
| **执行指令** | `[执行命令](command:/say hello)` | 调用 FTB Library 原生指令执行 |
| **打开模组文档** *(1.21.1+ / 26.1.2+)* | `[打开 AE2 指南](docs:ae2:me_network)` | 调用 FTB Quests `SHOW_DOCS` 打开 GuideME / Patchouli / FTB Docs 页面 |
| **自定义点击事件** | `[触发事件](custom:modid:event_id)` | 派发 FTB Library `CustomClickEvent` |
| **纯文本悬停说明** | `[专业术语](hover:第一行解释\n&e第二行高亮说明)` | 仅悬停显示格式化提示（支持 `\n` 换行与 `&` / `&#RRGGBB` 颜色码），点击不跳转 |
| **标准锚点悬停** | `[专业术语](# "详细解释文本")` | 标准 Markdown 风格纯悬停写法 |
| **链接附加悬停说明** | `[打开官网](https://example.com "点击访问项目主页")` | 悬停时在网址上方展示自定义说明 |

> `copy:`、`clipboard:`、`suggest:`、`command:`、`hover:` 这类自由内容协议会自动保留其中的空格、引号与成对括号（例如 `[复制 JSON](copy:/tellraw @a {"text":"hi"})` 不会被截断）。

---

## 4. 真彩色 `&#RRGGBB`、按键胶囊、动态键位、提示卡片与清单复选框

### 十六进制真彩色 `&#RRGGBB`
除原版 `&0`～`&f` 颜色码外，现已原生兼容 FTB Library 的 6 位真彩色语法：

```markdown
&#FF8800暖橙色文字&r 与 &#38BDF8天蓝色文字&r！
```

### 按键胶囊与玩家动态按键绑定
- **静态按键胶囊**：`<kbd>Shift</kbd> + <kbd>右键</kbd>` 会绘制带立体底边的键盘按键胶囊。
- **动态按键绑定**：`{keybind:key.jump}` 或 `{key:key.ftbquests.quests}` 会按玩家在 Minecraft 按键设置里的当前键位实时显示，改键后自动同步更新。

### GitHub / Obsidian 风格 Callout 提示卡片
在引用块首行写 `> [!类型]` 即可渲染带色条与浅底色的提示卡片（同行可附加自定义标题，留空则显示对应语言的默认标题）：

```markdown
> [!NOTE]
> 普通补充说明。

> [!TIP] 小技巧
> 悬停时按住 {keybind:key.sneak} 可查看更多细节。

> [!IMPORTANT]
> 推进主线前必须确认的关键前提。

> [!WARNING] 高温预警
> 反应堆未接通冷却液前切勿启动！

> [!CAUTION]
> 不可逆操作，请先备份存档。
```

### 任务清单复选框
标准 GFM 清单语法会绘制矢量绿色勾选框 / 未勾选框：

```markdown
- [x] 制作 [[item:minecraft:iron_pickaxe]]
- [ ] 挖掘 [[item:minecraft:diamond]] 并阅读 [[55C9E55BF95DA6E8/2]]
```

---

## 5. 图片尺寸缩放、左中右对齐与可点击图片

在 Markdown 图片语法中直接支持尺寸、对齐与点击跳转（对标原生 `{image:...}`）：

```markdown
![左对齐定宽定高](images/crafting.png =120x80#left)
![右对齐等比缩放](images/diagram.png =160#right "悬停说明")
![放大物品图标](item:minecraft:nether_star =48#center)

[![点击跳第2页](images/banner.png =200)](quest:55C9E55BF95DA6E8/2 "前往第 2 页")
[![点击查配方](item:minecraft:diamond_sword =36)](recipe:minecraft:diamond_sword)
```

- **尺寸参数**：支持 `=WxH`（指定宽高）、`=W`（按原图比例定宽）、`=xH`（按原图比例定高），且自动受面板可用宽度与最大高度限制。
- **对齐参数**：支持 `#left`（左对齐）、`#center`（默认居中）、`#right`（右对齐），图片与下方说明文字同步对齐。
- **可点击图片**：使用 `[![说明](图片)](链接协议)` 即可绑定任意交互动作（任务/页码跳转、配方、复制、预填、指令、文档、网页或悬停提示）；单独的 `item:` 物品图同样支持悬停看物品 Tooltip 与点击查配方。

---

## 6. 用 ` ```ftb ` 包裹 FTB 原生编辑界面内容

如果你希望把 **FTB Quests 原生任务描述编辑界面里能写的所有内容** 原封不动搬进 Markdown 文档——例如带复杂 NBT / DataComponents 的 Raw JSON `show_item`、`show_entity`、原生 `{image:...}`、`{text:...}`、原版翻译键，或者其他 FTB 附属模组（如 **FTB Quest Enhance** 的思索场景、视频、增强组件）挂载在原生描述控件上的功能——只需使用 **` ```ftb `**（别名 ` ```ftbq `、` ```ftbquests `）围栏块包裹即可。

模组会直接调用 FTB Quests 原生解析器与原生控件（`QuestDescriptionField` 与 `ImageComponentWidget`）渲染，外观、悬停提示、点击效果以及第三方附属兼容保持 **100% 一致**：

````markdown
```ftb
{"text":"[复杂附魔物品示例]","color":"aqua","bold":true,"hoverEvent":{"action":"show_item","contents":{"id":"minecraft:diamond_sword","count":1}}}
[
  {"text":"多行格式化 JSON：","color":"gray"},
  {
    "text":"[悬停查看并点击复制]",
    "color":"gold",
    "underlined":true,
    "clickEvent":{"action":"copy_to_clipboard","value":"/say hello"},
    "hoverEvent":{"action":"show_text","contents":"点击复制指令"}
  }
]
{image:minecraft:textures/item/nether_star.png width:32 height:32 align:center click_action:open_quest:1111111111111111}
&e原生 &aFTB &b颜色码 &r与翻译键
```
````

### 使用说明与边界
- **单行即一条**：直接从 FTB 任务描述编辑器里复制粘贴即可生效；同时也支持把多行缩进格式化的 JSON 对象/数组（`{...}` / `[...]`）自动合并为一条。
- **完整复用原生与第三方附属能力**：支持全部 Raw JSON `clickEvent` / `hoverEvent`、`{image:...}`、`{text:...}`、翻译键，以及挂载在 `QuestDescriptionField` / `ImageComponentWidget` 上的第三方扩展（如 **FTB Quest Enhance**）。
- **如何选用原生 MD 语法与 ` ```ftb `**：常规的任务/页码跳转（`[[ID/2]]`）、物品展示与查配方（`[[item:id]]`）、复制/指令/悬停提示、提示卡片和可点击图片，推荐直接写上文的原生 MD 语法，更简洁易维护；只有需要复杂 NBT/组件的 `show_item`、`show_entity` 或第三方 FTB 附属专用语法时，再放入 ` ```ftb ` 包裹。
- **编辑模式只读保护**：嵌入在 `.md` 内的原生控件在编辑模式下禁用右键/双击行编辑，不会误覆盖任务描述里的 `{quest_markdown:...}` 引用行。
- **关于 `{@pagebreak}`**：FTB 分页符由任务顶层描述预先索引；如需分页，请在任务描述顶层按 `{quest_markdown:page1.md}` → `{@pagebreak}` → `{quest_markdown:page2.md}` 拆分。
