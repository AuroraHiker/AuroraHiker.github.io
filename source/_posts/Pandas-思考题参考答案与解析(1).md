---
title: Pandas 思考题参考答案与解析(1)
tags:
  - Python 入门
series:
  - Python 入门
categories:
  - Python 入门
author: AuroraHiker
date: 2026-11-28 06:00:00
---

这篇博客是 {% post_link Pandas-思考题：从-API-使用者到开发者 %} 的配套答案解析第一部分。感谢各位读者一路跟随本系列教程学习到这里。参考答案部分只展示笔者的解法；解法并不唯一，只要输入、处理、输出和边界条件均逻辑自洽，并能得到正确结果即可。

在本文中，笔者希望最终呈现的不仅是参考答案本身，还包括笔者更常用的一套 debug 思路与方法，以及如何借助已有知识解决待解决问题的思路。

建议先完成 {% post_link Python-入门：零基础编程速通指南 %} 和 {% post_link Pandas-简明教程 %}，或已掌握相关知识，并在完成习题后再阅读参考答案系列。直接查看答案会削弱习题的训练效果。

---

## 第 1 题

第一题是纠错题，旨在带领大家有意识地锻炼 debug 能力。为此，笔者在代码中“全面挖坑”，连注释部分也不例外。因为当一段代码出现 bug 时，这段代码的注释不一定正确；如果开发者理解无误、注释也一定正确，那它本就不该出现 bug。

### 1.1 题干解析

> 已知 `iris` 数据集实际只包含 **5 列**数据 (萼片长、萼片宽、花瓣长、花瓣宽、品种) 。如下方代码所示，该数据已被保存为 **制表符分隔 (.tsv)** 的文件。
>
> **要求**：请找出下列代码中的错误代码，并指明报错的具体原因。

```python
# 数据来源与保存 (读者无需修改此段)
import pandas as pd
import seaborn as sns
iris = sns.load_dataset('iris')
iris.to_csv('iris.tsv', sep='\t', index=False)  # 保存为 tsv
```

在第一段准备代码中，尽管笔者标注了“读者无需修改”，且整体逻辑正确，但也埋下了两个会导致后续代码报错的坑：

- `'iris.tsv', sep='\t'` 分隔符为制表符 ‘\t’，保存格式和扩展名均为‘tsv’；
- `index=False` 没有导出行索引列

所以，这段代码导出的文件如下：

![iris 导出结果](Pandas教程/第一题irisi输出结果.png)

因此，代码段 A、B 在读取阶段都只能以 TSV 格式读取，并依次得到sepal_length、sepal_width、petal_length、petal_width、species五列。

### 1.2 代码段 A 修改

**修改 1：调整读取格式与列数**

由题干解析可知，读取文件时应改为 TSV 格式，并且不再包含 id 列。

```python
# 代码段 A 原文
df_custom = pd.read_csv(
    'iris.csv',
    names=['id', 'SL', 'SW', 'PL', 'PW', 'SP'],  # 为全部 6 列命名
    usecols=['id', 'SL', 'SP'],                  # 按新列名筛选 (此时 usecols 传入列表)
    index_col='id',                               # 将 'id' 列设为行索引 (可直接传列名)
    dtype={'SL': float, 'SP': str}
)
print(df_custom.head())
```

修正文件格式并去除 id 列后：

```python
# 代码段 A 修改1 
df_custom = pd.read_csv(
    'iris.tsv',
    sep='\t',
    names=[ 'SL', 'SW', 'PL', 'PW', 'SP'],  
    usecols=['SL', 'SP'],
    dtype={'SL': float, 'SP': str}
)
print(df_custom.head())
```

**修改 2：设置`header`参数**

完成读取列数与格式修改后，又出现如下报错：

```text
ValueError: could not convert string to float: 'sepal_length'
```

报错信息表示：无法将字符串 'sepal_length' 转换为浮点数。但 'sepal_length' 明明是列名，理应不参与类型强制转换，为什么会变成待转换的值呢？我们去掉类型强制转换后再运行一次，查看导入结果：

```python
# 代码段 A
# 去掉变量类型强制转换的尝试
df_custom = pd.read_csv(
    'iris.tsv',
    sep='\t',
    names=[ 'SL', 'SW', 'PL', 'PW', 'SP']
    usecols=['SL', 'SP']
)
```

导入结果如下，预期中的表头变成了第一行数据：

|   | SL | SP |
|---|---|---|
| 0 | sepal_length | species |
| 1 | 5.1 | setosa |
| 2 | 4.9 | setosa |
| 3 | 4.7 | setosa |
| 4 | 4.6 | setosa |
| 5 | 5.0 | setosa |
| 6 | 5.4 | setosa |
| 7 | 4.6 | setosa |
| 8 | 5.0 | setosa |
| 9 | 4.4 | setosa |

问题似乎出在 header 参数上，于是查阅其官方定义<sup id="ref-readcsv-doc"><a href="#fn-readcsv-doc">[1]</a></sup>：

header 的取值范围: int，int 序列，'infer' 或 None，默认 'infer'。

而默认值的infer解释如下：

```text
'infer' (default): equivalent to header=0 when no names are passed, otherwise equivalent to header=None.
```

我们通常将这一默认参数理解为 `header = 0`，这是一个部分正确的理解。由官方文档可知，当未传入 `names` 参数时，`header = 0`；传入 `names` 时则等价于 `header = None`。

因此，需要显式指定 `header = 0`：

```python
# 代码段 A 修改 2 
df_custom = pd.read_csv(
    'iris.tsv',
    sep='\t',
    header = 0,
    names=[ 'SL', 'SW', 'PL', 'PW', 'SP'],  
    usecols=['SL', 'SP'],
    dtype={'SL': float, 'SP': str}
)
print(df_custom.head())
```

修改至此，代码段 A 即可顺利运行并完成导入。

### 1.3 代码段 B 修改

**修改 1：调整导入格式、列数与 `header`**

```python
# 代码段 B 原文
df_custom = pd.read_csv(
    'iris.csv',
    usecols=[0, 1, 5],          # 先筛选出第 1 列 (id)、第 2 列 (sepal_length) 和第 6 列 (species)
    names=['id', 'SL', 'SP'],   # 为筛选出的三列依次命名 (必须与 usecols 的列数一致)
    index_col=0,                # 将第一列 (id) 设为行索引
    dtype={'SL': float, 'SP': str}   # 指定类型
)
print(df_custom.head())
```

与代码段 A 相同，先去除id列，并将读取格式改为 TSV。需要注意的是，原文错误地认为存在 `index` 列，且该列占据了第一列；因此按数字指定列时，原文的整体列序号后移了一位，修改过程中需要相应调整序号。此外，由于指定了 `names` 参数，还需设置 `header=0`。

```python
# 代码段 B 修改1
df_custom = pd.read_csv(
    'iris.tsv',
    sep='\t',
    header = 0,
    usecols=[0,4],          
    names=['SL', 'SP'],
    dtype={'SL': float, 'SP': str}
)
print(df_custom.head())
```

至此，代码即可顺利运行。

### 1.4 附录：names + usecols 的组合策略与函数设计的底层逻辑

细心的读者可能已经发现，代码段 A、B 调用 `names` + `usecols` 组合的逻辑不同。

在代码段 A 中，似乎是先重命名，再根据新列名抽取列：

```python
# 代码段 A 节选
names=[ 'SL', 'SW', 'PL', 'PW', 'SP'],
usecols=['SL', 'SP']
```

但代码段 B 中，似乎是先抽取，再重命名：

```python
# 代码段 B 节选
usecols=[0,4],          
names=['SL', 'SP']
```

并且，A 调用时 `names` 参数在前；B 调用时 `names` 参数在后，难道函数中参数调用的顺序会引起操作顺序的变化，进而影响结果吗？

为了验证这个猜测，我们调换代码段 A、B 中 `names` + `usecols` 组合顺序，研究是否会引发结果差异：


```python
# 代码段 A 调换 names + usecols 组合顺序
df_custom = pd.read_csv(
    'iris.tsv',
    sep='\t',
    header = 0,
    usecols=['SL', 'SP'],
    names=[ 'SL', 'SW', 'PL', 'PW', 'SP'],  
    dtype={'SL': float, 'SP': str}
)
print(df_custom.head())
```

```python
# 代码段 B 调换 names + usecols 组合顺序
df_custom = pd.read_csv(
    'iris.tsv',
    sep='\t',
    header = 0,
    names=['SL', 'SP'],
    usecols=[0,4],          
    dtype={'SL': float, 'SP': str}
)
print(df_custom.head())
```

这两段代码都能正常运行，并且结果一致：

|idex | SL| SP|
|-|-|-|
|0|  5.1 | setosa|
|1 | 4.9 | setosa|
|2 | 4.7 | setosa|
|3 | 4.6 | setosa|
|4 | 5.0 | setosa|

这说明并不是组合顺序引发了结果差异。并且，Python 的关键字参数调用顺序本来就不应该影响语义；从开发者和使用者的效率来看，如果参数调用顺序会引发结果差异，那么一个拥有 30 个参数的函数就会产生多种不同顺序的组合，大大增加使用者和开发者的认知与维护负担，这是不必要的内耗。那么，为何会出现这种逻辑差异呢？

我们再尝试用原列名调用并重命名：

```python
df_custom = pd.read_csv(
    'iris.tsv',
    sep='\t',
    header = 0, 
    names=['SL', 'SP'],
    usecols=['sepal_length','species'],          
    dtype={'SL': float, 'SP': str}
)
print(df_custom.head())
```

无法顺利运行，且即使调整组合顺序，也会出现同样的报错，提示抽取参数的列名并不匹配：

```text
ValueError: Usecols do not match columns, columns expected but not found: ['sepal_length', 'species']
```

再尝试用完整的命名、坐标取列并调整参数顺序：

```python
df_custom = pd.read_csv(
    'iris.tsv',
    sep='\t',
    header = 0, 
    names=[ 'SL', 'SW', 'PL', 'PW', 'SP'],
    usecols=[0,4],          
    dtype={'SL': float, 'SP': str}
)
print(df_custom.head())
```

无论参数顺序如何，都能正确运行：

|idex | SL| SP|
|-|-|-|
|0|  5.1 | setosa|
|1 | 4.9 | setosa|
|2 | 4.7 | setosa|
|3 | 4.6 | setosa|
|4 | 5.0 | setosa|

经过以上尝试，大家或许已经有所猜想：按列名抽取与按列号抽取的代码逻辑很可能并不相同。更准确地说，按列号抽取的过程似乎与列重命名无关，而按列名抽取则似乎基于列重命名后的结果。其本质是函数底层逻辑的差异，而非参数调用顺序的差异。

以上推断完全基于我们自己的调试结果，我们可以通过查阅官方文档来确认该推断是否成立。当然，上述过程主要是为了展示笔者调试的过程与思路；在实际日常开发中，可以直接通过阅读官方文档解决问题。

```text
# 官方文档原文
usecols: Sequence of Hashable or Callable, optional

Subset of columns to select, denoted either by column labels or column indices. If list-like, all elements must either be positional (i.e. integer indices into the document columns) or strings that correspond to column names provided either by the user in names or inferred from the document header row(s). If names are given, the document header row(s) are not taken into account. For example, a valid list-like usecols parameter would be [0, 1, 2] or ['foo', 'bar', 'baz']. Element order is ignored, so usecols=[0, 1] is the same as [1, 0]. To instantiate a DataFrame from data with element order preserved use pd.read_csv(data, usecols=['foo', 'bar'])[['foo', 'bar']] for columns in ['foo', 'bar'] order or pd.read_csv(data, usecols=['foo', 'bar'])[['bar', 'foo']] for ['bar', 'foo'] order.

If callable, the callable function will be evaluated against the column names, returning names where the callable function evaluates to True. An example of a valid callable argument would be lambda x: x.upper() in ['AAA', 'BBB', 'DDD']. Using this parameter results in much faster parsing time and lower memory usage.
```

这段文字表明：一旦通过 `names` 指定列名，原表头即失效。此外，`usecols` 中元素的顺序会被忽略，输出列顺序仍按原始列顺序排列；但文档并未说明其实现顺序。

因此，要进一步确认这一问题，只能查看原始代码<sup id="ref-pandas-source"><a href="#fn-pandas-source">[2]</a></sup>。从调用 `usecols` 功能的原始代码可见，当传入 `names` 时，`names` 会作为第二个参数取代列名列表传入函数。

![调用 usecols 功能的原始代码](Pandas教程/usecols原始代码1.png)

`usecols` 相关函数的原始代码解析如下：从作者最初编写的注释可知，第二个参数（列名列表）仅在用户传入 `int` 列号时才会用到；结合函数逻辑来看，该参数用于比对需保留列的位置，最终统一按列位置实现功能。

```python
def _handle_usecols(
    self,
    columns: list[list[Scalar | None]], 
    usecols_key: list[Scalar | None], 
    num_original_columns: int,
) -> list[list[Scalar | None]]:
    """
    usecols_key 这个参数，只有在用户传了int（列号）时才不会用到。
    """
    
    col_indices: set[int] | list[int]
    # 先声明一个 int 容器变量 col_indices，用来存最终确定下来的“数字下标”。

    if self.usecols is not None:
        # 如果用户传了 usecols 参数（比如 usecols=[0, 1] 或 ['A', 'B']），才往下走。

        if callable(self.usecols):
            # Python 内置函数 callable ()，用于检查一个对象是否是可调用的，如函数、类。
            # 情况1：如果self.usecols可调用，用函数self._evaluate_usecols遍历所有列名，找出哪些列可保留，用True标记
            col_indices = self._evaluate_usecols(self.usecols, usecols_key)

        elif any(isinstance(u, str) for u in self.usecols):
            # 情况2：只要用户传的列表里【包含至少一个字符串】。

            if len(columns) > 1:
                # 如果表头有多行（len>1），强制用int，不允许用字符串，因为不知道字符串对的是哪一行。直接报错。
                raise ValueError(
                    "If using multiple headers, usecols must be integers."
                )
            
            col_indices = []
            # 注释：准备一个空列表，用来装转换好的数字下标。

            for col in self.usecols:
                # 遍历用户传进来的每一个元素。
                
                if isinstance(col, str): 
                    # （对象，类型）用于判断一个对象是否是一个已知的类型
                    # 如果是字符串（比如 '姓名'）。
                    try:
                        # 尝试如下操作
                        # 去完整的列名清单 (usecols_key) 里找这个字符串排在第几个位置。
                        col_indices.append(usecols_key.index(col)) 
                    except ValueError:
                        # 如果找不到（比如写了 '年龄'，但文件里只有 '年纪'），就报错。
                        self._validate_usecols_names(self.usecols, usecols_key)
                else:
                    # 如果是混合在里面的非字符串，（比如 ['姓名', 2] 里的 2），直接加进去。
                    col_indices.append(col)

        else:
            # 情况3：如果全是数字（比如 [0, 2]），进这里。这是【按列号抽取】的分支。

            missing_usecols = [
                # 注释：检查一下，用户传的数字是不是超出了总列数（比如文件只有3列，传了 [0, 5]）。
                col for col in self.usecols if col >= num_original_columns
            ]
            if missing_usecols:
                # 注释：如果越界了，发个警告，有的版本会直接报错。
                warnings.warn(
                    "Defining usecols with out of bounds indices is deprecated "
                    "and will raise a ParserError in a future version.",
                    FutureWarning,
                    stacklevel=find_stack_level(inspect.currentframe()),
                )
            
            col_indices = self.usecols
            # 检查无误后，直接把用户传的数字拿来当坐标用。

        # =========================================================
        # 走到这里，不管上面是哪种情况，col_indices 里一定装满了“数字下标”了。
        # 比如 [0, 2]。
        # =========================================================

        columns = [
            # 去遍历原本的表头（比如 ['姓名', '年龄', '城市']）。
            # 如果这一列的下标（i）在我们要的 col_indices 里，就把这列的名字（n）留下。
            [n for i, n in enumerate(column) if i in col_indices]
            for column in columns
        ]

        self._col_indices = sorted(col_indices)
        # 把确定下来的数字下标（排序后）保存起来。后面的代码会拿着这串数字去读文件里的真实数据。

    return columns
    # 返回被过滤后的表头。
```

以上函数最终实际传回的参数有两项：

1. 显式return：`columns`，即过滤后的表头，`str` 列表；
2. 通过类变量隐式返回：`self._col_indices` 储存保留列的列号；

此外，从调用方的引用代码可见，作者并未保留或使用显式返回的过滤后表头，而是使用了隐式返回的列下标。

```python
# 调用 usecols 功能的原始代码节选
                if self.usecols is not None:
                    # Set _use_cols. We don't store columns because they are
                    # overwritten.
                    self._handle_usecols(columns, names, num_original_columns) #并未保留返回的表头
                else:
                    num_original_columns = len(names)

                # 可见此处使用的是返回的坐标
                if self._col_indices is not None and len(names) != len(
                    self._col_indices
                ):
                    # 情况 1：当新列名和过滤后的列数不等，根据坐标挑选新列名给保留后的列命名
                    columns = [[names[i] for i in sorted(self._col_indices)]]
                else:
                    # 情况2：当二者等长，直接命名。
                    columns = [names]
```

总的来说，代码段 B 的调用方式很像“一个‘bug’跑不了，一堆‘bug’反而正确运行”。当然，我们至今仍无法确定这是否为作者有意为之；总之，这是一个有趣的特性，一个不会产生恶性 bug 的分支情况：

1. 因为保留的列用坐标表示，所以无需检索 `names`，使得该参数没有因与列数不对应而报错；
2. 因为在过滤后才重命名，二者意外地等长，最终成功正确命名。

![附录：usecols 相关函数的原始代码](Pandas教程/usecols原始代码.png)

### 1.5 附录：如何查阅包的源码？

首先需明确一点：我们查阅源码通常并非为了学习源码或帮助作者完善代码，而只是为了解答自己的困惑，例如官方文档和常见教程中未曾回答的问题，就像 1.4 节那样。这也意味着，我们不需要逐行阅读和理解源码，只需快速定位到令我们困惑的功能及其代码位置。

其次，不同版本的包源码存在差异，例如 pandas 不同版本之间必然有所差别。因此，开始查阅之前，务必确认自己所用包的版本。

我们可以借助 AI 工具帮助找到对应位置的源码。以 1.4 节为例，我查到自己使用的 pandas 是 2.3.0 版本，因此可以向任意可联网的 AI 提问：pandas 2.3.0 版本的包中，与 `usecols` 实现相关的代码在哪里？请给出对应的仓库位置，并指出它位于哪个函数的第几行。

同样，当我们受上下文所限、无法快速读懂原始代码时，也可以使用 AI 工具查阅对应函数、帮助逐行理解，甚至直接给出原因，例如：请帮我找出代码段 A 和 B（此处记得粘贴对应代码）在 pandas 2.3.0 中产生逻辑差异的底层代码位置，并加以解析。

但一定要人工检查、确认并理解，防止 AI 幻觉导致结果失真。

### 1.6 如何引入一个“雍正”？

回顾前文对 `read_csv` 的不彻底挖掘，我们可以提炼出一套专治各种 bug 的实用思路。**让每一步的职责清晰、结果可验证、先跑通再优化**是这套思路的核心。

1. **不必一步到位：**  如果某些工作并不复杂、后续操作中也能轻易实现，例如 `read_csv` 中的抽取特定列、重命名、设置列类型等，而开发者对相关参数又不够熟悉，就不必强求调用更多参数、一行代码直接完成。先读入数据，再在后续对应步骤中逐项处理，往往能有效避免参数交互导致的隐蔽 bug，比“一步到位”更可控。

2. **对于必须用的复杂参数，要直接检查对应版本的官方文档和示例：**  如果某个参数的功能是必须的，且仅凭已有知识较难实现，最好直接调用并认真阅读官方说明。至少要明确：取值范围、默认值、实际效果，以及**还有哪些参数会影响它**。很多 bug 不是单个参数写错，而是参数之间相互影响，前文 1.4 节就是典型：`usecols` 的列名抽取、列号抽取与 `names` 重命名两个参数的功能叠加后，引发了神奇而又复杂的情况，成功地让笔者本就不富裕的发量雪上加霜。

3. **控制变量法排查：**  回顾本文，笔者在所有需要测试和排查的地方，都是只改变、优化一个变量，随后观察效果，逐步优化。这样才能知道到底是哪个改动会导致结果如何变化。唯一例外是：已经确认问题根因后，可以直接一步到位修复；但在定位阶段，不要同时改多个参数。排查时最好记录“什么版本、什么输入、什么参数、什么输出”，形成可复现的最小案例。
4. **记录**：平时记录有代表性的 bug 或新学到的知识，可以收藏对应教程网址，也可以像写博客一样记录自己的理解与观点。久而久之，就会形成个性化的资料库，便于未来复用和参考。很多 bug 会在日后反复出现；记录时最好不仅收藏链接，也记下最小复现、根因和结论，这样下次遇到同类问题能快速搞定。

5. **尽可能显式调用，不依赖默认值:**  显式指定 `header`、`names`、`usecols` 等关键参数，既可以避免 `header` 这类默认值本身变动引发的 bug，也能让开发者明确知道自己的变量情况。显式优于隐式，验证优于猜测。优先使用显式返回、显式参数和可观察结果。

---

## 写在最后

第一题看起来只是简单地调整几个参数，但它的解读空间其实很大，能够串联起软件从开发到应用的全过程。即使是笔者自己，整理完这篇博客之后再回头阅读，也常常会有新的理解。

可能很多读者都是初学者，在读到 1.4 节、面对原始代码时会感到困惑。即使笔者已经尽量对关键代码逐句添加注释，大家仍然可能觉得陌生。这种疑惑完全正常：大家没有参与这段代码的开发，也没有看到完整的上下文，甚至不了解作者的命名方式。说实话，笔者阅读时也会有些懵。因此，也鼓励大家把这段代码复制下来，或者打开 Pandas 的原始代码仓库，借助 AI 逐句理解自己不熟悉的部分。经过两三轮阅读和追问，通常就能逐渐掌握代码的结构和关键参数。这不仅是在学习 Pandas，也是在锻炼代码阅读、接口分析和 Debug 能力，尤其是跨越多个函数理解接口与参数传递逻辑的能力。

如果在逐句解读后仍然觉得 1.4 节比较陌生，也没有关系。先理解基本的 Debug 思路和第三方库使用方法，等积累两三年开发经验后再回头看，很多内容可能就会变得容易理解。希望大家最终都能逐渐具备模块开发、调用、理解源码、定位关键信息等开发能力。

如果这篇博客中还有不够清晰全面的地方，或是读者朋友们想到了其他有意思的排查思路，又或者想分享自己的踩坑记录，欢迎发邮件至 aurorahiker@163.com 与笔者交流。大家一起学习、共同进步。下篇见！

---

## 参考资料

<hr>
<section class="footnotes">
  <ol>
    <li id="fn-readcsv-doc">
      <p>
        pandas.read_csv 官方文档：<a href="https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_csv.html" target="_blank" rel="noopener">https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_csv.html</a>
      </p>
      <a href="#ref-readcsv-doc" class="footnote-backref" aria-label="返回正文">↩</a>
    </li>
    <li id="fn-pandas-source">
      <p>
        笔者参考的原始代码链接为：<a href="https://github.com/pandas-dev/pandas/blob/5550fd982d5e4a8bf17eced76179513be8ed8170/pandas/io/parsers/python_parser.py" target="_blank" rel="noopener">5550fd9...python_parser.py</a><br>
        笔者所使用的 pandas 包原始代码链接为：<a href="https://github.com/pandas-dev/pandas/blob/v2.3.0/pandas/io/parsers/python_parser.py" target="_blank" rel="noopener">v2.3.0...python_parser.py</a>。<br>
        笔者所解读的代码在两个版本中总体逻辑一致，仅在报错和警告的位置上有所差异，因此笔者对二者进行了混用。各位读者请以自己所用版本对应的原始代码为准。
      </p>
      <a href="#ref-pandas-source" class="footnote-backref" aria-label="返回正文">↩</a>
    </li>
  </ol>
</section>