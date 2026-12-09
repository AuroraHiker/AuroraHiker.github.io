---
title: RNA-seq基因表达矩阵分析实战(2)——火山图与模块化编程
tags:
  - 转录组数据分析
  - Python 入门
series: RNA-seq基因表达矩阵分析实战
categories:
  - RNA-seq基因表达矩阵分析实战
author: AuroraHiker
date: 2026-12-02 11:00:00
---

本系列上期博客 {% post_link RNA-seq基因表达矩阵分析实战-1-——准备阶段 %} 完成了准备工作，介绍了数据详情和下载方式。这篇我们继续使用示例数据 `fission_volcano.csv` 整理和可视化差异表达结果。先来看一个具体问题：**与 0 分钟相比，野生型裂殖酵母在 15 分钟时有哪些基因表达升高，又有哪些基因表达降低？**

火山图是展示组间差异的常用方法，可以同时呈现基因表达变化的方向、幅度和统计显著性，帮助我们快速了解不同样本组之间的差异。接下来，将从数据整理开始，绘制单组，并逐步美化、补充图中信息。学完后，大家可以根据自己的分组和分析结果调整代码，制作适用于课题汇报或后续分析的图表。

--- 

## 1. 数据准备与预处理

### 1.0 差异表达基因的评价指标

如果一个基因在 15 分钟时的表达量高于 0 分钟，能否直接将其标记为“上调基因”？要回答这个问题，需要明确两点：

1. **效应量**：表达变化幅度有多大；
2. **显著性**：该变化由随机因素或误差引起的概率有多大。

假设两个基因的标准化表达量分别从 10 升至 20、从 1000 升至 1010。二者都增加了 10，但前者表达量翻倍，后者仅增加约 1%。由于不同基因的绝对表达水平可能相差很大，采用变化倍数（fold change，FC）作为效应量，更能反映一个基因相对于自身起始水平的变化幅度，通常以变化翻倍作为筛选指标，即 `|log2(FC)| >= 1` 。

以 `15min_vs_0min` 为例，FC 可理解为 15 分钟时表达水平与 0 分钟时表达水平之比：FC = 2 表示表达量升至起始水平的两倍，FC = 0.5 表示降至起始水平的一半。结果表中的 `log2FoldChange` 是 DESeq2 基于各重复样本并结合实验设计估计得到的对数倍数变化<a href="#fn1" id="fnref1" role="doc-noteref"><sup>1</sup></a>。以 log2(FC) 绘图，既能直观表现效应量，又能在一定程度上压缩坐标尺度，并可通过正负号指示变化方向。

即使两个基因的表达量都升到了起点的两倍，支持这一变化的证据也可能不同。若一个基因在各重复样本中表达较稳定，而另一个基因在重复间波动很大，后者的效应量差异更可能由随机因素或误差引起。DESeq2 会将这种不确定性纳入统计检验。结果表中的原始 P 值（`pvalue`）回答的是：**假设这个基因在两个时间点之间确实没有表达差异，按照所用模型，观察到当前或更极端检验统计量的概率有多大？** P 值越小，说明随机误差导致该效应（或更极端效应）的概率越低，观察到的差异更可能反映真实的表达变化，因而具有生物学意义的可能性越大。这一统计检验被称为显著性检验，筛选阈值通常是： `pvalue < 0.05`。

然而，转录组分析通常一次检验成千上万个基因，偶然出现小 P 值的机会也随之增加。例如，假设 1,000 个基因均无真实差异，仅以原始 `pvalue < 0.05` 筛选，平均仍可能选出约 50 个假阳性基因。

因此，在**每个比较组内**，采用 Benjamini–Hochberg 方法对多个基因的 P 值进行校正，以控制假阳性，校正结果保存在 `padj` 列。以 `padj < 0.05` 判定显著，目标是将**错误发现率**（FDR）控制在 5% 水平。这里的 5% 描述的是长期平均而言，显著结果中假阳性所占的比例。单个基因的 `padj` 也应结合整批检验解读<a href="#fn2" id="fnref2" role="doc-noteref"><sup>2</sup></a>。

转录组分析中，一种常见的做法是同时要求 **`padj < 0.05` 且 `|log₂FC| ≥ 1`**。这两个阈值各有用途。前者为多重检验选定了 5% 的 FDR 控制水平，后者要求估计的表达量至少升到参照组的两倍，或降到参照组的一半及以下。“两倍”便于解释和展示，具体研究仍可根据所关注的变化幅度调整。

明确评价指标与筛选阈值后，接下来用 Python 把示例数据整理成可以直接绘图的数据。

### 1.1 数据概况

首先导入本篇会用到的 Python 模块，工作区此前已部署好，`fission_volcano.csv` 放在 `RNA-seq/data/` 下，以 `RNA-seq` 为当前工作目录，依次运行下文代码导入数据并查看概况。

```python
from pathlib import Path
import numpy as np
import pandas as pd

df = pd.read_csv(Path("data") / "fission_volcano.csv")
cols = ["gene_id", "comparison", "log2FoldChange", "padj"]
print(df.groupby("comparison", sort=False).size())
print(df.head())
```

输出结果如下：

各比较组涉及到的基因数（行数）：

| comparison        | value |
|-------------------|-------|
| 15min_vs_0min     | 7039  |
| 30min_vs_0min     | 7039  |
| 60min_vs_0min     | 7039  |
| 120min_vs_0min    | 7039  |
| 180min_vs_0min    | 7039  |

数据框的前五行：

| index | gene_id     | comparison    | baseMean  | log2FoldChange | lfcSE    | stat     | pvalue   | padj    |
|-------|-------------|---------------|-----------|----------------|----------|----------|----------|---------|
| 0     | SPAC212.11  | 15min_vs_0min | 10.570706 | 1.461639       | 0.625370 | 2.337241 | 0.019427 | 0.058154 |
| 1     | SPAC212.09c | 15min_vs_0min | 52.952174 | 0.486514       | 0.373493 | 1.302605 | 0.192710 | 0.335226 |
| 2     | SPNCRNA.70  | 15min_vs_0min | 0.061180  | 0.000000       | 5.267649 | 0.000000 | 1.000000 | NaN     |
| 3     | SPAC212.12  | 15min_vs_0min | 0.582599  | 1.323127       | 3.617397 | 0.365768 | 0.714538 | NaN     |
| 4     | SPAC212.04c | 15min_vs_0min | 21.006571 | -0.284344      | 0.546289 | -0.520502| 0.602714 | 0.733107 |

以第一行 `SPAC212.11` 为例，它的比较组名称是 `15min_vs_0min`，因此这一行记录的是该基因在 15 分钟相对于 0 分钟的结果。该基因也会出现在其余 4 组比较中，每组比较均有各自的差异倍数和校正 P 值；因此，5 组比较应各有 7,039 行。

### 1.2 绘图数据提取

火山图通常以实验组 vs 控制组的基因表达倍数 log2 值为横轴、显著性 −log10 值为纵轴，本质上是一张散点图。绘制散点图需要知道每个点的横、纵坐标；如果还要标注特定基因，则需保留基因 ID。示例数据 CSV 已包含 DESeq2 计算好的各比较组差异倍数与显著性。若要展示与 0 分钟相比，野生型裂殖酵母在 15 分钟时的基因表达差异，只需整理 `15min_vs_0min` 比较组的数据来绘制火山图。

绘图的横坐标可以直接使用表中的 `log2FoldChange`。纵坐标由`padj`列取以 10 为底的负对数得到。绘图前先按比较组筛选，并只保留横、纵坐标均可计算的记录：

```python
# 设置用于绘图的组
comparison = "15min_vs_0min"

plot_df = (
    df.loc[df["comparison"] == comparison, cols] # 抽取指定比较组的行
      .dropna(subset=["log2FoldChange", "padj"]) # 去掉筛选阈值是na的行
      .copy()
)
# 极少数 padj 可能因下溢为 0，−log10(0) = inf，绘图前需兜底
# np.finfo(float).tiny 是双精度浮点数能表示的最小正规格化数
# Series.clip(lower=x)：小于 lower 的值替换为 lower，大于等于 lower 的值原样保留
plot_df["neg_log10_padj"] = -np.log10(plot_df["padj"].clip(lower=np.finfo(float).tiny)) 

# 输出： 15min_vs_0min 可绘制基因数：6460 / 7039
print(f"{comparison} 可绘制基因数：{len(plot_df)} / {df['comparison'].eq(comparison).sum()}")
```

数据预处理阶段通过以下步骤提取了用于绘图的数据框`plot_df`：

1. 先筛选比较组，避免把其他时间点的记录混入同一张火山图；

2. 只保留 `log2FoldChange` 与 `padj` 都非空的记录。示例表中有些基因的 `padj` 为空，例如低表达基因可能在 DESeq2 的独立过滤中被排除；这些记录仍保留在原表 `df` 中，只是不进入绘图；

3. 对 `padj` 做下限裁剪，防止极小 P 值下溢为 0 时 `−log10(0)` 变成无穷大，导致坐标轴 bug。

需要强调的是，这一步保留所有可绘制的点。这样图中仍能展示变化较小或统计证据较弱的基因。

### 1.3 标记筛选阈值

基于 1.0 对筛选指标的介绍，本系列博客采取上下调基因的常用筛选阈值，如下所示：

| 图中标记 | 校正 P 值 | 表达变化 |
| --- | --- | --- |
| 上调 | `padj < 0.05` | `log2FoldChange ≥ 1` |
| 下调 | `padj < 0.05` | `log2FoldChange ≤ −1` |
| 未观测到显著变化 | 未同时满足上述显著性与幅度条件 | 保留在图中作为参照 |

我们的需要在绘图数据框创建一个新列，用于储存分类标签：

```python
padj_cutoff = 0.05
lfc_cutoff = 1
significant = plot_df["padj"] < padj_cutoff

plot_df["direction"] = "unknown"
plot_df.loc[significant & (plot_df["log2FoldChange"] >= lfc_cutoff), "direction"] = "up"
plot_df.loc[significant & (plot_df["log2FoldChange"] <= -lfc_cutoff), "direction"] = "down"

plot_df.to_csv(
    "./result/" + f"fission_volcano_{comparison}_classified.csv",
    index=False,
)
```

最终的绘图数据框效果如下表所示:

| index | gene_id | comparison | log2FoldChange | padj | neg_log10_padj | direction |
|---:|---|---|---:|---:|---:|---|
| 0 | SPAC212.11 | 15min_vs_0min | 1.461639 | 0.058154 | 1.235421 | unknown |
| 1 | SPAC212.09c | 15min_vs_0min | 0.486514 | 0.335226 | 0.474662 | unknown |
| 2 | SPAC212.04c | 15min_vs_0min | -0.284344 | 0.733107 | 0.134832 | unknown |
| 3 | SPAC212.01c | 15min_vs_0min | -1.889785 | 0.567128 | 0.246319 | unknown |
| 4 | SPNCRNA.601 | 15min_vs_0min | -0.006020 | 0.997074 | 0.001273 | unknown |

至此就完成了第一组绘图数据，我们可以把上述步骤做成一个循环，分别制作 5 组绘图数据并保存：

```python
from pathlib import Path

import numpy as np
import pandas as pd

df = pd.read_csv(Path("data") / "fission_volcano.csv")
cols = ["gene_id", "comparison", "log2FoldChange", "padj"]

padj_cutoff = 0.05
lfc_cutoff = 1

out_dir = Path("result")
out_dir.mkdir(parents=True, exist_ok=True)

for comparison in df["comparison"].drop_duplicates():
    plot_df = (
        df.loc[df["comparison"] == comparison, cols]
          .dropna(subset=["log2FoldChange", "padj"])
          .copy()
    )

    # padj 下溢为 0 时 −log10(0)=inf，裁剪到浮点最小正数兜底
    plot_df["neg_log10_padj"] = -np.log10(
        plot_df["padj"].clip(lower=np.finfo(float).tiny)
    )

    significant = plot_df["padj"] < padj_cutoff
    plot_df["direction"] = "unknown"
    plot_df.loc[significant & (plot_df["log2FoldChange"] >= lfc_cutoff), "direction"] = "up"
    plot_df.loc[significant & (plot_df["log2FoldChange"] <= -lfc_cutoff), "direction"] = "down"

    out_path = out_dir / f"fission_volcano_{comparison}_classified.csv"
    plot_df.to_csv(out_path, index=False)

    print(f"{comparison}: {len(plot_df)} 个可绘制基因 -> {out_path}")

# 输出
# 15min_vs_0min: 6460 个可绘制基因 -> result\fission_volcano_15min_vs_0min_classified.csv
# 30min_vs_0min: 6460 个可绘制基因 -> result\fission_volcano_30min_vs_0min_classified.csv
# 60min_vs_0min: 6200 个可绘制基因 -> result\fission_volcano_60min_vs_0min_classified.csv
# 120min_vs_0min: 6070 个可绘制基因 -> result\fission_volcano_120min_vs_0min_classified.csv
# 180min_vs_0min: 5940 个可绘制基因 -> result\fission_volcano_180min_vs_0min_classified.csv
```

## 2. 火山图绘制

前面已经把 `15min_vs_0min` 比较组整理成 `result/fission_volcano_15min_vs_0min_classified.csv`。本节基于这张表，用 `matplotlib` 模块绘制火山图，并以此为例简要介绍散点图的常见美化方式；更系统的绘图教程见 {% post_link 从零开始学Python绘图：用鸢尾花数据集掌握柱状图美化全流程 %}。

### 2.1 基础火山图绘制

先读入分类表，并用字典为三个标签指定固定颜色。代码绘图中通常用十六进制颜色编号指定具体颜色，这样比写颜色名称更精确，也便于统一配色。

```python
# 调用绘图相关的包
from pathlib import Path
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

comparison = "15min_vs_0min"

plot_df = pd.read_csv(
    Path("result") / f"fission_volcano_{comparison}_classified.csv"
)
# 用十六进制色值固定三类点的颜色
colors = {"up": "#d62728", "down": "#1f77b4", "unknown": "#c7c7c7"}
```

按 `direction` 分组,逐层绘制绘制火山图：

```python
# 创建图片并设置大小(长,宽)
fig, ax = plt.subplots(figsize=(7, 6))

for direction, sub in plot_df.groupby("direction"):
    ax.scatter(
        sub["log2FoldChange"],
        sub["neg_log10_padj"],
        s=12,                    # 点大小
        c=colors[direction],     # 按direction列（标签）分组取色
        alpha=0.7,               # 半透明，缓解重叠
        linewidths=0,            # 去掉点边框
        label=direction          # 按direction列显示图例
    )
```

![基础火山图效果展示](./转录组数据分析/简单火山图.png)

### 2.2 绘图风格美化

常用绘图风格参数及功能如下。可按需调整，也可以多试几组参数对比效果：

```python
# 设置绘图风格
plt.rcParams.update({
    'font.family': 'Times New Roman',   # 字体设置
    'font.weight': 'bold',
    'axes.labelweight': 'bold',
    'axes.titleweight': 'bold',
    "font.size": 16,                 # 基础字号
    "axes.labelsize": 16,            # 轴标签字号
    "xtick.labelsize": 14,           # X轴刻度字号
    "ytick.labelsize": 14,           # Y轴刻度字号
    "legend.fontsize": 14,           # 图例字号
    # 刻度线设置
    'xtick.minor.size': 3,              # 关闭次要刻度
    'ytick.minor.size': 3,
    'xtick.major.size': 6,              # 主刻度长度
    'ytick.major.size': 6,
    'xtick.major.width': 1,           # 主刻度粗细
    'ytick.major.width': 1,
    'xtick.minor.width': 1,           # 次刻度粗细
    'ytick.minor.width': 1,
    # 坐标轴与边框设置
    'axes.grid': False,                 # 关闭网格线
    'axes.edgecolor': 'gray',          # 轴线颜色
    'axes.linewidth': 1,              # 轴线粗细
    'axes.spines.left': True,           # 显示所有边框
    'axes.spines.right': True,
    'axes.spines.top': True,
    'axes.spines.bottom': True,
    'mathtext.default' : 'it',          # 允许使用数学表达式
    'mathtext.fontset': 'stix',      # 设置数学公式字体为stix，类似于 Times New Roman
    # 其他设置
    'axes.unicode_minus': False         # 解决负号显示问题
})
```
> 需要说明的是，rcParams 是全局设置，一旦运行，后续所有图都会沿用这套风格。如果只想对当前图生效，可在绘图结束后用 plt.rcdefaults() 恢复默认值，或在脚本开头先备份 plt.rcParams 再按需还原。

![调整绘图风格后的基础火山图](./转录组数据分析/调整绘图风格后的基础火山图.png)

### 2.3 火山图美化

#### 2.3.1 调整坐标轴范围

基础火山图有一个容易被忽略的问题：`matplotlib` 默认按数据的最小值到最大值自动缩放坐标轴，于是 x 轴并不以 0 为中心。如果上调基因的最大 `log2FC` 是 8、下调基因最小只有 −3，横轴就会偏向正方向，左右两侧的阈值线看起来一长一短，读者容易误判变化的对称性。

火山图横轴表达的是"上调 / 下调"的方向性，天然应以 0 为对称中心。做法是先取正负两侧绝对值的最大值，再让左右范围对称：

```python
xmax = max(
    abs(plot_df["log2FoldChange"].min()),
    abs(plot_df["log2FoldChange"].max()),
)
ax.set_xlim(-xmax * 1.1, xmax * 1.1)
```

> `1.1` 是留白系数，避免最边缘的点紧贴边框。这样 0 一定落在横轴正中，log2FC = ±1 两条阈值线到中线的距离也相等。

纵轴则通常从 0 开始，因为 `−log10(padj)` 恒为非负，从 0 起画才能正确表达"显著性从无到有"的量级：

```python
ax.set_ylim(0, plot_df["neg_log10_padj"].max() * 1.1)
```

![坐标轴范围调整的火山图](./转录组数据分析/坐标轴范围固定的火山图.png)

坐标轴范围通常是最先需要确定的优化项：后续的阈值线、文字标注、目标基因定位都需要读取 ax.get_xlim()/ax.get_ylim() 来定位。只有先把范围固定下来，其他元素的位置才能保持稳定。

#### 2.3.2 画阈值线

用虚线标注上调/下调基因的筛选阈值，可以让图面更直观地传达分组依据：

```python
padj_cutoff = 0.05
lfc_cutoff = 1

# 竖线
ax.axvline(lfc_cutoff, color="black", ls="--", alpha=0.5, lw=1)
ax.axvline(-lfc_cutoff, color="black", ls="--", alpha=0.5, lw=1) 
# 横线
ax.axhline(-np.log10(padj_cutoff), color="black", ls="--", alpha=0.5, lw=1)
```

为了让读者明确辅助线的含义，可以添加标识文字。文字要紧贴线条放置，并且务必先确定坐标范围、再放文字，否则文字可能落到最终图面之外：

```python
# 确定坐标轴范围
x_min, x_max = ax.get_xlim()
y_min, y_max = ax.get_ylim()

# 根据坐标轴范围和辅助线位置,添加标识文字
ax.text(lfc_cutoff + 0.05, y_max * 0.9, f"log2FC = {lfc_cutoff}",
        fontsize=10, ha="left", va="top")
ax.text(-lfc_cutoff - 0.05, y_max * 0.9, f"log2FC = -{lfc_cutoff}",
        fontsize=10, ha="right", va="top")
ax.text(x_max * 0.9, -np.log10(padj_cutoff) + 0.05, f"padj = {padj_cutoff}",
        fontsize=10, ha="right", va="bottom")
```

![增加辅助线的基础火山图](./转录组数据分析/增加辅助线的基础火山图.png)

#### 2.3.3 标识目标基因

在火山图中高亮靶基因，能让读者更直观地了解这些基因的表达变化：

```python
# 以这些基因为例
targetname = ["SPAC212.11", "SPAC212.01c"]

targets = plot_df[plot_df["gene_id"].isin(targetname)]

texts = []
for _, row in targets.iterrows():
    ax.scatter(
        row["log2FoldChange"], row["neg_log10_padj"],
        c="#9467bd", s=30, edgecolors="black", linewidth=1.5, zorder=5,
    )
    texts.append(ax.text(
        row["log2FoldChange"]+0.5, row["neg_log10_padj"],
        row["gene_id"], fontsize=10, alpha=0.8
    ))
```
![标识靶基因的火山图](./转录组数据分析/标识靶基因的火山图.png)

当两个目的基因的散点过于接近时，文字标识会相互遮挡，此时可以在代码末尾加入自动避让：

```python
from adjustText import adjust_text

if texts:
    adjust_text(texts, arrowprops=dict(arrowstyle="-", color="gray", alpha=0.5))
```

![文字避让的标识靶基因火山图](./转录组数据分析/文字避让的标识靶基因火山图.png)

## 3. 封装火山图绘制函数

基于前两节的内容,可以做出一份通用的火山图模板,将这份模板封装为函数,可以增加复用效率:

```python
from typing import List, Optional, Tuple
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from adjustText import adjust_text


def plot_volcano(
    file: str,
    outputname: str,
    title: str,
    fdr_lim: float = 0.05,
    log2FoldChange_lim: float = 1.0,
    colors: Optional[dict] = None,
    targetname: Optional[List[str]] = None,
    label_targets: bool = True,
    id_col: str = "id",
    padj_floor: float = 1e-49,
    figsize: Tuple[float, float] = (12, 10),
    dpi: int = 300,
    save: bool = True,
):
    """
    绘制差异表达火山图。

    分类有三档：Up-regulated / Down-regulated / Not significant，
    默认分别对应的红、蓝、灰三色。

    参数表
    ----
    file : str
        绘图数据的 csv 路径，需包含 id_col、'log2FoldChange'、'padj' 三列。
    outputname : str
        输出文件名（省略后缀），输出目录需已存在。
    title : str
        图形标题。
    fdr_lim : float, default 0.05
        padj 显著性阈值。
    log2FoldChange_lim : float, default 1.0
        log2FoldChange 筛选阈值的绝对值。
    colors : dict, optional
        可用键：'up'、'down'、'ns'、'target'。未提供的键使用默认配色。
    targetname : list of str, optional
        需要高亮并标注的基因 id 列表。
    label_targets : bool, default True
        是否为目标基因加文字标签（自动调用 adjustText 避让）。
    id_col : str, default 'id'
        基因 id 所在列名。
    padj_floor : float, default 1e-49
        padj 下限，防止 -log10 溢出。
    figsize / dpi / save :
        图形尺寸、导出分辨率、是否保存。如果不保存，outputname 填空字符串

    返回
    ----
    fig, ax
    """
    # ---------- 1. 配色 ----------
    default_colors = {
        "up":     "#e64b35",   # 红
        "down":   "#3c5488",   # 蓝
        "ns":     "gray",      # 灰
        "target": "#9467bd",   # 目标基因高亮
    }
    colors = {**default_colors, **(colors or {})}

    # ---------- 2. 读取与清洗 ----------
    df = pd.read_csv(file,)

    df_clean = df.copy()
    finite_lfc = df_clean.loc[np.isfinite(df_clean["log2FoldChange"]), "log2FoldChange"]
    max_fc, min_fc = finite_lfc.max(), finite_lfc.min()
    df_clean["log2FoldChange_clean"] = df_clean["log2FoldChange"].replace(
        [np.inf, -np.inf], [max_fc + 1, min_fc - 1]
    )
    df_clean["padj_clean"] = df_clean["padj"].clip(lower=padj_floor)
    df_clean["neg_log10_padj"] = -np.log10(df_clean["padj_clean"])

    # ---------- 3. 三档分类 ----------
    padj_ok = df_clean["padj"] < fdr_lim
    lfc = df_clean["log2FoldChange_clean"]
    df_clean["DE_status"] = "Not significant"
    df_clean.loc[padj_ok & (lfc >=  log2FoldChange_lim), "DE_status"] = "Up-regulated"
    df_clean.loc[padj_ok & (lfc <= -log2FoldChange_lim), "DE_status"] = "Down-regulated"

    print("\n差异表达基因统计:")
    print(df_clean["DE_status"].value_counts())

    status_style = {
        "Up-regulated":    dict(c=colors["up"],   alpha=0.5, label="Up-regulated"),
        "Down-regulated":  dict(c=colors["down"], alpha=0.5, label="Down-regulated"),
        "Not significant": dict(c=colors["ns"],   alpha=0.3, label="Not significant"),
    }

    # ---------- 4. 散点 ----------
    fig, ax = plt.subplots(figsize=figsize)
    for status, style in status_style.items():
        mask = df_clean["DE_status"] == status
        if not mask.any():
            continue
        ax.scatter(
            df_clean.loc[mask, "log2FoldChange_clean"],
            df_clean.loc[mask, "neg_log10_padj"],
            s=15, **style,
        )

    # ---------- 5. 固定坐标轴范围----------
    xmax = max(abs(lfc.min()), abs(lfc.max())) or 1.0
    ax.set_xlim(-xmax * 1.1, xmax * 1.1)   # x 轴对称
    ax.set_ylim(0, df_clean["neg_log10_padj"].max() * 1.1)  # y 从 0 起

    # ---------- 6. 阈值线----------
    ax.axvline( log2FoldChange_lim, color="black", ls="--", alpha=0.5, lw=1)
    ax.axvline(-log2FoldChange_lim, color="black", ls="--", alpha=0.5, lw=1)
    ax.axhline(-np.log10(fdr_lim),  color="black", ls="--", alpha=0.5, lw=1)

    # ---------- 7. 阈值文字----------
    _, x_max = ax.get_xlim()
    _, y_max = ax.get_ylim()
    ax.text( log2FoldChange_lim + 0.05, y_max * 0.9,
             rf"log$_2$(FC) = {log2FoldChange_lim}",
             fontsize=10, ha="left",  va="top")
    ax.text(-log2FoldChange_lim - 0.05, y_max * 0.9,
             rf"log$_2$(FC) = -{log2FoldChange_lim}",
             fontsize=10, ha="right", va="top")
    ax.text(x_max * 0.9, -np.log10(fdr_lim) + 0.05,
             f"adj P = {fdr_lim}",
             fontsize=10, ha="right", va="bottom")

    # ---------- 8. 目标基因高亮 + 自动避让----------
    handles, labels = ax.get_legend_handles_labels()
    if targetname:
        targets = df_clean[df_clean[id_col].isin(targetname)]
        target_scatter = None
        texts = []
        for _, row in targets.iterrows():
            target_scatter = ax.scatter(
                row["log2FoldChange_clean"], row["neg_log10_padj"],
                c=colors["target"], s=30, edgecolors="black",
                linewidth=1.5, zorder=5,
            )
            if label_targets:
                texts.append(ax.text(
                    row["log2FoldChange_clean"], row["neg_log10_padj"],
                    row[id_col], fontsize=11, alpha=0.85,
                ))
        if target_scatter is not None:
            handles.append(target_scatter)
            labels.append("Target gene")
        if texts:
            adjust_text(texts, ax=ax,
                        arrowprops=dict(arrowstyle="-", color="gray", alpha=0.5))

    # ---------- 9. 图例与标签 ----------
    ax.legend(handles, labels, loc="upper right", frameon=True, fancybox=True)
    ax.set_xlabel(r"log$_2$(Fold Change)", labelpad=10)
    ax.set_ylabel(r"-log$_{10}$(Adjusted p-value)", labelpad=10)
    ax.set_title(title, fontsize=18, pad=10)

    plt.tight_layout()

    # ---------- 10. 保存 ----------
    if save:
        plt.savefig(f"{outputname}.png", dpi=dpi, bbox_inches="tight")
        plt.savefig(f"{outputname}.pdf", bbox_inches="tight")
        print(f"图形已保存为 {outputname}.png 和 {outputname}.pdf")

    return fig, ax
```

调用示例代码如下:

```python
plot_volcano(
    file="result/fission_volcano_15min_vs_0min_classified.csv",
    save=False,
    outputname='',
    title="15min vs 0min Differential Expression",
    targetname=["SPAC212.11", "SPAC212.09c"],
    id_col="gene_id",
)
```

示例结果:

| DE_status | count |
|---|---:|
| Not significant | 5807 |
| Down-regulated | 376 |
| Up-regulated | 277 |
| **合计** | **6460** |

![火山图绘制函数调用结果](./转录组数据分析/火山图绘制函数调用结果.png)

## 4. 批量处理

将上述函数保存到 `./code/plot_volcano.py`，再通过循环对每个比较组各调用一次绘图函数，即可实现批量处理，既快捷，也避免了逐组复制代码时改漏参数。

```python
from plot_volcano import plot_volcano 

result_dir = "result"
groups = [
    "15min_vs_0min",
    "30min_vs_0min",
    "60min_vs_0min",
    "120min_vs_0min",
    "180min_vs_0min",
]
targets = ["SPAC212.11", "SPAC212.09c"]

for grp in groups:
    print(f"\n===== 绘制 {grp} 火山图 =====")
    plot_volcano(
        file=f"{result_dir}/fission_volcano_{grp}_classified.csv",
        outputname=f"{result_dir}/fission_volcano_{grp}_classified",
        title=f"{grp} Differential Expression",
        targetname=targets,
        id_col="gene_id",
    )
``` 

---

细心的读者或许已经发现：当比较的组别增多时，逐组绘制火山图会使图表数量增多，既不便于整体展示和比较，读者也容易遗漏组间差异。为此，笔者将在下一篇中介绍多组火山图的绘制，敬请期待！

如果各位读者朋友在复现数据或后续分析中遇到bug，或有更好的整理思路想分享，亦或发现教程有待优化之处，都非常欢迎发邮件至 **aurorahiker@163.com** 与笔者交流。

---

## 参考与引用

<section class="footnotes" role="doc-endnotes">
  <ol>
    <li id="fn1">Love MI, Huber W, Anders S. Moderated estimation of fold change and dispersion for RNA-seq data with DESeq2. <em>Genome Biology</em>, 2014, 15(12):550. <a href="https://doi.org/10.1186/s13059-014-0550-8">论文全文</a>。<a href="#fnref1">↩</a></li>
    <li id="fn2">Benjamini Y, Hochberg Y. Controlling the False Discovery Rate: A Practical and Powerful Approach to Multiple Testing. <em>Journal of the Royal Statistical Society: Series B (Methodological)</em>, 1995, 57(1):289–300. <a href="https://doi.org/10.1111/j.2517-6161.1995.tb02031.x">论文全文</a>。<a href="#fnref2">↩</a></li>
  </ol>
</section>