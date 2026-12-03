# 数学与 C++ 英语术语表

三份 Markdown 笔记，覆盖微积分、线性代数、C++ 三块。表格结构统一为 **词条 | 词性 | 音标 | 释义 | 常见搭配**，可直接粘进 Obsidian / Typora，也能转成 Anki 卡片。

## 文件

| 文件 | 内容 | 词条数 |
|---|---|---|
| [calculus-glossary.md](calculus-glossary.md) | 微积分：极限、导数、积分、级数、多元微积分 | 35 |
| [linear-algebra-glossary.md](linear-algebra-glossary.md) | 线性代数：矩阵、行列式、特征值、向量空间、线性映射、方程组 | 39 |
| [cpp-glossary.md](cpp-glossary.md) | C++：类与对象、继承多态、模板、作用域、值类别、标准库 | 39 |
| [calculus-glossary-table.md](calculus-glossary-table.md) | 微积分的单表精简版（只有一张表，适合打印） | 35 |

三份笔记都按"**分组表格 + 易混词对比 + 公式/代码怎么念 + 词形变化 + 书写规范**"组织，不只是一张词表。

## 词性缩写

| 缩写 | 含义 | 例 |
|---|---|---|
| n. | 名词 | limit, matrix, closure |
| v. | 动词 | override, move |
| adj. | 形容词 | implicit, orthogonal |
| adv. | 副词 | inline（作副词时） |
| 专名 | 专有名词，多作定语 | Riemann |
| 限定符 | C++ 关键字作限定用 | const |

## 跨学科同形词

同一个词在三门课里含义不同，读英文材料最容易在这里卡住：

| 词 | 数学义 | 编程义 | 提醒 |
|---|---|---|---|
| **vector** | 向量：向量空间的元素 | `std::vector`：动态数组容器 | 最典型的假朋友；英文里说 "std vector" 才指容器 |
| **span** | 张成：所有线性组合的集合 | C++20 `std::span`：连续内存视图 | 名字借自"一段区间"，与线性代数无关 |
| **matrix** | 矩阵 | 无内建类型，常用 `vector<vector<T>>` 模拟 | 代码里 `matrix` 多是变量名 |
| **kernel** | 核：映射为零的输入集合 | 操作系统内核 | 同一拼写，两个领域 |
| **image** | 像：映射的值域 | 镜像（Docker image）、图片 | 学术写作里几乎总是"像" |
| **range** | 值域/像 | `std::ranges`、range-based for | 线代教材用 `range` 指值域，C++ 指区间 |
| **reference** | 引用（文献） | 引用（对象别名） | 读论文和读代码各取一义 |
| **template** | 模板（写作/排版） | 模板（泛型机制） | 同形，语境区分 |
| **basis / base** | 基（basis，复数 bases） | 基类（base class） | 拼写只差一个字母，含义无关 |

## 怎么用

**当词表背**：每天挑一组（比如"向量空间"13 个词），先遮住释义自测，再看"常见搭配"确认会用。

**当写作手册**：卡壳时按主题查——写证明查"容易混淆的词"，写英文注释查"C++ 书写规范"。

**转 Anki**：三列表格（词条 / 词性 / 释义）可直接转 TSV 导入；若用 Markdown 导入插件，选表格模式即可。想更省事，把每节表格复制到一张新表，去掉音标列，正面放词条、背面放释义 + 搭配。

**注意**：词条按主题分组、不是字母序，查词请用编辑器搜索（`Ctrl+F`）而不是按首字母翻。

## 维护

- 微积分有两份：`calculus-glossary.md` 是带讲解的完整笔记，`calculus-glossary-table.md` 是单表精简版；改动释义时两份要同步。
- 新增词条时，先想清楚放哪个主题组，再补"常见搭配"——没有搭配的词条背了也不会用。
- 专名（Riemann、Laplacian、Gram–Schmidt）首字母大写；`eigen-`、`-space` 类复合词的连写/分写规则见各文件末尾的书写规范。
