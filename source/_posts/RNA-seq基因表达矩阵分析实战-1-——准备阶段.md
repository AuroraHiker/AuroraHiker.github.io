---
title: RNA-seq基因表达矩阵分析实战(1)——准备阶段
tags:
  - 转录组数据分析
  - Python 入门
series: RNA-seq基因表达矩阵分析实战
categories:
  - RNA-seq基因表达矩阵分析实战
author: AuroraHiker
date: 2026-12-02 05:41:45
---

本系列教程面向已经具备 Python 和 Pandas 基础的读者。我们将以转录组数据为例，介绍如何整理差异表达矩阵、可视化差异表达结果、进行 DAVID GO/KEGG 富集分析，以及展示 KEGG 通路图。掌握这些方法后，只需根据数据格式和研究目的微调代码，即可复用于芯片、蛋白质组等数据的分析。

**对于编程基础较为薄弱的读者，建议先学习 Python 入门系列，尤其是 {% post_link Python-入门：零基础编程速通指南 %} 和 {% post_link Pandas-简明教程 %}，再开始本系列教程。**

---

## 1. 数据介绍与获取

本系列使用 Bioconductor 的 `fission` 数据集，研究对象是裂殖酵母（*Schizosaccharomyces pombe*）<sup id="fnref1"><a href="#fn1">1</a></sup><sup id="fnref2"><a href="#fn2">2</a></sup>。笔者选取了野生型菌株在高渗应激（1M sorbitol 处理）后， 0、15、30、60、120 和 180 分钟的样本，每个时间点有 3 个重复。以 0 分钟为参照，用 DESeq2 分别计算后面 5 个时间点相对于起点的表达变化，并在模型中纳入重复编号。

为了方便大家直接用 Python 练习，笔者已将这 5 组差异分析结果整理成一份 CSV 示例数据。请将文件保存到下文的 `data` 文件夹。[下载 fission_volcano.csv](/转录组数据分析/fission_volcano.csv)

示例数据中，**每一行记录一个基因在一次比较中的结果**，每列的含义如下所示。同一个基因会出现 5 次，按 `comparison` 可取出同一比较组数据，每组数据能绘制一张火山图。

| 列名 | 含义 |
| --- | --- |
| `gene_id` | 裂殖酵母基因 ID，可用于标注感兴趣的基因。 |
| `comparison` | 比较名称。例如，`15min_vs_0min` 表示 15 分钟相对于 0 分钟。 |
| `baseMean` | 该基因在参与建模的全部野生型样本中的平均标准化计数。 |
| `log2FoldChange` | 表达倍数变化的 log₂ 值。正值表示该时间点表达高于 0 分钟，负值表示低于 0 分钟。 |
| `lfcSE` | `log2FoldChange` 估计值的标准误。 |
| `stat` | 差异检验的 Wald 统计量。 |
| `pvalue` | 当前比较中该基因的原始 P 值。 |
| `padj` | 在当前比较内，经 Benjamini–Hochberg 方法校正后的 P 值。 |

以第一行的基因 `SPAC212.11` 为例，它在 `15min_vs_0min` 中的 `log2FoldChange` 约为 1.46，换算后，15 分钟时的表达量估计约为 0 分钟时的 2.75 倍。它的原始 P 值约为 0.019，校正后约为 0.058。如果采用 `padj < 0.05` 作为显著性标准，该基因在此次比较中没有达到阈值。下一篇画火山图时，我们会用横坐标展示变化方向和幅度，用纵坐标展示显著性。

## 2. 环境和工作区准备

### 2.1 环境准备

本系列教程需要用到 pandas、numpy、scipy、statsmodels、matplotlib、seaborn adjustText等包。安装命令如下：

```shell
pip install pandas numpy scipy statsmodels matplotlib seaborn adjustText
```

安装完成后，可通过以下代码检查相关包能否正常导入和调用：

```python
from pathlib import Path
import re
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from scipy.stats import ttest_rel
from statsmodels.stats.multitest import multipletests
from adjustText import adjust_text
```

### 2.2 工作区准备

建议按如下结构创建并划分工作目录，分别存放数据、代码和结果：

```text
- RNA-seq
  - code # 分析脚本
  - result # 绘图数据、结果图
  - data # 原始、过程数据
    - fission_volcano.csv # 示例数据
```

> 其中，`code` 用于存放分析脚本，`result` 用于存放绘图数据和结果图，`data` 用于存放示例表达矩阵及分析过程中生成的数据文件。

### 2.3 绘图提示

**本系列博客为了充分展示美化效果，会把绘图与美化代码分步展示。** 使用 **Jupyter** 的读者请注意：**运行时请将同一张画布的绘图与美化代码放在同一个单元格中。** 新建画布的命令是：`fig, ax = plt.subplots(figsize=(9, 4))`；如果美化代码中不含这条命令，就应将其与此前的绘图代码合并到同一单元格。这是因为 inline 后端会在每个单元格运行结束后自动渲染并关闭当前图像——下一个单元格里的 ax 指向被关闭的画布，美化代码失去了作用对象，最终只会输出一张空白图。**直接运行 .py 脚本不存在这个问题**，这是 Jupyter 的特性。

---

至此，本系列教程的环境准备和示例数据介绍就完成了。请先下载示例数据并做初步了解，为后续学习做好准备。

如果各位读者朋友在复现数据或后续分析中遇到卡点，或有更好的整理思路想分享，亦或发现教程有待优化之处，都非常欢迎发邮件至 **aurorahiker@163.com** 与笔者交流。下一篇将正式进入火山图的绘制，敬请期待！

---
## 参考与引用

<section class="footnotes" role="doc-endnotes">
  <ol>
    <li id="fn1">Bioconductor. <a href="https://bioconductor.org/packages/fission/">fission 数据包与实验说明</a>。<a href="#fnref1">↩</a></li>
    <li id="fn2">Love MI, Huber W, Anders S. Moderated estimation of fold change and dispersion for RNA-seq data with DESeq2. <em>Genome Biology</em>, 2014, 15:550. <a href="https://doi.org/10.1186/s13059-014-0550">论文全文</a>。<a href="#fnref2">↩</a></li>
  </ol>
</section>