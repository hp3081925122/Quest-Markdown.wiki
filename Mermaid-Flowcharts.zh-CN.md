# Mermaid 流程图指南

> 语言：[English](Mermaid-Flowcharts) | **中文**

Quest Markdown 在外部 `.md` 文档中原生内置了 `mermaid` 代码块流程图渲染引擎，离线生成抗锯齿高清流程图并自适应缩放入任务详情页。

## 基础示例

````markdown
```mermaid
flowchart LR
    Start([开始制作]) --> Check{材料是否齐全?}
    Check -->|是| Craft[合成核心部件]
    Check -->|否| Gather[采集矿石]
    Gather -.-> Check
    subgraph 进阶阶段
        Craft ==> Upgrade[充能升级]
        Upgrade --> Done((任务完成))
    end
```
````

## 支持的语法

### 布局方向
首行使用 `flowchart <方向>` 或 `graph <方向>`：
- `LR`：从左到右
- `RL`：从右到左
- `TD` / `TB`：从上到下
- `BT`：从下到上

### 节点形状
| 语法 | 形状 |
|---|---|
| `A[文本]` | 直角矩形 |
| `A(文本)` | 圆角矩形 |
| `A([文本])` | 胶囊形（常用于开始/结束） |
| `A{文本}` | 菱形（常用于条件判断） |
| `A((文本))` | 圆形 |

### 连线与标签
| 语法 | 样式 |
|---|---|
| `A --> B` | 实线箭头 |
| `A -.-> B` | 虚线箭头（适合回环/分支跳转） |
| `A ==> B` | 粗高亮箭头（适合主干流程） |
| `A --- B` | 无箭头连线 |
| `A -->\|文字\| B` 或 `A -- 文字 --> B` | 带标签连线 |

### 子图分组（`subgraph`）
用虚线框与标题把阶段性步骤归为一组：

```mermaid
subgraph 阶段名称
    NodeA --> NodeB
end
```
