# 示例：一个标签的中英双语修正

## 输入（部分）

- 原图：一张横坐标标签写作「Temperature (K)」的曲线图；
- 目标标签：纵坐标标签，原文字「Specific Capacity (mAh/g)」；
- 给定准确文字/对照表：纵坐标应为「比容量 Specific Capacity (mAh·g⁻¹)」，要求**中英双语**；
- 字体要求：与横坐标一致的无衬线字体，字号不超横坐标字号。

## 处理

| 步骤 | 动作 |
|-|-|
| 文字 | 用给定文本「比容量 Specific Capacity (mAh·g⁻¹)」，注意单位写成 mAh·g⁻¹（中点 + 上标 -1），不自行翻译 |
| 语言版本 | 中英双语（中文「比容量」+ 英文「Specific Capacity (mAh·g⁻¹)」） |
| 排版 | 中文在上、英文在下分两行；或同一行「比容量 / Specific Capacity (mAh·g⁻¹)」；换行点在词组边界，不断开单位 |
| 位置 | 纵坐标标签旋转 -90°，位于坐标轴外侧，不遮挡数据曲线 |
| 非目标 | 横坐标「Temperature (K)」、数据曲线、图例一律不动 |

## 生图模型改图指令要点

> 仅修改纵坐标文字标签，其余图形、曲线、横坐标、图例保持像素级不变。纵坐标标签改为中英双语两行：「比容量」在上、「Specific Capacity (mAh·g⁻¹)」在下，单位严格写作 mAh·g⁻¹，字号与横坐标一致，沿纵轴外侧 -90° 排布，不遮挡数据点。

## 核对（label_check 一条）

```
label: 纵坐标标签
expected: 比容量 / Specific Capacity (mAh·g⁻¹)
language: bilingual
status: fixed（原为 Specific Capacity (mAh/g)，已改为给定中英双语 + 规范单位）
```

要点：单位写法按给定文本精确到「·」与上标「-1」；语言版本按案例要求（双语）而非按提示词语言；不删「Specific Capacity」等科学限定语；非目标图形零改动。
