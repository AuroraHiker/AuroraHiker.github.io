---
title: RNA-seq基因表达矩阵分析实战(6)——绘制 KEGG 通路图
tags:
  - 转录组数据分析
  - Python 入门
  - 数据可视化
series: RNA-seq基因表达矩阵分析实战
categories:
  - RNA-seq基因表达矩阵分析实战
author: AuroraHiker
date: 2026-12-27 03:07:00
---

本系列前几篇博客对差异基因做了富集分析，并把 GO 和 KEGG 的富集结果整理成了气泡图。气泡图上的一个气泡对应一条通路或一个条目。当我们想进一步展示某条通路里有哪些基因发生了变化、这些基因又位于通路的什么位置时，就可以打开 KEGG 通路图，把差异表达的方向标注上去。

本篇沿用 `fission` 数据集示例：先从差异分析表中筛出 15 分钟相对 0 分钟的上调、下调基因，再把基因 ID 转换为 KEGG 能识别的格式；最后以酵母的 MAPK 信号通路 (MAPK signaling pathway) 为例，在通路图上标识差异基因及其变化方向。

---

## 1. 数据准备

> 示例数据下载
>
> 1. [0分钟 vs 15分钟差异基因的KEGG富集结果](/转录组数据分析/KEGG富集示例.csv)
> 2. [fission 差异分析结果](/转录组数据分析/fission_volcano.csv)

若此前未跟随本系列做数据分析，建议先阅读此前博客并跟随练习；也可直接下载本篇示例数据，放到当前工作目录的 `data` 子目录下，然后按顺序运行本篇的 Python 代码。

### 1.1 获取差异基因表

本篇沿用第4篇的比较组和筛选条件。`padj < 0.05` 且 `log2FoldChange ≥ 1` 的基因为上调，`padj < 0.05` 且 `log2FoldChange ≤ −1` 的基因为下调。比较组是 `15min_vs_0min`，因此正负号描述的是 **15 分钟相对 0 分钟** 的变化方向。

```python
from pathlib import Path
import pandas as pd

comparison = "15min_vs_0min"
input_file = Path("data") / "fission_volcano.csv"
output_dir = Path("result")
output_dir.mkdir(exist_ok=True)

data = pd.read_csv(input_file)
deg = data.loc[
    (data["comparison"] == comparison)
    & (data["padj"] >= 0)
    & (data["padj"] < 0.05)
    & (data["log2FoldChange"].abs() >= 1)
    & data["gene_id"].notna(),
    ["gene_id", "log2FoldChange", "padj"],
].copy()

deg["gene_id"] = deg["gene_id"].str.strip().str.upper()
deg["direction"] = "down"
deg.loc[deg["log2FoldChange"] > 0, "direction"] = "up"
print(deg["direction"].value_counts())
```

本例筛得 653 个差异基因，其中 277 个上调、376 个下调。保留 `log2FoldChange` 和 `padj` 两列，后续点击通路图上的基因节点时，即可回查每个基因的变化幅度和统计显著性。

### 1.2 基因名转换

差异表里的基因名，例如： `SPAC212.11`，是裂殖酵母的系统基因名称。KEGG 中对应条目的 ID 是 `spo:2541932`，其中 `spo` 是裂殖酵母的物种代码。打开 KEGG 数据库中该基因的条目页面，可以看到系统名称也记录在注释里。借助这项对应关系，就能把差异表中的基因名称转换为 KEGG 可用的 ID。
>[KEGG 基因条目 spo:2541932](https://www.kegg.jp/entry/spo:2541932)

KEGG REST 的 `list/spo` 接口可以返回裂殖酵母的基因列表。以本博客撰写时查询到的数据为例：第一列是 KEGG 基因 ID，第二列是基因类型，第三列是染色体坐标，第四列是包含别名和功能说明的注释——该列第一个分号之前是以逗号分隔的基因别名，其中就带有 `SPOM_` 前缀的系统基因名称：

| spo | 类型 | 位置 | 描述 |
|---|---|---|---|
| spo:2541932 | CDS | I:complement(<1..5662) | tlh1, SPOM_SPAC212.11; RecQ type DNA helicase |
| spo:2542009 | CDS | I:12158..12994 | SPOM_SPAC212.08C; GPI anchored protein |
| spo:9407254 | CDS | I:15855..16226 | SPOM_SPAC212.12; GPI-anchored protein |
| spo:3361375 | CDS | I:join(18072..18306,18349..18557) | SPOM_SPAC212.06C; DNA helicase-like protein |
| spo:2541911 | CDS | I:join(21587..22076,22132..22508) | SPOM_SPAC212.04C; uncharacterized protein |
| spo:2542026 | CDS | I:complement(23589..23978) | SPOM_SPAC212.03; uncharacterized protein |

> [KEGG REST 基因列表](https://rest.kegg.jp/list/spo)
> [KEGG REST API 文档](https://www.kegg.jp/kegg/rest/keggapi.html)
> 
> 为便于各位读者复现，本篇博客使用的 KEGG REST 基因列表可通过以下链接下载：
> [KEGG REST 基因列表](/转录组数据分析/kegg_spo.tsv)

因此基因转换的思路为：

- 取注释中第一个分号之前的部分，按逗号拆开，在别名中找出带 `SPOM_` 前缀的系统名称；
- 去掉 `SPOM_` 前缀并统一大小写后，与差异表的 `gene_id` 合并。

1. 读取映射表

    - 直接读取 KEGG 数据库中的映射表：

        ```python
        kegg_genes = pd.read_csv(
            "https://rest.kegg.jp/list/spo",
            sep="\t",
            header=None,
            names=["kegg_id", "entry_type", "location", "description"],
            dtype=str,
        )
        ```

    - 或打开下载好的映射表 (加载速度更快)：

        ```python
        kegg_genes = pd.read_csv(
            "../data/kegg_spo.tsv",
            sep="\t",
            header=None,
            names=["kegg_id", "entry_type", "location", "description"],
            dtype=str,
        )
        ```

2. 整理 KEGG 映射表

   ```python
   # 取第一个分号前的部分，按逗号拆开，得到别名列表
   kegg_genes["alias"] = (
       kegg_genes["description"].str.split(";", n=1).str[0].str.split(",")
   )
   # pandas.DataFrame.explode 可将嵌套数据结构 (如列表) 扩展为独立行，同时保持与其他列的关系。
   aliases = kegg_genes[["kegg_id", "alias"]].explode("alias")
   # str.upper()统一字母为大写
   aliases["alias"] = aliases["alias"].str.strip().str.upper()

   # 去掉前缀，得到系统基因名称
   mapping = aliases.loc[aliases["alias"].str.startswith("SPOM_", na=False)].copy()
   mapping["gene_id"] = mapping["alias"].str.removeprefix("SPOM_")
   mapping = mapping[["gene_id", "kegg_id"]].drop_duplicates()

   # 一个系统名称若对应多个 KEGG ID，先记录候选项，输出文件待人工核查。
   # 截至发稿，暂未发现一对多的映射。
   ambiguous = mapping["gene_id"].duplicated(keep=False)
   mapping.loc[ambiguous].to_csv(
       output_dir / "fission_kegg_ambiguous_ids.csv", index=False
   )
   ```

3. 基因名映射表

    ```python
    # 去掉待核查重复项
    unique_mapping = mapping.loc[~ambiguous]

    # 映射
    mapped = deg.merge(unique_mapping, on="gene_id", how="left", validate="one_to_one")
    mapped.to_csv(output_dir / f"{comparison}_kegg_mapping.csv", index=False)
    print(f"有唯一对应关系的基因数：{mapped['kegg_id'].notna().sum()}")
    print(f"待核查的基因数：{mapped['kegg_id'].isna().sum()}")
    ```

在本次查询到的 KEGG 基因列表中，653 个差异基因有 490 个获得了唯一的 KEGG ID，其余 163 个待核查。KEGG 数据库会不定期更新，请以各位读者实际运行时的统计结果为准。

如果映射结果中 `kegg_id` 为空，可以用原始系统名称手动回查 KEGG，或查阅所用物种的注释文件；空值也可能来自别名格式差异或一对多的对应关系。展示其他物种的数据时，应按该物种的原始 ID 类型重新建立对应表。

---

## 2. 绘制 KEGG 通路图

### 2.1 匹配目标通路的差异基因

若从富集结果出发，可先根据其中的通路编号或名称，到 KEGG 查找对应的物种版本通路。物种版本的编号由物种代码加五位通路编号组成，例如 `spo04011` 就是裂殖酵母 (物种代码 `spo`) 的 **MAPK signaling pathway - yeast** (通路编号 `04011`) 。本篇用它演示如何在通路图上同时展示上调和下调基因，并用渐变色标识差异倍数。

> [KEGG 裂殖酵母 MAPK 信号通路](https://www.kegg.jp/pathway/spo04011)
>
> 为便于各位读者复现，本篇博客使用的 MAPK 信号通路基因列表可通过以下链接下载：
> [MAPK 信号通路基因列表](/转录组数据分析/kegg_MAPK.tsv)

用 KEGG REST 的 `link/spo/spo04011` 可以查询这张通路图关联的基因，再与 1.2 节的映射表取交集，以便核对。

- 直接从数据库中获取：

    ```python
    pathway_id = "spo04011"
    pathway_genes = pd.read_csv(
        f"https://rest.kegg.jp/link/spo/{pathway_id}",
        sep="\t",
        header=None,
        names=["pathway_id", "kegg_id"],
        dtype=str,
    )
    ```

- 或读取下载好的 MAPK 信号通路基因列表:

    ```python
    pathway_id = "spo04011"
    pathway_genes = pd.read_csv(
        "../data/kegg_MAPK.tsv",
        sep="\t",
        header=None,
        names=["pathway_id", "kegg_id"],
        dtype=str,
    )
    ```

取目标通路与差异基因列表交集:

``` python
hits = mapped.loc[mapped["kegg_id"].isin(pathway_genes["kegg_id"])].copy()
if hits.empty:
    raise ValueError("本通路没有匹配到差异基因，请核对通路编号和映射表。")

print(hits[["gene_id", "kegg_id", "log2FoldChange", "direction"]])
hits.to_csv(output_dir / f"{comparison}_{pathway_id}_genes.csv", index=False)
```

共 11 个差异基因匹配到 `spo04011`，其中上调 6 个、下调 5 个：

| gene_id | kegg_id | log2FoldChange | direction |
|---|---|---|---|
| SPAC1F5.04C | spo:2541603 | -1.540293 | down |
| SPAC22H10.07 | spo:2541726 | -1.326708 | down |
| SPAC21E11.03C | spo:2542047 | 2.734571 | up |
| SPAC31G5.09C | spo:2542474 | -2.212426 | down |
| SPAC17A2.13C | spo:2542252 | 1.061751 | up |
| SPBC409.07C | spo:2541055 | -1.369532 | down |
| SPBC29B5.01 | spo:2540329 | 1.262506 | up |
| SPBC215.05 | spo:2540455 | 1.848601 | up |
| SPBC32H8.07 | spo:2539974 | 1.350206 | up |
| SPBC23E6.09 | spo:2540656 | -1.632689 | down |
| SPCC757.07C | spo:2539418 | 4.489390 | up |

### 2.2 基于差异倍数设置绘图颜色

KEGG Mapper Color 接收两列数据，列之间用制表符分隔：第一列填 KEGG ID，第二列按 `背景色,前景色` 填写，逗号两侧不留空格。
> [KEGG Mapper Color 输入格式](https://www.kegg.jp/kegg/mapper/color.html)

本文用红色和蓝色区分方向，但把颜色深浅和差异倍数挂钩——|log2FoldChange| 越大，颜色越深。这样通路图上不仅能看出变化方向，还能一眼比较变化幅度。前景色统一用黑色。

```python
import matplotlib as mpl
from matplotlib.colors import LinearSegmentedColormap, TwoSlopeNorm

direction_count = hits.groupby("kegg_id")["direction"].nunique()
if (direction_count > 1).any():
    raise ValueError("同一个 KEGG ID 出现两个方向，请先核对原始基因和映射。")

# 同一个 KEGG ID 对应多个差异基因时，取 log2FoldChange 的均值
lfc_per_kegg = hits.groupby("kegg_id")["log2FoldChange"].mean()

# ---------- 第 1 步：定标尺 (把差异倍数归一化)  ----------
# TwoSlopeNorm 把 log2FoldChange 线性映射到 [-1, 1] 区间：
#     0   → 0     (不变化的基因，对应色带正中间，即白色) 
#     +3  → +1    (上调到顶，取色带红端最深处) 
#     -3  → -1    (下调到顶，取色带蓝端最深处) 

norm = TwoSlopeNorm(vmin=-3, vcenter=0, vmax=3)

# ---------- 第 2 步：定色带 (红—白—蓝，深度封顶)  ----------
# RdBu_r 原始色带：位置 0 是最深的红，0.5 是白，1 是最深的蓝，
# 两端的颜色太深，配上黑色文字会看不清。
# 这里在 0.15、0.5、0.85 三个位置各取一色，重新拼一条色带：
base = mpl.colormaps["RdBu_r"]
cmap = LinearSegmentedColormap.from_list("RdBu_mid", base([0.15, 0.5, 0.85]))

# ---------- 函数：实现单个 log2FoldChange → 十六进制颜色 ----------
def fc_to_color(lfc):
    # 截断到 [-3, 3]：超过 ±3 的基因统一用最深色，两侧规则相同
    lfc = min(max(lfc, -3), 3)
    # 归一化到 [-1, 1]，再从色带上查出 RGB 三个 0~1 的小数
    r, g, b, _ = cmap(norm(lfc))
    # 乘 255 取整，拼成 KEGG Mapper 需要的 "#RRGGBB" 格式
    return "#{:02X}{:02X}{:02X}".format(round(r * 255), round(g * 255), round(b * 255))

# ---------- 第 3 步：写出着色文件 ----------
# 第二列为 "背景色,前景色"：背景色按差异倍数渐变，前景色统一黑色
color_file = output_dir / f"{comparison}_{pathway_id}_colors.txt"
mapper_input = pd.DataFrame({
    "kegg_id": lfc_per_kegg.index,
    "color": lfc_per_kegg.map(fc_to_color) + ",#000000",
})
mapper_input.to_csv(color_file, sep="	", index=False, header=False)
print(color_file)
```

![spo04011 MAPK signaling pathway - yeast 通路着色文件](/转录组数据分析/KEGG通路1.png)

### 2.3 在 KEGG Mapper 中制作并保存通路图

1. 打开 [KEGG Mapper Color](https://www.kegg.jp/kegg/mapper/color.html) 页面，选择 **other org**，在旁边输入 `spo`。
2. 粘贴 2.2 节生成的着色文件内容，也可以用 **Or upload file** 直接上传着色文件。
3. 勾选 **Use uncolored diagrams**，让底图使用未着色版本；同时勾选 **Split boxes for multi-coloring**，这样一个方框内包含多种配色时，会在图上把方框拆分着色。

   ![数据导入界面](/转录组数据分析/KEGG通路5.png)

4. 点击 **Exec**。结果页会列出包含输入基因的所有通路，找到并打开 **MAPK signaling pathway - yeast (spo04011) **。

   ![通路选择界面](/转录组数据分析/KEGG通路4.png)

5. 点击带颜色的方框，或将鼠标停在方框上，即可查看该条目包含哪些基因。可用 2.1 节的匹配结果文件 `15min_vs_0min_spo04011_genes.csv`，逐一核对基因的 ID、变化方向和差异倍数。
6. 通过页面上方的 `Download` 选项选择格式保存通路图。保存后应检查结果是否保留了红蓝标记：如果浏览器下载的是未着色的原始底图，可以先用浏览器的打印预览确认色块，再把当前着色页面另存为 PDF。

   ![Download 选项](/转录组数据分析/KEGG通路2.png)

### 2.4 结果与解读

![MAPK 通路绘图效果](/转录组数据分析/KEGG通路3.png)

**图上的方框标签为酿酒酵母基因名。** KEGG 04011 通路图以酿酒酵母为骨架绘制，裂殖酵母基因按同源关系映射到相应方框；鼠标悬停或点击方框时弹出的，才是用于着色的 spo 基因 ID。因此，解读时需区分“框名” (如 Sko1) 与“框内基因” (如 spo 的 `atf1`、`pcr1`) 。建议对照 2.1 节导出的 `15min_vs_0min_spo04011_genes.csv` 逐框核对。

**一个方框可对应多个基因；以 Sko1 为例，该框被拆分为粉色和红色两半。** 该框在 KEGG 条目中登记了两个基因：`atf1` (spo:2540329) 和 `pcr1` (spo:2542047) ，二者均为 ATF/CREB 家族转录因子。两者在本比较组中均上调，但幅度不同：`atf1` 的 log2FoldChange 约为 1.26，对应浅粉色；`pcr1` 约为 2.73，对应更深的红色。勾选 **Split boxes for multi-coloring** 后，方框会按基因拆分着色。这正是渐变方案的价值所在：同一位置上两个基因方向一致但幅度不同；若采用固定红蓝双色，这一信息就会丢失。值得一提的是，`atf1` 是酿酒酵母 Sko1 (受 Hog1 MAPK 调控的 ATF/CREB 因子) 的同源基因，而该框在通路中恰好位于渗透胁迫应答的转录调控位置，与山梨醇处理相呼应。

**一个基因也可能出现在多个位置。** `spk1` (spo:2542474，MAP 激酶，log2FoldChange 约为 −2.21) 同时挂在 Fus3 和 Kss1 两个框上。因此，KEGG 通路图中的色块数与命中基因数未必相等。

无色节点仅说明本次着色输入未命中该位置；原因可能是基因未通过差异表达阈值、缺少可用的检验结果，或 ID 未能映射到 KEGG。需回到原始差异表和 1.2 节的映射结果加以区分。

图注可写为：“裂殖酵母 MAPK 信号通路 (spo04011) ，方框标签为酿酒酵母同源基因名。红色和蓝色分别标记 15 分钟相对 0 分钟上调与下调的基因，颜色越深表示差异倍数越大 (|log2FC| = 3 处封顶) ；筛选条件为调整后 P 值 < 0.05 且 |log2FC| ≥ 1。”如需进一步讨论胁迫应答的信号转导，可结合采样设计、胁迫表型和关键蛋白磷酸化证据展开。

---

本文以裂殖酵母 MAPK 信号通路为例，完成了 KEGG 通路图的可视化展示。至此，“富集分析 → 气泡图 → 通路图”的可视化链条已完整：气泡图回答“哪些通路显著受影响”，通路图回答“通路中哪些基因发生变化、变化方向如何、变化幅度多大”。换物种或换比较组时，只需重建 ID 映射表并调整色阶范围，整套流程即可直接复用。

若各位读者在复现过程中遇到 bug，有更好的整理思路或对本系列后续更新的建议，抑或发现本教程尚有可优化之处，欢迎发送邮件至 aurorahiker@163.com 与笔者交流。本系列后续如有新的绘图需求或读者反馈较多的问题，笔者会不定期增补；此外，笔者也将恢复分子对接系列的更新，敬请期待。

---

## 参考与引用

1. Kanehisa, M.I.; Los Alamos sequence analysis package for nucleic acids and proteins. Nucleic Acids Res. 10, 183-196 (1982).
2. Kanehisa, M., Klein, P., Greif, P., and DeLisi, C.; Computer analysis and structure prediction of nucleic acids and proteins. Nucleic Acids Res. 12, 417-428 (1984).
3. Fujibuchi, W., Goto, S., Migimatsu, H., Uchiyama, I., Ogiwara, A., Akiyama, Y., and Kanehisa, M.; DBGET/LinkDB: an integrated database retrieval system. Pacific Symp. Biocomputing 1998, 683-694 (1997).
4. Kanehisa, M.; Linking databases and organisms: GenomeNet resources in Japan. Trends Biochem Sci. 22, 442-444 (1997).