---
title: RNA-seq基因表达矩阵分析实战(5)——GO与KEGG富集气泡图的美化与封装
tags:
  - 转录组数据分析
  - Python 入门
  - 数据可视化
series: RNA-seq基因表达矩阵分析实战
categories:
  - RNA-seq基因表达矩阵分析实战
author: AuroraHiker
date: 2026-12-22 01:00:00
---

上一篇博客使用 DAVID 完成了富集分析，并绘制了简单气泡图。作为报告或论文用图，它还有几处不足：

- **图例：** 气泡大小图例的刻度取值零散，且图例可能遮挡气泡；
- **无显著性标识：** 无法区分边缘显著与高度显著的条目；
- **分类混排：** BP、MF、CC 三个分类混排，长条目名称难以阅读。
- **重点不突出：** 显著条目过多时图形拥挤，且按显著性排序靠前的条目未必是研究的重点。

本篇以上一篇博客 {% post_link RNA-seq基因表达矩阵分析实战-4-——富集分析与气泡图绘制 %} 末尾的 GO/KEGG 富集结果为数据基础，从简单气泡图出发，逐步绘制适合报告和论文使用的富集气泡图：用气泡颜色映射 FDR，在图上直接展示显著性；将气泡大小图例的刻度调整为 5 或 10 的倍数；将 BP、MF、CC、KEGG 等分类分面展示、各自独立成区；当显著条目过多时，结合研究背景人工指定需展示的条目 (完整结果保留在附表中)。

---

## 1. 数据准备

### 1.1 导入模块和数据

> 示例富集结果下载：
>
>1. [KEGG富集结果](/转录组数据分析/KEGG富集示例.csv)
>2. [GO富集结果](/转录组数据分析/GO富集示例.csv)

```python
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt
import numpy as np
from matplotlib.gridspec import GridSpec, GridSpecFromSubplotSpec;

# ---- 数据读取 ----
file =  "./result/GO富集示例.csv"
data = pd.read_csv(file)
data.head()
```

运行结果如下：

| Index | Category | Term | Count | List Total | Pop Hits | Pop Total | P-Value | Benjamini | Fold Enrichment | Bonferroni | FDR | Fisher Exact | Full Term | User Ids |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| 0 | GOTERM_CC_ALL | plasma membrane | 64 | 418 | 363 | 5006 | 5.460000e-09 | 0.000002 | 2.11 | 0.000002 | 0.000002 | 2.270000e-09 | GO:0005886~plasma membrane | SPBC4F6.09,SPBC1685.13,SPAC17A2.01,SPAC1F12.05... |
| 1 | GOTERM_MF_ALL | transmembrane transporter activity | 52 | 331 | 304 | 4195 | 6.960000e-08 | 0.000048 | 2.17 | 0.000048 | 0.000048 | 2.850000e-08 | GO:0022857~transmembrane transporter activity | SPBC4F6.09,SPBC725.10,SPAC17A2.01,SPAC1639.02C... |
| 2 | GOTERM_BP_ALL | transmembrane transport | 54 | 357 | 343 | 4594 | 4.150000e-07 | 0.000675 | 2.03 | 0.000675 | 0.000666 | 1.840000e-07 | GO:0055085~transmembrane transport | SPBC4F6.09,SPBC725.10,SPAC17A2.01,SPAC1639.02C... |
| 3 | GOTERM_MF_ALL | transporter activity | 53 | 331 | 347 | 4195 | 2.080000e-06 | 0.000721 | 1.94 | 0.001440 | 0.000709 | 9.780000e-07 | GO:0005215~transporter activity | SPBC4F6.09,SPBC725.10,SPAC17A2.01,SPAC1639.02C... |
| 4 | GOTERM_CC_ALL | cell periphery | 77 | 418 | 547 | 5006 | 2.240000e-06 | 0.000471 | 1.69 | 0.000942 | 0.000469 | 1.240000e-06 | GO:0071944~cell periphery | SPBC4F6.09,SPBC1685.13,SPAC17A2.01,SPAC1F12.05... |

### 1.2 显著性筛选

这一步不是必须的：如果研究只关注特定通路或生理过程，可以不筛选，直接展示重点条目。但大多数研究中，我们只关心显著富集的条目：

```python
sign_terms = data[data['FDR'] <= 0.05].copy()
# 仅保留绘图需要的列
sign_terms = sign_terms[['Category', 'Term', 'Fold Enrichment', 'Count', 'P-Value', 'FDR']]
sign_terms.head()
```

> `data['FDR']` 可替换为其他显著性指标：`Benjamini`、`Bonferroni` (多重检验校正 p 值) ，或在数据较少、有实验证据支撑时用未校正的 `P-Value` 作为宽松标准。

运行结果如下：

| Index | Category | Term | Fold Enrichment | Count | P-Value | FDR |
|---:|---|---|---:|---:|---:|---:|
| 0 | GOTERM_CC_ALL | plasma membrane | 2.11 | 64 | 5.46e-09 | 2.28e-06 |
| 1 | GOTERM_MF_ALL | transmembrane transporter activity | 2.17 | 52 | 6.96e-08 | 4.75e-05 |
| 2 | GOTERM_BP_ALL | transmembrane transport | 2.03 | 54 | 4.15e-07 | 0.000666 |
| 3 | GOTERM_MF_ALL | transporter activity | 1.94 | 53 | 2.08e-06 | 0.000709 |
| 4 | GOTERM_CC_ALL | cell periphery | 1.69 | 77 | 2.24e-06 | 0.000469 |

### 1.3 指定需要展示的条目

富集结果可能包含几十到几百个条目，全部绘制会导致图形拥挤，也会模糊课题的研究重点。做法是通读每个分类下的显著条目，手动指定与研究对象相关性高的条目。上节的阈值筛选和本节的人工挑选是两种策略：前者服务于统计显著性，后者服务于研究叙事，允许纳入 FDR 略高于阈值的边缘条目。因此本节的筛选仍从完整结果 data 开始。

示例数据来自裂殖酵母高渗应激时间 course 研究<sup><a href="#ref1">[1]</a></sup>：野生型菌株经 1 M sorbitol 处理，取 0、15、30、60、120、180 分钟样本，此处比较应激后 15 分钟与 0 分钟对照。原论文报告渗透压应激早期下调基因富集于跨膜转运，因此我们重点关注膜转运相关条目：

```python
plot_terms = data.copy()
plot_terms["Term"] = plot_terms["Term"].str.strip()  # 防 DAVID 导出表里的首尾空格

# 膜转运主题：
# 已去掉冗余条目：amino acid transport 与 amino acid transmembrane transport
# 基因集完全相同；transporter activity 与 transmembrane transporter activity
# Jaccard 0.98，各保留信息量更大的一条

transport_terms = [
    # BP：生物学过程
    "transmembrane transport", 
    "amino acid transmembrane transport",
    "import across plasma membrane",
    "metal ion transport",
    # MF：分子功能
    "transmembrane transporter activity",
    "amino acid transmembrane transporter activity",
    "metal ion transmembrane transporter activity", 
    # CC：细胞组分
    "plasma membrane",
]
plot_terms = plot_terms[plot_terms["Term"].isin(transport_terms)]

# 清单写错时立刻报错
assert not plot_terms.empty, "筛选结果为空：检查 Term 拼写 (注意 BP/MF 后缀差异) "
print(plot_terms[["Category", "Term", "Count", "FDR"]])
```

运行结果如下：

| Index | Category | Term | Count | FDR |
|---:|---|---|---:|---:|
| 0 | GOTERM_CC_ALL | plasma membrane | 64 | 0.000002 |
| 1 | GOTERM_MF_ALL | transmembrane transporter activity | 52 | 0.000048 |
| 2 | GOTERM_BP_ALL | transmembrane transport | 54 | 0.000666 |
| 13 | GOTERM_BP_ALL | amino acid transmembrane transport | 13 | 0.054200 |
| 22 | GOTERM_MF_ALL | amino acid transmembrane transporter activity | 12 | 0.018400 |
| 36 | GOTERM_BP_ALL | import across plasma membrane | 11 | 0.123000 |
| 55 | GOTERM_MF_ALL | metal ion transmembrane transporter activity | 11 | 0.158000 |
| 74 | GOTERM_BP_ALL | metal ion transport | 13 | 0.175000 |

---

## 2. 绘图

### 2.0 绘图主题设置

依然沿用本系列前几篇博客的绘图主题设置:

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

### 2.1 基础气泡图绘制

先用上一篇的画法把 8 个条目画出来，作为优化的起点：

```python
fig, ax = plt.subplots(figsize=(10, 4))
sns.scatterplot(
    data=plot_terms,
    x="Fold Enrichment",
    y="Term",
    hue="Category",
    size="Count",
    sizes=(40, 260),
    alpha=0.8,
    ax=ax,
)
ax.set_xlabel("Fold Enrichment")
ax.set_ylabel("")
ax.grid(axis="x", linestyle="--", alpha=0.35)
fig.tight_layout()
plt.show()
```

![图2-1 GO 富集基础气泡图](/转录组数据分析/GO富集气泡图1.png)

这张图存在很多问题：

- 图例画在数据区内部；
- `Count` 图例刻度是数据里的原始值 (11、12、13、52、54、64) ，不够规整；
- `Category` 还是 DAVID 导出表里的标签 `GOTERM_BP_ALL`，可读性差；
- 没有显著性标识。

接下来，我们一起逐项优化这些缺点。

### 2.2 添加显著性色标

连续的渐变色可以直观地标示气泡的显著性水平。然而，原始 FDR 值通常极小，在色彩上难以区分，因此改用 -log10 转换后的 FDR 作为颜色映射指标。需要注意的是，DAVID 输出的 `P-Value/FDR` 可能小到被存成 `0.0`，导致 `-log10(0) = inf` ，会导致色标显示异常。因此在绘制前，需对显著性指标做下限保护：

```python
plot_df = plot_terms.copy()          # 不修改筛选后的数据框
plot_df['log10FDR'] = -np.log10(plot_df['FDR'].clip(lower=1e-300))
```

完成显著性指标的范围调整后，即可绘制带色块注释的富集气泡图，步骤如下：

1. **绘制主图**

    ```python
    # 获取 log10FDR 的最大和最小值，作为显著性色块的坐标轴区间
    vmin, vmax = plot_df['log10FDR'].min(), plot_df['log10FDR'].max()

    # 根据颜色绘制气泡图主图
    fig, ax = plt.subplots(figsize=(9, 4))
    sns.scatterplot(
        data=plot_df,
        x="Fold Enrichment",
        y="Term",
        hue='log10FDR', # 颜色映射列
        size="Count",
        sizes=(100, 500),
        palette='plasma',   # 填充配色方案
        hue_norm=(vmin, vmax),  # 固定颜色数值范围，保证与色标一致
        alpha=1,
        legend=False,            # 颜色和大小都改用自定义图例，先关掉默认图例
        ax=ax,
        zorder=5,
    )
    ```

2. **绘制渐变色标**

    先构造颜色标度数据：

    ```python
    # np.linspace(vmax, vmin, 256) 生成从 vmax 递减到 vmin (注意顺序是高→低) 的，256 个等间隔数值，确保色带匹配对应值
    # reshape(行数, 列数) 重塑数组为指定形状，-1 表示自动匹配
    p_values = np.linspace(vmax, vmin, 256).reshape(-1, 1)   # 顶部 = vmax = 最显著
    ```

    然后在主图右侧创建色标子图：

    ```python
    # 在图右侧新建一个独立的坐标轴 cax，位置 [水平坐标(左边), 垂直坐标(底边), 宽, 高]
    cax = fig.add_axes([0.92, 0.15, 0.025, 0.7])
    ```

    变量 `cax` 保存色标子图对象：所有与色标相关的调整都作用于 `cax`，与主图相关的调整作用于 `ax`。色标子图的绘制与美化如下：

    ```python

    # 填充渐变色带
    # cmap='plasma'：plasma 配色，深紫->亮黄 渐变
    # extent=[0, 1, vmin, vmax]：色带在坐标系中占据 x∈[0,1]、y∈[vmin, vmax] 的区域
    cax.imshow(p_values, aspect='auto', cmap='plasma', extent=[0, 1, vmin, vmax])

    # 不需要 x 轴刻度
    cax.set_xticks([])

    # 添加 Y 轴刻度
    cax.set_yticks([vmin, vmax])
    cax.set_title(r'-log$_{10}$(FDR)', fontsize=12, pad=10)
    cax.yaxis.tick_right()

    # 主图轴标题设置
    ax.set_xlabel('Fold Enrichment')
    ax.set_ylabel('')
    plt.show()
    ```

![图2-2 有显著性注释的 GO 富集气泡图](/转录组数据分析/GO富集气泡图2.png)

### 2.3 分面展示

KEGG 富集结果通常无需分面展示，但 GO 富集结果包含生物过程 (BP) 、分子功能 (MF) 、细胞组分 (CC) 三个大类，通过分面可以直观区分条目所属类别；此外，当条目较少时，分面还能实现 KEGG 与 GO 的合并展示。

分面展示的本质仍是绘制组合图：每个子图负责一个类别。但如果各子图独立绘制，会带来两个问题：

- **注释刻度不统一：** 每个子图各自取色标和大小范围，导致坐标尺度彼此不可比——可能出现 FDR=0.002 的点比 FDR=0.02 的点颜色更偏紫 (更不显著) ，或 count=60 的点小于 count=120 的点；图例也会重复出现 3 次。
- **作图密度不统一：** 各分类包含的条目数差异悬殊，有的分类可能有 10 条数据，有的只有 1 条；若简单地三等分画布，会造成数据分布疏密失衡。

因此，绘图前需要先“统一度量衡”，再按类别切分子图。

1. **统一度量衡**

    ```python
    plot_df = plot_terms.copy()

    # 统一气泡大小：以全表 (而非单个分面) 的 Count 范围为基准
    CMIN, CMAX = plot_df['Count'].min(), plot_df['Count'].max() # 基因数的最小、最大值
    SPAN = CMAX - CMIN  # 基因数差值 (极差) 
    plot_df['bubble_size'] = 100 + (plot_df['Count'] - CMIN) / SPAN * 400  # 映射到 100–500

    # 统一显著性色标 (同 2.2，此处为保持连贯性再次列出) 
    plot_df['log10FDR'] = -np.log10(plot_df['FDR'].clip(lower=1e-300))
    vmin, vmax = plot_df['log10FDR'].min(), plot_df['log10FDR'].max()
    ```

2. **固定绘制分类的顺序**

    ```python
    # 期望的分类顺序
    desired_order = ['GOTERM_BP_ALL', 'GOTERM_MF_ALL', 'GOTERM_CC_ALL', 'KEGG_PATHWAY']

    # 提取数据中实际存在的分类名
    cats_in_data = list(pd.unique(plot_df['Category']))

    # 期望顺序优先，其余分类殿后，得到最终绘图顺序
    categorys = [c for c in desired_order if c in cats_in_data]   # 期望顺序优先
    categorys += [c for c in cats_in_data if c not in categorys]  # 其余分类殿后
    print('分面顺序:', categorys)
    ```

    分类原始名称并不适合直接用于分面展示，因此还需设置分类标签的映射关系。读者可按需选用下列长、短两套标签：

    ```python
    # 长标签
    long_names = {'GOTERM_BP_ALL': 'Biological Process',
                'GOTERM_MF_ALL': 'Molecular Function',
                'GOTERM_CC_ALL': 'Cellular Component',
                'KEGG_PATHWAY': 'KEGG'}

    # 短标签
    short_names = {'GOTERM_BP_ALL': 'BP',
                'GOTERM_MF_ALL': 'MF',
                'GOTERM_CC_ALL': 'CC',
                'KEGG_PATHWAY': 'KEGG'}
    ```

3. **创建组合图**

    由于各分类的条目数量事先不确定，分面的数量和高度都需要根据数据本身计算得出：
    - 基于各分类的条目数划分分面高度；
    - 基于分类数量划分分面个数。

    ```python
    # 计算各分面的条目数量
    heights = [(plot_df['Category'] == c).sum() for c in categorys]
    n_all = len(plot_df)

    # 设置单个条目占据的高度
    high = 0.9

    # 创建画布：高度 = 单条目高度 × 总条目数，保证行距随数据量自适应
    fig = plt.figure(figsize=(10, high * n_all))

    # 划分主图与显著性色带两个区域

    gs_main = GridSpec(1, # 行
                    2, # 列
                    figure=fig,
                    width_ratios=[9.5, 0.5],  # 横向比例：主图 : 色带 = 9.5 : 0.5
                    wspace=0.15) # 横向间隔

    # 在主图区域内按分类划分分面
    gs_left = GridSpecFromSubplotSpec(len(categorys),   # 行数=分类数
                                    1,    # 列
                                    subplot_spec=gs_main[0],  # 挂载位置
                                    height_ratios=heights,    # 纵向分布比例=各分类条目数
                                    hspace=0) # 纵向间隔
    ```

4. **绘制主图**

    ```python
    # 依次绘制各分面
    # enumerate 是 Python 内置函数，遍历可迭代对象时同时返回索引和元素
    for i, category in enumerate(categorys):
        # 抽取对应分类的条目，构建子数据框
        df_sub = plot_df[plot_df['Category'] == category]
        # 新建分面
        ax = fig.add_subplot(gs_left[i])
        sns.scatterplot(data=df_sub, x='Fold Enrichment', y='Term',
                        hue='log10FDR', hue_norm=(vmin, vmax), palette='plasma',  # 显著性参数 (全表统一) 
                        s=df_sub['bubble_size'],       # 气泡大小 (全表统一) 
                        alpha=1, legend=False, ax=ax, zorder=5)
        # 统一 x 轴区间，保证各分面横向可比
        ax.set_xlim(plot_df['Fold Enrichment'].min() - 0.5,
                    plot_df['Fold Enrichment'].max() + 0.5)

        # 设置 Y 轴区间，并颠倒 Y 轴方向
        # 绘图逻辑：条目按显著性排序，最显著条目位于 Y=0，其后依次为 1, 2, ... (最后一条为 条目数-1) ；
        # 将 Y 轴上下限倒置为 [条目数-0.5, -0.5]，使最显著条目显示在最上方；
        # 上下界各外扩 0.5，为每个条目留出适当间隔，避免气泡被裁切
        ax.set_ylim([len(df_sub) - 0.5, -0.5]) 

        ax.set_ylabel(short_names.get(category, category))  # 分类标签
        ax.yaxis.set_label_position('right')                # 分类标签置于右侧
        if i < len(categorys) - 1:
            ax.spines['bottom'].set_visible(False)  # 非底部分面：去掉下边框，消除分面中缝
        else:
            ax.set_xlabel('Fold Enrichment')        # 最底部分面：显示 x 轴标签
        if i > 0:
            ax.spines['top'].set_color('#808080')   # 灰色点划线作为分面分隔线
            ax.spines['top'].set_linestyle('-.')
    ```

5. **绘制显著性色标子图** (与 2.2 相同) 

    ```python
    cax = fig.add_subplot(gs_main[1])
    cax.imshow(np.linspace(vmax, vmin, 256).reshape(-1, 1), aspect='auto',
            cmap='plasma', extent=[0, 1, vmin, vmax])
    cax.set_xticks([])
    cax.set_yticks([vmin, vmax])
    cax.set_yticklabels([f'{vmin:.2f}', f'{vmax:.2f}'])
    cax.set_title(r'-log$_{10}$(FDR)', fontsize=12, pad=12)
    cax.yaxis.tick_right()
    cax.yaxis.set_label_position('right')
    ```

![图2-3 有显著性注释且分类展示的 GO 富集气泡图](/转录组数据分析/GO富集气泡图3.png)

### 2.4 优化气泡大小图例

默认的大小图例存在两个问题：一是取值直接沿用数据原始值，往往不是 5 或 10 的倍数，观感不够工整；二是图例默认绘制在主图内部，会遮挡数据区。本节在 2.3 分面展示的基础上继续优化：将图例刻度从数据原始值替换为 5 或 10 的倍数，并把大小图例移到右侧色标子图上，与显著性色标合并为统一的右侧注释栏。

图例示例值的选择应依据 Count 的跨度而定：跨度小时，1-3 个示例点足以说明大小梯度；跨度大时，3 个点过于稀疏，宜增加至 5 个。示例值的梯度 (取 5 还是 10 的倍数) 同样由数据跨度决定。

1. **根据Count跨度选择示例值**

    ```python
    # 跨度小：直接取最小、中位、最大三值的5整倍数，去重后保留 1–3 个示例值
    if SPAN < 40:
        overlap_mid = (CMIN + CMAX) / 2
        overlap_vals = [int(CMIN / 5) * 5, int(overlap_mid / 5) * 5, int(CMAX / 5) * 5]
        overlap_vals = sorted(set(overlap_vals)) 

    # 跨度中等：取 3 个 10 的倍数等间隔值
    elif SPAN < 60:
        overlap_label = int(CMAX / 30) * 10
        overlap_vals = [overlap_label, 2 * overlap_label, 3 * overlap_label]

    # 跨度大：取 5 个 10 的倍数等间隔值
    else:
        overlap_label = int(CMAX / 50) * 10
        overlap_vals = [overlap_label * k for k in range(1, 6)]
    ```

2. **构建图例句柄**

    用空数据散点 (plt.scatter([], [])) 按图例所需的尺寸和颜色预先绘制图例句柄，再传入图例：

    ```python
    handles, labels = [], []
    for overlap_val in overlap_vals:
        # 与主图一致的大小映射：100 + (Count - CMIN) / SPAN * 400
        size_val = 100 + (overlap_val - CMIN) / SPAN * 400
        handle = plt.scatter([], [], s=size_val, color='gray', alpha=0.8)
        handles.append(handle)
        labels.append(f'{overlap_val:.0f}')
    ```

3. **挂载到显著性色标子图**

    图例挂载在色标子图 cax 上，锚点坐标以画布比例给出，需按实际版式微调：

    ```python
    # 图例锚点位置 (画布比例坐标，依据版式微调) 
    overlap_pos = [0.9,0.6]
    size_legend = cax.legend(
        handles, labels,
        loc='upper left',
        bbox_to_anchor=(overlap_pos[0], overlap_pos[1]),  # 图例锚点，依据版式微调
        title='Count',
        title_fontsize=14,
        frameon=False,      # 不加图例边框
        scatterpoints=1,    # 每个图例项只画一个示例点
        handletextpad=1,    # 示例点与文字的间距
        borderpad=1.5,      # 图例内边距
        ncol=1,             # 图例单列排布
    )
    ```

通过本节的优化，已达到了预期效果，如图 2-4 所示：

![图2-4 GO 富集气泡图的最终优化效果](/转录组数据分析/GO富集气泡图4.png)

---

## 3. 模块化封装

跟随前文步骤实践至此，各位读者应当已经注意到，笔者在前文代码中已设计了不少兼容不同 GO/KEGG 结果的处理逻辑，并保留了许多可手动调整的参数。由于该功能使用频繁，这些设计都是为后续复用所做的准备。代码虽已足够完善、逻辑清晰，但绘图复用时篇幅较长，手动依次调参仍容易错漏，增加复用成本，因此有必要进行模块化封装。封装后，调用时只需修改几个简单参数。下面笔者将带领大家完成模块化封装。

### 3.0 封装前的设计

软件工程理念的基础知识见此前博客 {% post_link 告别意大利面条：7-个原则写出-Bug-无处可藏的整洁代码 %}，本篇不再赘述。封装前需先明确以下四点：

1. **封装层级：** 这是一个功能模块，还是针对同一对象的多个功能模块？应封装为函数，还是复杂到需要封装为类？

   这段代码本质上是一个绘图流程：虽然包含部分数据处理，但这些处理都服务于绘图，属于固定步骤。整体上，它实现的是“从输入的富集结果矩阵到输出图像”的完整过程，是单一功能模块，因此封装为一个函数即可。

2. **封装范围：** 从哪一部分开始封装？

    绘图风格 (配色、字体等) 可能需要用户按需自定义，不宜纳入封装；2.1 和 2.2 属于探索阶段代码，也不宜封装。应封装的是 2.3 + 2.4 的代码。

3. **输入接口：**  哪些参数是调用者需要修改的？哪些可以有预设值？模块正常运行最少需要哪些输入数据、有哪些取值范围限制？遇到哪些数据异常必须报错？

    模块正常运行，必须有包含分类、条目、基因数、富集倍数、显著性这五类信息的数据框输入，缺少以上任意一列时必须报出异常；除此之外的数据均可设预设值。用户需要修改的参数包括：

    - 配色方案；
    - 显著性色标的长度与位置、气泡大小图例的位置；
    - 单个条目占据的高度；
    - 整幅图的宽度、主图、注释的横向比例、间隔；
    - 输入数据框，及其中分类、条目、基因数、富集倍数、显著性各列的列名；
    - 显著性列的取值类型，["Bonferroni","FDR","Fisher Exact",未校正的*p*值]；
    - 是否对显著性取 -log10；
    - 分类的期望顺序，以及分类名的映射字典、是否自定义映射规则；
    - 是否以文件形式保存图像，以及保存路径、文件名、分辨率、格式。

4. **输出接口：** 是否需要输出？以哪种格式输出？

    函数返回 `fig` (及 `ax`) 对象即可：在交互环境中由 `plt.show()` 展示，需要存档时由调用者对返回对象调用 `savefig()`，或使用上面第 3 点中的保存参数。

### 3.1 封装

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
from matplotlib.gridspec import GridSpec, GridSpecFromSubplotSpec

def plot_enrichment_bubbles(
    df,
    # ---- 输入数据框的列名 (默认为 DAVID 列名) ----
    col_category='Category',       # 分类列
    col_term='Term',               # 条目列
    col_count='Count',             # 基因数列
    col_fe='Fold Enrichment',      # 富集倍数列
    col_sig='FDR',                 # 显著性列
    # ---- 显著性参数 ----
    sig_label=None,                # 色标标题中显示的显著性名称，默认取 col_sig
    log10_sig=True,                # 是否对显著性取 -log10
    # ---- 外观参数 ----
    palette='plasma',              # 显著性配色方案
    item_height=0.9,               # 单个条目占据的画布高度
    fig_width=10,                  # 整幅图的宽度
    width_ratios=(9.5, 0.5),       # 主图 : 色标 的横向比例
    wspace=0.13,                   # 主图与色标的横向间隔
    size_pos=(0.93,0.925),         # 大小图例锚点 (画布比例坐标，按版式微调) 
    cbar_len=0.7,                  # 色标长度 (占画布高度的比例，0-1) 
    cbar_bottom=0.13,              # 色标底边位置 (画布高度比例，0-1) 
    legend_loc='upper left',       # 图例哪个角对齐锚点
    legend_coordsys='figure',         # 'cax' 大小图例随色标联动 | 'figure' 大小图例独立
    # ---- 分类参数 ----
    category_order=None,           # 期望的分类顺序，None 用内置默认
    label_map='short',             # 'short' | 'long' | 自定义 dict
    sort_by_sig=True,              # 按显著性排序 (最显著在最上方) 
    # ---- 保存参数 ----
    save_path=None,                # 保存路径；None 只展示不保存
    save_format='png',
    dpi=300,
    # 内置分类标签映射 (DAVID 分类名) ，用户可输入为自定义字典
    SHORT_NAMES = {
        'GOTERM_BP_ALL': 'BP',
        'GOTERM_MF_ALL': 'MF',
        'GOTERM_CC_ALL': 'CC',
        'KEGG_PATHWAY': 'KEGG',
    },
    LONG_NAMES = {
        'GOTERM_BP_ALL': 'Biological Process',
        'GOTERM_MF_ALL': 'Molecular Function',
        'GOTERM_CC_ALL': 'Cellular Component',
        'KEGG_PATHWAY': 'KEGG',
    },
    # 内置分类展示顺序
    DEFAULT_ORDER = ['GOTERM_BP_ALL', 'GOTERM_MF_ALL', 'GOTERM_CC_ALL', 'KEGG_PATHWAY']

):
    """绘制分面富集气泡图：颜色映射显著性 (可选 -log10 变换) ，大小映射基因数。

    右侧注释栏包含显著性色标与 Count 大小图例，图例刻度自动取 5 或 10
    的倍数。必需列 (分类、条目、基因数、富集倍数、显著性) 缺失时抛出
    KeyError。

    Parameters
    ----------
    df : pd.DataFrame
        富集结果表，需含上述五类信息列，支持 GO BP/MF/CC 与 KEGG 等混排。

    Returns
    -------
    (fig, ax, cax) : 主图与色标的坐标轴对象，便于后续微调。
    """
    # ================= 1. 输入校验 =================
    required = [col_category, col_term, col_count, col_fe, col_sig]
    missing = [c for c in required if c not in df.columns]
    if missing:
        raise KeyError(f'输入数据框缺少必需列: {missing} (可用对应参数重命名列)')
    if df.empty:
        raise ValueError('输入数据框为空，无法绘图')

    plot_df = df.copy()

    if legend_coordsys not in ('cax', 'figure'):
        raise ValueError(
            f"legend_coordsys 只能是 'cax' 或 'figure'，收到: {legend_coordsys!r}")

    # ================= 2. 统一度量衡 =================
    # 气泡大小：以全表 (而非单个分面) 的 Count 范围为基准，映射到 100-500
    cmin, cmax = plot_df[col_count].min(), plot_df[col_count].max()
    span = cmax - cmin
    if span == 0:
        plot_df['_bubble_size'] = 300.0   # 所有条目基因数相同：统一取中等大小
    else:
        plot_df['_bubble_size'] = 100 + (plot_df[col_count] - cmin) / span * 400

    # 显著性：可选 -log10 变换；FDR 可能为 0.0，需下限保护防 inf
    if log10_sig:
        plot_df['_sig_plot'] = -np.log10(plot_df[col_sig].clip(lower=1e-300))
        cbar_title = rf'$-\log_{{10}}$({sig_label or col_sig})'
    else:
        plot_df['_sig_plot'] = plot_df[col_sig]
        cbar_title = sig_label or col_sig
    vmin = plot_df['_sig_plot'].min()
    vmax = max(plot_df['_sig_plot'].max(), vmin + 1e-9)   # 防 vmin == vmax 色标退化

    # ================= 3. 分类顺序与标签 =================
    desired = category_order if category_order is not None else DEFAULT_ORDER
    cats_in_data = list(pd.unique(plot_df[col_category]))
    categories = [c for c in desired if c in cats_in_data]      # 期望顺序优先
    categories += [c for c in cats_in_data if c not in categories]  # 其余殿后

    if isinstance(label_map, str):
        labels = LONG_NAMES if label_map == 'long' else SHORT_NAMES
    elif label_map is None:
        labels = SHORT_NAMES
    else:
        labels = label_map                       # 自定义映射字典

    # ================= 4. 图例示例值 (按 Count 跨度分档) =================
    if span == 0:
        overlap_vals = [cmin]
    elif span < 40:
        # 跨度小：最小值向上取整、中位与最大值向下取整到 5 的倍数，
        # 去重并限定在数据范围内
        overlap_mid = (cmin + cmax) / 2
        vals = [-(-cmin // 5) * 5, int(overlap_mid / 5) * 5, int(cmax / 5) * 5]
        overlap_vals = sorted({v for v in vals if cmin <= v <= cmax}) or [cmin]
    elif span < 60:
        # 跨度中等：3 个 10 的倍数等间隔值 (下限保护，防止取到 0) 
        overlap_label = max(int(cmax / 30) * 10, 10)
        overlap_vals = [overlap_label * k for k in (1, 2, 3)]
    else:
        # 跨度大：5 个 10 的倍数等间隔值
        overlap_label = max(int(cmax / 50) * 10, 10)
        overlap_vals = [overlap_label * k for k in range(1, 6)]

    # ================= 5. 布局：画布与分面 =================
    heights = [(plot_df[col_category] == c).sum() for c in categories]
    n_all = len(plot_df)
    fig = plt.figure(figsize=(fig_width, item_height * n_all))

    # 主图 + 色标两个区域
    gs_main = GridSpec(1, 2, figure=fig, width_ratios=list(width_ratios),
                       wspace=wspace)
    # 主图区域内按分类划分分面，高度比例 = 各分类条目数
    gs_left = GridSpecFromSubplotSpec(len(categories), 1,
                                      subplot_spec=gs_main[0],
                                      height_ratios=heights, hspace=0)

    # ================= 6. 主图 =================
    xmin, xmax = plot_df[col_fe].min() - 0.5, plot_df[col_fe].max() + 0.5
    for i, category in enumerate(categories):
        df_sub = plot_df[plot_df[col_category] == category]
        if sort_by_sig:
            df_sub = df_sub.sort_values(col_sig, ascending=True)  # 最显著排最前
        ax = fig.add_subplot(gs_left[i])
        sns.scatterplot(data=df_sub, x=col_fe, y=col_term,
                        hue='_sig_plot', hue_norm=(vmin, vmax), palette=palette,
                        s=df_sub['_bubble_size'], alpha=1, legend=False,
                        ax=ax, zorder=5)
        # 统一 x 轴区间，保证各分面横向可比
        ax.set_xlim(xmin, xmax)
        # y 轴倒置：最显著条目 (Y=0) 在最上方；上下界各外扩 0.5 防裁切
        ax.set_ylim([len(df_sub) - 0.5, -0.5])
        ax.set_ylabel(labels.get(category, category))   # 分类标签置于右侧
        ax.yaxis.set_label_position('right')
        if i < len(categories) - 1:
            ax.spines['bottom'].set_visible(False)  # 非底部分面：去下边框消除中缝
        else:
            ax.set_xlabel(col_fe)                   # 最底部分面：显示 x 轴标签
        if i > 0:
            ax.spines['top'].set_color('#808080')   # 灰色点划线作为分面分隔
            ax.spines['top'].set_linestyle('-.')

    # ================= 7. 显著性色标 =================
    cax = fig.add_subplot(gs_main[1])
    # 色标的纵向长度与位置：保持横向范围不变，仅按参数调整底边与高度
    pos = cax.get_position()
    cax.set_position([pos.x0, cbar_bottom, pos.width, cbar_len])
    cax.imshow(np.linspace(vmax, vmin, 256).reshape(-1, 1), aspect='auto',
               cmap=palette, extent=[0, 1, vmin, vmax])
    cax.set_xticks([])
    cax.set_yticks([vmin, vmax])
    cax.set_yticklabels([f'{vmin:.2f}', f'{vmax:.2f}'])
    cax.set_title(cbar_title, fontsize=12, pad=12)
    cax.yaxis.tick_right()
    cax.yaxis.set_label_position('right')

    # ================= 8. 大小图例 (挂载到色标子图) =================
    handles, labels_leg = [], []
    for val in overlap_vals:
        size_val = 100 + (val - cmin) / span * 400 if span else 300.0
        handle = plt.scatter([], [], s=size_val, color='gray', alpha=0.8)  # 空数据示例点
        handles.append(handle)
        labels_leg.append(f'{val:.0f}')
    
    legend_kwargs = dict(
        loc=legend_loc,
        bbox_to_anchor=tuple(size_pos),
        title='Count', title_fontsize=14, frameon=False,
        scatterpoints=1, handletextpad=1, borderpad=1.5, ncol=1,
    )
    if legend_coordsys == 'figure':
        legend_kwargs['bbox_transform'] = fig.transFigure
    cax.legend(handles, labels_leg, **legend_kwargs)

    # ================= 9. 保存与返回 =================
    if save_path:
        fig.savefig(save_path, format=save_format, dpi=dpi, bbox_inches='tight')
    return fig, ax, cax
```

通过默认参数调用函数：

```python
plot_enrichment_bubbles(plot_terms)
```

![图3-1 绘图函数调用效果](/转录组数据分析/GO富集气泡图5.png)

---

本篇承接上一篇的简单气泡图，依次完成了指定展示条目、显著性颜色映射、BP/MF/CC/KEGG 分面展示、气泡大小图例规整化，最后将全部代码封装为一个便于复用的绘图函数。至此，本系列的更新计划基本完成，暂告一段落。

若各位读者在复现过程中遇到 bug，有更好的整理思路或对本系列后续更新的建议，抑或发现本教程尚有可优化之处，欢迎发送邮件至 aurorahiker@163.com 与笔者交流。本系列后续如有新的绘图需求或读者反馈较多的问题，笔者会不定期增补；此外，笔者也将恢复分子对接系列的更新，敬请期待。

---

## 参考与引用

<ol class="reference-list"> 
    <li id="ref1"> 
        Leong HS, Dawson K, Wirth C, et al. A global non-coding RNA system modulates fission yeast protein levels in response to stress. <em>Nature Communications</em>. 2014;5:3947. 
        <a href="https://doi.org/10.1038/ncomms4947">doi:10.1038/ncomms4947</a> 
    </li> 
</ol>