---
title: RNA-seq基因表达矩阵分析实战(4)——富集分析与气泡图绘制
tags:
  - 转录组数据分析
  - Python 入门
  - 数据可视化
series: RNA-seq基因表达矩阵分析实战
categories:
  - RNA-seq基因表达矩阵分析实战
author: AuroraHiker
date: 2026-12-09 15:10:00
---

本系列前几篇介绍了如何从差异表达结果整理并绘制火山图。火山图能直观呈现哪些基因发生了显著变化，但要回答“这组发生变化的基因共同涉及哪些生物过程、细胞组分、分子功能或信号通路”，还需要进一步做功能富集分析。

本篇博客将从提取差异基因列表开始，演示如何利用 DAVID 网站完成 GO 和 KEGG 富集分析，并将结果绘制成简单的富集气泡图。分析以 15 分钟相对 0 分钟的比较组为例。另外，DAVID 网站的具体操作以博客发布时的版本为准，实际界面可能随网站更新而变化。

## 1. 数据准备与差异基因筛选

示例数据包含五个时间点相对 0 分钟的 DESeq2 差异分析结果。每行对应一个基因在一个比较组中的检验结果，主要列包括基因 ID、比较组、`log2FoldChange` 和多重检验校正后的 `padj` 等列。本文使用 `15min_vs_0min`比较组为例，筛选条件为 `padj < 0.05` 且 `|log2FoldChange| ≥ 1`。

```python
import pandas as pd

df = pd.read_csv("./data/fission_volcano.csv")
comparison = "15min_vs_0min"


result = df.loc[
    (df["comparison"] == comparison)
    & df["padj"].notna()
    & df["log2FoldChange"].notna()
].copy()
deg = result.loc[
    (result["padj"] < 0.05)
    & (result["log2FoldChange"].abs() >= 1)
].drop_duplicates("gene_id")

deg["gene_id"].to_csv(
    "./result/fission_15min_DEG.txt", index=False, header=False
)
print(f"筛选到 {len(deg)} 个差异基因")
```

受检基因共 7,039 个，按上述阈值筛选后得到 653 个差异基因。本文旨在考察哪些功能在发生变化的基因中集中出现，因此暂不区分上调与下调基因；实际分析中应根据研究目的划分基因集。导出的文本文件为一列基因 ID，每行一个，不含表头。上传前可以打开文件抽查几行，确认没有把其他列混入列表。

---

## 2. 利用 DAVID 进行富集分析

### 2.1 提交基因列表并开始分析

1. 打开 [DAVID Bioinformatics Resources](https://davidbioinformatics.nih.gov/)，点击 **Start Analysis**<sup><a href="#ref1">[1]</a></sup>]。注意：截至博客写作时，使用 Edge 访问 DAVID 可能存在问题；经笔者测试，使用 Google Chrome（谷歌浏览器）访问未发现异常，建议读者后续网页操作使用 Google Chrome 完成。
    ![DAVID Start Analysis](./转录组数据分析/DAVID-start.png)

2. 打开基因列表上传入口<sup><a href="#ref2">[2]</a></sup>。
   ![DAVID 基因列表上传入口](./转录组数据分析/DAVID基因列表上传入口.png)

3. 在基因列表区域粘贴上一步保存文件中的基因 ID，或如图所示上传刚才保存的文本文件；可根据需要为列表命名。
    ![DAVID 基因列表粘贴](./转录组数据分析/DAVID基因列表粘贴.png)
    > DAVID 基因列表粘贴

    ![DAVID 基因列表上传](./转录组数据分析/DAVID基因列表上传.png)
    > DAVID 基因列表上传

4. 在`Select your taxonomy` 选项栏中选择物种类型。如下图所示，可在搜索框中输入物种关键词 *Schizosaccharomyces pombe* 进行检索。
    ![DAVID物种检索](./转录组数据分析/DAVID检索物种.png)

5. 点击 `upload list` 上传基因列表，进入分析。注意：若物种选择错误，将出现报错提示：
    ![DAVID物种选择错误提示](./转录组数据分析/DAVID物种选择错误提示.png)

### 2.2 选择富集项目

1. 完成列表上传后，点击 `Functional Annotation Tool` 进行功能分析<sup><a href="#ref3">[3]</a></sup>。
    ![DAVID上传列表后](./转录组数据分析/DAVID上传列表后.png)

2. 功能分析页面如下图所示，进入后自动选择所有默认选项。页面右上角的操作按钮包括：`Clear All` 清除所有已选选项；`Cheak Defaults` 选择所有默认选项；`Functional Annotation Table` 基因注释表，返回每个基因的功能注释结果；`Functional Annotation Chart` 功能富集表，返回用户基因集的功能富集结果；`Functional Annotation Clustering` 功能注释聚类，将功能相似、冗余或层级相关的注释条目自动归类。
    ![功能分析页面](./转录组数据分析/功能分析页面.png)

3. 点击 `Clear All` 清除默认选项，然后分别按照步骤4、5进行选择，以开展 GO/KEGG 富集分析。
4. GO 通用分析选项
    ![GO 通用选项](./转录组数据分析/GO分析选项.png)

5. KEGG 通用分析选项
    ![KEGG 通用选项](./转录组数据分析/KEGG分析选项.png)

### 2.3 结果预览与下载

富集分析仅需保存 `Functional Annotation Chart` （功能富集表）的结果即可。为便于读者了解该网站的用法，并根据自身科研需求获取数据，本文也介绍功能注释和功能注释聚类结果的获取方法。基于 KEGG/GO 等不同背景集，功能注释结果的预览页面与格式相近，仅条目有所差异，因此本文仅展示有代表性的页面。所有预览页面右上角均可选择数据获取格式，笔者偏好下载 `.csv` 格式的结果。

1. `Functional Annotation Table`
    ![KEGG 注释结果预览](./转录组数据分析/KEGG分析选项.png)
    > KEGG 注释结果预览页面

    ![KEGG注释结果文件](./转录组数据分析/KEGG注释结果文件.png)
    > KEGG注释结果文件：
    > 每行对应一个基因与一条功能注释的对应关系；若某个基因有 3 条功能注释，则该基因会出现 3 行。

2. `Functional Annotation Chart` 功能富集表
    ![KEGG 富集结果预览](./转录组数据分析/KEGG富集页.png)
    > KEGG 富集结果预览页面

    ![GO 富集结果预览](./转录组数据分析/GO富集页.png)
    > GO 富集结果预览页面

3. `Functional Annotation Clustering` 功能注释聚类
    ![GO 富集聚类结果预览](./转录组数据分析/GO功能富集聚类.png)
    > GO 富集聚类结果预览页面
    
    ![GO富集聚类结果文件](./转录组数据分析/GO富集聚类结果文件.png)
    > GO富集聚类结果文件：
    > 总体与功能富集表相近，但结果按聚类分组展示，主要增加了聚类编号（Cluster）、聚类富集评分（Cluster Enrichment Score）列

## 3. GO 与 KEGG 结果可视化

### 3.1 富集结果解读

DAVID 的 Functional Annotation Chart 结果以每个被富集的通路或条目为一行，主要列包括：

-  `Category`、`Term`：富集类型与条目；
-  `User Ids` 或 `Genes`：命中该条目的基因名或基因 ID；
-  `Count`、`List Total`：用户基因集中命中该条目的基因数、用户基因集中有注释的基因总数；
-  `P-Value`：显著性；
-  `Benjamini`、`FDR`、`Bonferroni`：不同多重检验校正方法得到的校正 P 值（padj），任选其一作为统计学显著性标准即可；
-  `Fold Enrichment`：用户基因列表中该条目的命中比例相对于背景比例的富集倍数。
  
![DAVID Functional Annotation Chart 的 KEGG 富集结果](./转录组数据分析/DAVIDchart结果.png)

筛选条目时，应区分原始 P 值与多重检验校正值，并综合考察命中基因数、富集倍数及具体命中基因。仅凭 P 值或统计学显著性不足以判断生物学重要性。

> 示例数据的富集结果下载：
>
>1. [KEGG富集结果](/转录组数据分析/KEGG富集示例.csv)
>2. [GO富集结果](/转录组数据分析/GO富集示例.csv)

### 3.2 可视化

以KEGG富集结果为例，采用富集结果 CSV 的 `Category`、`Term`、`Fold Enrichment`、`Count`、`Benjamini` 五列，绘制富集气泡图。

```python
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

# ---- 数据读取 ----
file =  "./result/KEGG富集示例.csv"
data = pd.read_csv(file)

# ---- 筛选显著富集的列 ----
plot_data = data.rename(columns={
    "Fold Enrichment": "FoldEnrichment",
    "Benjamini": "AdjustedP",
}).copy()
for column in ["FoldEnrichment", "Count", "AdjustedP"]:
    plot_data[column] = pd.to_numeric(plot_data[column], errors="coerce")
plot_data = plot_data.dropna(
    subset=["Category", "Term", "FoldEnrichment", "Count", "AdjustedP"]
)
plot_data = plot_data.loc[
    (plot_data["AdjustedP"] < 0.05)
    & (plot_data["FoldEnrichment"] > 0)
    & (plot_data["Count"] > 0)
].copy()

# ----- 对绘图数据基于显著性、富集倍数排序 ----
plot_data = plot_data.sort_values(
    ["AdjustedP", "FoldEnrichment"],
    ascending=[True, False],
)

plot_data["Label"] = plot_data["Category"] + " | " + plot_data["Term"]

# ----- 绘图 -----

fig, ax = plt.subplots(figsize=(11, max(5, 0.38 * len(plot_data))))
sns.scatterplot(
    data=plot_data,
    x="FoldEnrichment",
    y="Label",
    hue="Category",
    size="Count",
    sizes=(40, 260),
    alpha=0.8,
    ax=ax,
)
ax.set_xlabel("Fold Enrichment")
ax.set_ylabel("")
ax.set_title("DAVID KEGG Enrichment")
ax.grid(axis="x", linestyle="--", alpha=0.35)
fig.tight_layout()
# fig.savefig(Path("result") / "david_go_kegg_dotplot.png", dpi=300, bbox_inches="tight")
plt.show()
```

![KEGG富集气泡图](./转录组数据分析/KEGG富集可视化.png)

---

本篇介绍了使用 DAVID 网站进行富集分析的全流程，包括： `fission_volcano.csv` 提取差异基因，提交 DAVID 列表、获取 GO/KEGG 富集结果、以及简单整理气泡图。各位读者还可参考本系列火山图绘制教程，及此前的绘图教程{% post_link 从零开始学Python绘图：用鸢尾花数据集掌握柱状图美化全流程 %}，尝试对气泡图进行优化调整。下篇博客将给出详细的气泡图美化教程，敬请期待！

若在复现分析或后续解读中遇到 bug，或有更好的整理思路希望分享，亦或发现本教程尚有可优化之处，欢迎发送邮件至 aurorahiker@163.com 与笔者交流。

---

## 参考与引用

<h2 id="references">参考与引用</h2>
<ol class="reference-list">
  <li id="ref1">
    Huang DW, Sherman BT, Lempicki RA. Systematic and integrative analysis of large gene lists using DAVID bioinformatics resources.
    <em>Nature Protocols</em>. 2009;4:44–57.
    <a href="https://doi.org/10.1038/nprot.2008.211">doi:10.1038/nprot.2008.211</a>
  </li>
  <li id="ref2">
    <a href="https://davidbioinformatics.nih.gov/content.jsp?file=functional_annotation.html">DAVID Functional Annotation Chart 方法说明</a>
  </li>
  <li id="ref3">
    <a href="https://davidbioinformatics.nih.gov/workspace.html?tool=summary_ws">DAVID 功能注释工作区</a>
  </li>
</ol>
