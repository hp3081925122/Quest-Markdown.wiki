# 配置文件与命令说明

> 语言：[English](Configuration) | **中文**

## 通用配置（`config/quest_markdown-common.toml`）

### `[documents]`
| 配置项 | 默认值 | 取值范围 | 说明 |
|---|---|---|---|
| `docsDirectory` | `"config/quest_markdown/docs"` | 相对游戏目录路径或绝对路径 | 服务端读取 `.md` 文档与本地图片/GIF 资源的根目录。 |
| `autoCreateDocsDirectory` | `true` | `true` / `false` | 首次启动服务端时若文档目录不存在，是否自动创建并生成示例 `example.md`。 |
| `enableLanguageFallback` | `true` | `true` / `false` | 是否优先按客户端语言查找 `<docsDirectory>/<lang>/<path>`，缺失时依次回退 `en_us/` 与根目录。 |
| `maxDocumentBytes` | `262144`（256 KB） | `1024` – `4194304` | 单个 `.md` 文档允许读取与联机同步的最大字节数。 |
| `maxAssetBytes` | `4194304`（4 MB） | `16384` – `16777216` | 文档目录内单个本地图片/GIF（含 `.drawio.png`）允许读取与同步的最大字节数。 |
| `enableMathInVanillaDescriptions` | `true` | `true` / `false` | 是否允许在未使用外部 `.md` 的 FTB 原生任务描述行中直接渲染 `$...$` 与 `$$...$$` 数学公式。 |

### `[autoWindowWidth]`
| 配置项 | 默认值 | 取值范围 | 说明 |
|---|---|---|---|
| `enableAutoWindowWidth` | `true` | `true` / `false` | 是否按引用的 Markdown 文档内容自动计算并写入任务的最小窗口宽度（`min_width`）。同一文档签名仅自动写入一次，不覆盖作者手动调整；文档路径变化时会重新计算一次。 |
| `autoWindowMinWidth` | `240` | `200` – `1200` | 自动计算窗口宽度的下限（像素）。 |
| `autoWindowMaxWidth` | `460` | `240` – `1200` | 自动计算窗口宽度的上限（像素，运行时也会自动限制不超过玩家当前屏幕可用宽度）。 |

---

## 客户端配置（`config/quest_markdown-client.toml`）

### `[rendering]`
| 配置项 | 默认值 | 取值范围 | 说明 |
|---|---|---|---|
| `fontMode` | `SMOOTH_SYSTEM` | `SMOOTH_SYSTEM`、`MINECRAFT_UNIFORM`、`MINECRAFT_DEFAULT` | `SMOOTH_SYSTEM` 自动加载系统高清 TrueType/TTC 字体（Windows 微软雅黑 + Consolas，macOS 苹方/Menlo，Linux Noto Sans CJK/DejaVu）；`MINECRAFT_UNIFORM` 使用原版统一字体；`MINECRAFT_DEFAULT` 使用原版像素字体。 |
| `customFontPath` | `""` | `.ttf` / `.ttc` / `.otf` 路径 | 可选：手动指定正文字体文件（绝对路径或相对游戏目录路径），留空自动探测。 |
| `customBoldFontPath` | `""` | `.ttf` / `.ttc` / `.otf` 路径 | 可选：手动指定粗体/标题字体文件，留空自动探测。 |
| `customMonoFontPath` | `""` | `.ttf` / `.ttc` / `.otf` 路径 | 可选：手动指定等宽代码字体文件，留空自动探测。 |
| `smoothFontSize` | `10.5` | `7.0` – `18.0` | 平滑 TrueType 字体的基准渲染字号（GUI 像素）。 |
| `smoothFontOversample` | `4.0` | `2.0` – `6.0` | 平滑 TrueType 字体的超采样倍率，推荐 `4.0`。 |

---

## 命令说明

| 命令 | 权限要求 | 作用 |
|---|---|---|
| `/quest_markdown reload` | OP 2 级（Gamemaster） | 确保文档目录存在，并向所有在线客户端广播重载包，清空文档/图片/GIF/字体缓存并立刻刷新当前打开的任务面板。 |
