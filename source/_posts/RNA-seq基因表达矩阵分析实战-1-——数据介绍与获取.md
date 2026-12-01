---
title: RNA-seq基因表达矩阵分析实战(1)——数据介绍与获取
tags:
  - 转录组数据分析
  - Python 入门
series: RNA-seq基因表达矩阵分析实战
categories:
  - RNA-seq基因表达矩阵分析实战
author: AuroraHiker
date: 2026-12-02 05:41:45
---

## 0. 数据介绍与获取

本系列教程面向已经具备 Python 和 Pandas 基础的读者。我们将以转录组数据为例，介绍如何整理差异表达矩阵、可视化差异表达结果、进行 DAVID GO/KEGG 富集分析，以及展示 KEGG 通路图。掌握这些方法后，只需根据数据格式和研究目的微调代码，即可复用于芯片、蛋白质组等数据的分析。本系列旨在带领读者者根据研究目的，整理、优化公司返回的表达矩阵，因此示例采用标准化表达量 RPKM，而非原始 counts 或 FASTQ 文件。

**对于编程基础较为薄弱的读者，建议先学习 Python 入门系列，尤其是 {% post_link Python-入门：零基础编程速通指南 %} 和 {% post_link Pandas-简明教程 %}，再开始本系列教程。**

<p>本系列教程使用的数据来自 2012 年发表于 <em>Genome Research</em> 的研究《The transcriptional landscape and mutational profile of lung adenocarcinoma》<sup id="fnref1"><a href="#fn1" class="footnote-ref">1</a></sup>。研究团队分析了肺腺癌的转录组特征和突变谱。本文使用的表达矩阵可从 GEO 数据库获取，编号为 GSE40419<sup id="fnref2"><a href="#fn2" class="footnote-ref">2</a></sup>。</p>

<p>为便于读者下载，本文提供以下数据文件（仅供科研和教学使用）：<a href="/转录组数据分析/GSE40419_LC-87_RPKM_expression.txt">GSE40419_LC-87_RPKM_expression.txt</a></p>

该表达矩阵的列包括 `gene`、`accession`、`chrom`、`start`、`end` 和 `strand`，其余列则为不同样本的表达值。其中 `LC_C1`、`LC_S6` 等列对应肿瘤样本；`LC_C1_nor`、`LC_S6_nor` 等列则是同一位患者配对的癌旁正常样本，`nor` 表示正常组织。GEO 中的样本注释较为全面，还提供了年龄、性别、吸烟状态和分期等临床特征。这些信息与本系列的教学目的关系不大，因此不再展开，感兴趣的读者可自行查阅。

以上便是本教程数据部分的介绍。数据是分析的起点，先明确每一列代表什么、样本如何分组、表达量属于哪种类型，后续整理差异表达矩阵、可视化和富集分析时才会更顺畅。建议大家先把示例数据下载下来并简单了解，便于后续学习。

如果各位读者朋友在复现数据或后续分析中遇到卡点，或有更好的整理思路想分享，亦或发现教程有待优化之处，都非常欢迎发邮件至 **aurorahiker@163.com** 与笔者交流。下一篇将正式进入火山图的绘制，敬请期待！

---
## 参考与引用

下面按 **HTML** 格式转换；如果你说的 `hxml` 是指 Haxe 的 `.hxml` 文件，请再说明，我再按对应语法调整。

```html
<p>本系列教程使用的数据来自 2012 年发表于 <em>Genome Research</em> 的研究《The transcriptional landscape and mutational profile of lung adenocarcinoma》<sup id="fnref1"><a href="#fn1" class="footnote-ref">1</a></sup>。研究团队分析了肺腺癌的转录组特征和突变谱。本文使用的表达矩阵可从 GEO 数据库获取，编号为 GSE40419<sup id="fnref2"><a href="#fn2" class="footnote-ref">2</a></sup>。</p>

<p>为便于读者下载，本文提供以下数据文件（仅供科研和教学使用）：<a href="/转录组数据分析/GSE40419_LC-87_RPKM_expression.txt">GSE40419_LC-87_RPKM_expression.txt</a></p>

<section class="footnotes" role="doc-endnotes">
  <hr>
  <ol>
    <li id="fn1" role="doc-endnote">
      <p>Seo JS, Ju YS, Lee WC, Shin JY, Lee JK, Bleazard T, Lee J, Jung YJ, Kim JO, Shin JY, Yu SB, Kim J, Lee ER, Kang CH, Park IK, Rhee H, Lee SH, Kim JI, Kang JH, Kim YT. The transcriptional landscape and mutational profile of lung adenocarcinoma. Genome Res. 2012 Nov;22(11):2109-19. doi: 10.1101/gr.145144.112. Epub 2012 Sep 13. PMID: 22975805; PMCID: PMC3483540. <a href="#fnref1" class="footnote-backref">↩</a></p>
    </li>
    <li id="fn2" role="doc-endnote">
      <p><a href="https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE40419">GSE40419</a> <a href="#fnref2" class="footnote-backref">↩</a></p>
    </li>
  </ol>
</section>
```