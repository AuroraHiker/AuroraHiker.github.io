---
title: RNA-seq基因表达矩阵分析实战(3)——多组火山图
tags:
  - 转录组数据分析
  - Python 入门
  - 数据可视化
series: RNA-seq基因表达矩阵分析实战
categories:
  - RNA-seq基因表达矩阵分析实战
author: AuroraHiker
date: 2026-12-08 04:46:00
---

本系列前两篇已完成数据准备、差异表达指标介绍和火山图的绘制。当比较的组别增多时，两两比较的组合也会随之增加，逐组绘制火山图会让图表数量变多，不便于整体展示和比较，读者也容易遗漏组间差异。

事实上，火山图有一个维度处于‘被浪费’的状态：我们并不关心实际P值到底有多小，而更关心是否显著，因此，相对于我们的关注点而言，P值更像是分类变量，而非连续变量；只需用一对区分度高的颜色加以标识即可。这样“节约”出来的维度便可用来展示不同的比较组，这正是本篇博客要介绍的多组火山图<sup id="ref-multi-volcano-back"><a href="#ref-multi-volcano">[1]</a></sup>。</p>

本篇继续使用 `fission_volcano.csv`，把 15、30、60、120、180 分钟相对于 0 分钟的五组差异表达结果放到同一张图中。最终图形的每个竖直区域对应一个比较组，散点的高度表示 `log2FoldChange`，颜色表示 `padj` 是否小于 0.05 (或其他阈值)。这个布局适合快速比较多个时间点的整体变化，也可以迁移到多个处理组、疾病分期或不同实验条件。

---

## 1. 数据准备

### 1.1 模块与数据导入

首先导入本篇所需的模块，读取合并后的差异表达数据。需要注意的是，多组火山图所需的必要信息不仅包括火山图基本的基因名、差异倍数和显著性，还需要分组信息，即示例数据中的 `["gene_id", "log2FoldChange", "padj", "comparison"]` 四列。

在实际应用中，不同软件或公司给出的列名和格式可能存在差异，例如基因名可能写作 `Name`、`gene` 或 `symbol`等，校正后的 P 值可能写作 `FDR` 或 `adj.P.Val`等。这些都需要在绘图前进行调整。由于本系列上篇博客和 Python 入门系列博客已介绍过 pandas 数据处理，本文不再赘述，感兴趣的读者可自行查阅。

与上篇博客一致，导入模块和数据后，先查看数据结构。

```python
from pathlib import Path
import seaborn as sns;
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib.patches as patches
import matplotlib.ticker as ticker
try:
    from adjustText import adjust_text
except ImportError:
    adjust_text = None


df = pd.read_csv(Path("data") / "fission_volcano.csv")
print(df.groupby("comparison", sort=False).size())
print(df[["gene_id", "comparison", "log2FoldChange", "padj"]].head())
```

输出：

| comparison | count |
|---|---:|
| 15min_vs_0min | 7039 |
| 30min_vs_0min | 7039 |
| 60min_vs_0min | 7039 |
| 120min_vs_0min | 7039 |
| 180min_vs_0min | 7039 |

| gene_id | comparison | log2FoldChange | padj |
|---|---|---:|---:|
| SPAC212.11 | 15min_vs_0min | 1.461639 | 0.058154 |
| SPAC212.09c | 15min_vs_0min | 0.486514 | 0.335226 |
| SPNCRNA.70 | 15min_vs_0min | 0.000000 | NaN |
| SPAC212.12 | 15min_vs_0min | 1.323127 | NaN |
| SPAC212.04c | 15min_vs_0min | -0.284344 | 0.733107 |

### 1.2 整理绘图数据

与火山图相比，多组火山图的颜色分类只需要有效的校正 P 值标签，因此无需取对数，可保留报告为 0 的数值； y 轴是 `log2FoldChange`，x 轴是不同比较组。基于这样的数据要求，整理数据的方式如下：

1. 处理缺失值

    ```python
    plot_df = df.copy()
    plot_df = plot_df.dropna(subset=["log2FoldChange", "padj"])

    print(f"可绘制行数：{len(plot_df)} / {len(df)}")

    # 可绘制行数：31130 / 35195
    ```

2. 固定的比较组的排列顺序

    Pandas 可能默认按照字母顺序排列比较组。为使图形符合时间顺序，先明确指定 `comparison_order`。后续所有涉及顺序的设置均以该列表为准。

    ```python
    comparison_order = [
        "15min_vs_0min",
        "30min_vs_0min",
        "60min_vs_0min",
        "120min_vs_0min",
        "180min_vs_0min",
    ]
    ```

3. 设置显著性标签和颜色

    ```python
    plot_df = plot_df[plot_df["comparison"].isin(comparison_order)].copy()

    # 设置显著性阈值
    a = 0.05
    plot_df["significance"] = np.where(
        plot_df["padj"] < a,
        "adjusted P < " + str(a),
        "adjusted P >= " + str(a),
    )

    # 设置组别标签，按 comparison_order 顺序为各比较组分配数字标签（绘图坐标）
    plot_df["x"] = plot_df["comparison"].map(
        {group: i for i, group in enumerate(comparison_order)}
    )

    print(plot_df.groupby("comparison", sort=False)["significance"].value_counts())
    ```

    > `x` 是人为分配的离散位置，即绘图的横轴坐标。第一组位于 0，第二组位于 1，以此类推。散点稍后会在这个位置附近加入小幅随机抖动，否则同一组的所有点会完全重叠在一条竖线上。

    输出：

    | comparison | significance | count |
    |---|---|---:|
    | 15min_vs_0min | adjusted P >= 0.05 | 4394 |
    | 15min_vs_0min | adjusted P < 0.05 | 2066 |
    | 30min_vs_0min | adjusted P >= 0.05 | 4129 |
    | 30min_vs_0min | adjusted P < 0.05 | 2331 |
    | 60min_vs_0min | adjusted P >= 0.05 | 4891 |
    | 60min_vs_0min | adjusted P < 0.05 | 1309 |
    | 120min_vs_0min | adjusted P >= 0.05 | 5649 |
    | 120min_vs_0min | adjusted P < 0.05 | 421 |
    | 180min_vs_0min | adjusted P >= 0.05 | 5552 |
    | 180min_vs_0min | adjusted P < 0.05 | 388 |

## 2. 绘图

### 2.1 设置整体风格

总体绘图风格延续上篇博文，字体、字号和颜色可按需修改。需要注意的是，代码设置了随机种子 `np.random.seed(42)`，使随机抖动结果可重复；这样同一份数据多次运行时，点的位置不会发生变化。

```python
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
    'xtick.minor.size': 0,              # 次要刻度长度
    'ytick.minor.size': 3,
    'xtick.major.size': 0,              # 主刻度长度
    'ytick.major.size': 6,
    'xtick.major.width': 1,           # 主刻度粗细
    'ytick.major.width': 1,
    'xtick.minor.width': 1,           # 次刻度粗细
    'ytick.minor.width': 1,
    # 坐标轴与边框设置
    'axes.grid': False,                 # 网格线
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

# 设置显著性颜色
colors = {
    "adjusted P >= 0.05": "#99D594",
    "adjusted P < 0.05": "#D53E4F",
}

# 设置随机种子和散点的横向抖动
np.random.seed(42)
plot_df["x_jitter"] = plot_df["x"] + np.random.uniform(
    -0.30, 0.30, size=len(plot_df)
)

# 设置组别标签颜色
# 设置颜色
mycol = sns.color_palette("Paired", 12)[:12:2]
```

### 2.2 添加背景范围

添加背景矩形有助于明确散点的分组归属，否则位于交界处的散点难以界定属于哪一组。矩形的上下边界分别取每个比较组 `log2FoldChange`的最小值和最大值，并在上下各留出 0.1 的余量，避免极端点紧贴矩形边缘。

```python
fig, ax = plt.subplots(figsize=(13, 8))

for i, group in enumerate(comparison_order):
    group_df = plot_df[plot_df["comparison"] == group]
    if group_df.empty:
        continue

    y_min = group_df["log2FoldChange"].min() - 0.1
    y_max = group_df["log2FoldChange"].max() + 0.1
    ax.add_patch(
        patches.Rectangle(
            (i - 0.4, y_min),
            0.8,
            y_max - y_min,
            linewidth=0,
            facecolor="#DCDCDC",
            alpha=0.6,
        )
    )
```

### 2.3 绘制散点

与上篇火山图的绘制过程类似，这里仍通过循环分批绘制不同颜色的点，但颜色分类依据已变为显著性，因此筛选时所依据的列也相应更换。

```python
for label, color in colors.items():
    subset = plot_df[plot_df["significance"] == label]
    ax.scatter(
        subset["x_jitter"],
        subset["log2FoldChange"],
        c=color,
        s=12,
        alpha=0.55,
        label=label,
        edgecolors="none",
    )
```

> 散点透明度设为 `0.55`，以便在点密集区域仍能看出重叠情况。若基因数量特别多，可适当减小 `s`; 或先绘制未显著点，再绘制显著点，使显著点处于更上层。

![多组火山图散点绘制](./转录组数据分析/多组火山图1.png)

### 2.4 添加组别标签和坐标轴

组别标签以彩色矩形绘制在 y=0 附近。

```python
ax.set_xticks([])

for i, cluster in enumerate(comparison_order):
    # 将组别名称中的分隔符替换为更易读的 “vs”
    cluster = cluster.replace("_vs_", " vs ");
    # 绘制组别标签背景
    rect_center = patches.Rectangle((i-0.5, -0.5), 1, 1, 
                                   linewidth=1, edgecolor='black', 
                                   facecolor=mycol[i], alpha=0.8)
    ax.add_patch(rect_center)
    
    # 添加组别文本
    ax.text(i, 0, cluster, ha='center', va='center', 
            color='black', fontsize=18, fontweight='bold')

ax.set_xlim(-0.5, len(comparison_order) - 0.5)
ax.yaxis.set_major_locator(ticker.MultipleLocator(2))
ax.yaxis.set_minor_locator(ticker.MultipleLocator(1))
ax.set_ylabel(r"$\log_{2}\mathrm{FC}$", fontsize=16)

ax.legend(loc="upper right", frameon=True)

plt.tight_layout()
```

![多组火山图组别标签绘制](./转录组数据分析/多组火山图2.png)

至此，已完成一张可同时比较五个时间点的多组火山图。图中上下方向分别表示对应的实验组相对对照组的上调与下调。

### 2.5 标注需要关注的基因

可根据研究问题在图中指定少量目标基因进行标注，例如标注示例数据中的 `SPAC212.11`。

```python
target_genes = ["SPAC212.11"]
targets = plot_df[plot_df["gene_id"].isin(target_genes)].copy()

if not targets.empty:
    for _, row in targets.iterrows():
        point_color = colors["adjusted P < 0.05"] \
            if row["padj"] < 0.05 \
            else colors["adjusted P >= 0.05"]
        ax.scatter(
            row["x_jitter"],
            row["log2FoldChange"],
            s=42,
            c=point_color,
            edgecolors="black",
            linewidth=1.0,
            zorder=4,
        )

    texts = [
        ax.text(row["x_jitter"], row["log2FoldChange"], row["gene_id"], fontsize=10)
        for _, row in targets.iterrows()
    ]
    if adjust_text is not None:
        adjust_text(texts, ax=ax, arrowprops={"arrowstyle": "-", "lw": 0.6})
```

![多组火山图靶基因标注](./转录组数据分析/多组火山图3.png)

在本例中， `SPAC212.11` 在 15 分钟相对 0 分钟的 `log2FoldChange` 约为 1.46，但 `padj` 约为 0.058，接近显著性阈值，但尚未满足 `padj < 0.05`。若仅需标注显著的目标基因，可将筛选条件改为：

```python
targets = plot_df[
    plot_df["gene_id"].isin(target_genes)
    & (plot_df["padj"] < 0.05)
]
```

### 2.6 保存图片

绘图结果可保存为 PNG 和 PDF 格式。通过设置 `dpi` ，可以调整位图的清晰度。

```python
output_dir = Path("result")
output_dir.mkdir(exist_ok=True)

fig.savefig(
    output_dir / "fission_multi_group_volcano.png",
    dpi=300,
    bbox_inches="tight",
)
fig.savefig(
    output_dir / "fission_multi_group_volcano.pdf",
    bbox_inches="tight",
)
```

**注意：** 如果在保存前调用了 `plt.show()`，某些运行环境可能会关闭当前图形窗口。更稳妥的做法是先调用 `fig.savefig()`，再根据需要调用 `plt.show()`。

---

本篇将多个比较组整理到同一张图中，完成了从数据检查、组别排序、随机抖动、背景范围到目标基因标注和高清导出的完整流程。多组火山图展示数据概况。

将代码迁移到自己的项目时，应优先确认并调整列名；颜色、字体、标签位置和输出格式等均可按研究需要调整。后续可基于同一份分类结果，统计各比较组中上调、下调基因的数量，并进一步开展 GO/KEGG 富集分析。

若读者朋友在复现数据或后续分析中遇到 bug，或有更好的整理思路希望分享，亦或发现本教程尚有可优化之处，欢迎发送邮件至 aurorahiker@163.com 与笔者交流。

---

## 参考与引用

<div class="footnotes">
  <ol>
    <li id="ref-multi-volcano">
      <p>Asp M, Giacomello S, Larsson L, et al. <strong>A Spatiotemporal Organ-Wide Gene Expression and Cell Atlas of the Developing Human Heart.</strong> <em>Cell</em>. 2019;179(7):1647–1660.e19. doi: <a href="https://doi.org/10.1016/j.cell.2019.11.025">10.1016/j.cell.2019.11.025</a>. <a href="#ref-multi-volcano-back">↩</a></p>
    </li>
  </ol>
</div>
