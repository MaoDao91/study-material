# 线性代数英语词汇表（Linear Algebra Glossary）

> **用途**：读教材、看公开课、写作业时快速对照。共 39 个词条，按主题分组。
> **约定**：音标以英式为主；`n.` 名词、`v.` 动词、`adj.` 形容词。释义尽量保留教材里的说法（列空间、零空间、张成）。

## 目录

- [1. 矩阵与基本运算](#1-矩阵与基本运算)
- [2. 行列式与逆](#2-行列式与逆)
- [3. 特征值与特征向量](#3-特征值与特征向量)
- [4. 向量空间](#4-向量空间)
- [5. 线性映射](#5-线性映射)
- [6. 线性方程组](#6-线性方程组)
- [7. 容易混淆的词](#7-容易混淆的词)
- [8. 公式怎么念](#8-公式怎么念)
- [9. 词形变化速查](#9-词形变化速查)
- [10. 书写规范提醒](#10-书写规范提醒)

## 1. 矩阵与基本运算

| 词条 | 词性 | 音标 | 释义 | 常见搭配 |
|---|---|---|---|---|
| **matrix** | n. | /ˈmeɪtrɪks/（复 matrices /ˈmeɪtrɪsiːz/） | 矩阵：数按矩形阵列排列 | matrix multiplication；coefficient matrix；invertible matrix |
| **vector** | n. | /ˈvektə(r)/ | 向量：向量空间中的元素；列向量/行向量 | column vector；row vector；zero vector |
| **transpose** | n./v. | /ˈtrænspəʊz/（n.）、/trænsˈpəʊz/（v.） | 转置；转置：行列互换得到的矩阵或操作 | the transpose of A；A transpose |
| **identity** | n. | /aɪˈdentəti/ | 单位；恒等：单位矩阵 I，乘法单位元 | identity matrix；identity transformation |
| **zero** | n./adj. | /ˈzɪərəʊ/ | 零；零的：零矩阵/零向量/零元素 | zero matrix；zero vector |
| **diagonal** | n./adj. | /daɪˈæɡənl/ | 对角；对角的：对角矩阵、主对角线 | diagonal matrix；main diagonal；diagonalizable |
| **triangular** | adj. | /traɪˈæŋɡjələ(r)/ | 三角的：上三角/下三角矩阵 | upper/lower triangular matrix |
| **symmetric** | adj. | /sɪˈmetrɪk/ | 对称的：对称矩阵，A^T = A | symmetric matrix；skew-symmetric |
| **trace** | n. | /treɪs/ | 迹：方阵主对角线元素之和 | the trace of A；tr(A) |
| **rank** | n. | /ræŋk/ | 秩：矩阵列空间（= 行空间）的维数，即主元个数 | rank of a matrix；rank-nullity theorem |

> `rank` 和 `trace` 都是**一个数**，说 "the rank of A is 3"，不要说 "A has rank 3 ranks"。

## 2. 行列式与逆

| 词条 | 词性 | 音标 | 释义 | 常见搭配 |
|---|---|---|---|---|
| **determinant** | n. | /dɪˈtɜːmɪnənt/ | 行列式：方阵对应的标量，判断可逆性、算体积 | the determinant of A；det(A)；nonzero determinant |
| **inverse** | n./adj. | /ˈɪnvɜːs/（n.）、/ɪnˈvɜːs/（adj.） | 逆；逆的：逆矩阵/逆元 | inverse matrix；A inverse；invertible |
| **cofactor** | n. | /ˈkəʊfæktə(r)/ | 余子式：代数余子式，带符号的余子式 | cofactor expansion；C_ij = (−1)^(i+j) M_ij |
| **minor** | n. | /ˈmaɪnə(r)/ | 子式：删除第 i 行第 j 列后的行列式 | the (i, j) minor；minor of an entry |
| **adjugate** | n./adj. | /ˈædʒʊɡət/ | 伴随矩阵；伴随的：余子式矩阵的转置 | adjugate matrix；adj(A) |

> 关键关系：`A · adj(A) = det(A) · I`，所以 `A⁻¹ = adj(A) / det(A)`。`minor` 是行列式，`cofactor` 是它乘上符号，`adjugate` 是把 cofactor 排成矩阵再转置。

## 3. 特征值与特征向量

| 词条 | 词性 | 音标 | 释义 | 常见搭配 |
|---|---|---|---|---|
| **eigenvalue** | n. | /ˈaɪɡənvæljuː/ | 特征值：满足 Av = λv 的标量 λ | eigenvalue of A；characteristic polynomial；distinct eigenvalues |
| **eigenvector** | n. | /ˈaɪɡənvektə(r)/ | 特征向量：被矩阵变换为标量倍的向量 | eigenvector corresponding to λ；eigenbasis |
| **eigenspace** | n. | /ˈaɪɡənspeɪs/ | 特征空间：对应某特征值的特征向量加零向量构成的子空间 | the eigenspace for λ；eigenspace of A |

> `eigen-` 来自德语 "eigen"（自身的），整个词连写，不要写成 "eigen value" 或 "eigen-vector"。

## 4. 向量空间

| 词条 | 词性 | 音标 | 释义 | 常见搭配 |
|---|---|---|---|---|
| **span** | n./v. | /spæn/ | 张成/生成：向量所有线性组合构成的集合 | the span of v₁, …, vₖ；span the space |
| **basis** | n. | /ˈbeɪsɪs/（复 bases /ˈbeɪsiːz/） | 基：线性无关且张成该空间的向量组 | a basis for V；standard basis；change of basis |
| **dimension** | n. | /daɪˈmenʃn/ | 维数：基中向量的个数 | dim V；finite-dimensional |
| **subspace** | n. | /ˈsʌbspeɪs/ | 子空间：对加法和数乘封闭的非空子集 | subspace spanned by；closed under addition |
| **nullspace** | n. | /ˈnʌlspeɪs/ | 零空间：Ax = 0 的解空间，常写作 null space N(A) | null space of A；nullity |
| **columnspace** | n. | /ˈkɒləmspeɪs/ | 列空间：矩阵列向量的张成空间，常写作 column space C(A) | column space of A |
| **rowspace** | n. | /ˈrəʊspeɪs/ | 行空间：矩阵行向量的张成空间，常写作 row space | row space of A |
| **linear** | adj. | /ˈlɪniə(r)/ | 线性的：满足可加性与齐次性；线性映射/线性方程 | linear combination；linear map；linear system |
| **combination** | n. | /ˌkɒmbɪˈneɪʃn/ | 组合：线性组合 | linear combination；trivial combination |
| **independence** | n. | /ˌɪndɪˈpendəns/ | 无关性：线性无关，只有平凡组合为零 | linear independence；linearly independent |
| **dependence** | n. | /dɪˈpendəns/ | 相关性：线性相关，存在非平凡组合为零 | linear dependence；linearly dependent |
| **orthogonal** | adj. | /ɔːˈθɒɡənl/ | 正交的：内积为零；正交矩阵 Q^TQ = I | orthogonal vectors；orthogonal matrix |
| **orthonormal** | adj. | /ˌɔːθəʊˈnɔːml/ | 标准正交的：两两正交且长度均为 1 | orthonormal basis；Gram–Schmidt process |

> 四个 "-space" 词在教材里通常分写：`null space`、`column space`、`row space`；连写只用于笔记和代码里的变量名。

## 5. 线性映射

| 词条 | 词性 | 音标 | 释义 | 常见搭配 |
|---|---|---|---|---|
| **transformation** | n. | /ˌtrænsfəˈmeɪʃn/ | 变换：线性变换/映射 T: V → W | linear transformation；rotation matrix |
| **kernel** | n. | /ˈkɜːnl/ | 核：映射为零的输入集合 ker T | kernel of T；kernel = null space（矩阵情形） |
| **image** | n. | /ˈɪmɪdʒ/ | 像：映射的值域/像集 im T | image of T；image = column space（矩阵情形） |

> 对矩阵 A 而言：`kernel(A)` 就是 `null space`，`image(A)` 就是 `column space`。前者是映射的语言，后者是矩阵的语言，教材会混用。

## 6. 线性方程组

| 词条 | 词性 | 音标 | 释义 | 常见搭配 |
|---|---|---|---|---|
| **augmented** | adj. | /ɔːɡˈmentɪd/ | 增广的：把常数列接到系数矩阵右边得到的矩阵 | augmented matrix；[A \| b] |
| **homogeneous** | adj. | /ˌhɒməˈdʒiːniəs/ | 齐次的：Ax = 0，右端为零 | homogeneous system；nontrivial solution |
| **nonhomogeneous** | adj. | /ˌnɒnˌhɒməˈdʒiːniəs/ | 非齐次的：Ax = b，b ≠ 0 | nonhomogeneous system；particular solution |
| **consistent** | adj. | /kənˈsɪstənt/ | 相容的：方程组至少有一个解 | the system is consistent |
| **inconsistent** | adj. | /ˌɪnkənˈsɪstənt/ | 不相容的：方程组无解 | the system is inconsistent；no solution |

> 齐次方程组**永远**相容（至少有零解）；"无解"只可能出现在非齐次情形。

## 7. 容易混淆的词

**span / basis / dimension**：`span` 是"能张出多大一片"的集合；`basis` 是张成该空间的一组**最小**无关向量；`dimension` 是这组向量的**个数**。三者顺序是 span ⊇ basis → dimension。

**independence / dependence**：`linearly independent` 指只有全零系数才组合出零向量；`linearly dependent` 指存在不全为零的系数。注意副词是 `linearly`，不能说 "linear independent"。

**kernel / nullspace**、**image / columnspace**：数学对象相同，语言层次不同——kernel/image 属于映射，null space/column space 属于矩阵。证明里说 "ker T = {0} 推出 T 单射"，计算里说 "求 A 的零空间"。

**minor / cofactor / adjugate**：`minor` 只是删行删列后的行列式；`cofactor` 额外乘 (−1)^(i+j) 的符号；`adjugate` 是 cofactor 矩阵的转置。三个词常在同一段推导里出现，符号错一步全错。

**rank / nullity**：`rank + nullity = n`（列数），即秩–零化度定理。`nullity` 是零空间维数，不要和 `rank` 混着说。

**transpose / inverse / adjugate**：转置只是翻个身（A^T）；逆要满足 AA⁻¹ = I；伴随矩阵是算逆的中间产物。三者都常和 A 一起出现，看上下标区分。

**orthogonal / orthonormal**：`orthogonal` 只要求内积为 0；`orthonormal` 还要求每个向量长度为 1。正交矩阵的**列**是标准正交组。

**consistent / inconsistent**：主语是**方程组**（the system is consistent），不是"解"；常见错句 "the solution is consistent"。

## 8. 公式怎么念

| 写法 | 读法 |
|---|---|
| A^T | A transpose / the transpose of A |
| A⁻¹ | A inverse / the inverse of A |
| det(A) | the determinant of A（教材也常写成两根竖线夹住 A） |
| A_ij | A sub i j |
| Av = λv | A v equals lambda v |
| ker(T) | the kernel of T |
| im(T) | the image of T |
| span{v₁, …, vₖ} | the span of v one through v k |
| dim V | the dimension of V |
| rank(A) | the rank of A |
| nullity(A) | the nullity of A |
| [A \| b] | the augmented matrix A augmented by b |
| A = PDP⁻¹ | A equals P D P inverse |
| Q^TQ = I | Q transpose Q equals I |

## 9. 词形变化速查

| 名词 | 形容词 | 动词 |
|---|---|---|
| independence | independent | — |
| dependence | dependent | depend (on) |
| combination | — | combine |
| transformation | — | transform |
| diagonalization | diagonalizable | diagonalize |
| orthogonalization | orthogonal | orthogonalize |
| inversion | invertible / inverse | invert |
| transposition | — | transpose |
| symmetry | symmetric | symmetrize |
| consistency | consistent | — |
| homogeneity | homogeneous | — |
| nullity | — | — |

## 10. 书写规范提醒

1. **矩阵用大写字母**（A、B），**向量用小写粗体**（**v**）或带箭头（v⃗），标量用普通小写（λ、c）。混用会被扣分。
2. 转置统一写 `A^T`（教材常见），不要在同一份作业里混用 `A'`、`A^t`。
3. `eigenvalue`、`eigenvector`、`eigenspace` 全部连写；`eigen-` 不是独立前缀，不写 "eigen value"。
4. `null space`、`column space`、`row space` 在正式文本里分写；`nullspace` 只作笔记简写。
5. `basis` 的复数是 `bases`（/ˈbeɪsiːz/），不是 "basises"；`matrix` 的复数是 `matrices`。
6. "linearly independent" 是固定搭配，副词不能省；同理 "linearly dependent"。
7. 说方程组有解用 `consistent`，说矩阵可逆用 `invertible` 或 `nonsingular`，别把两者混用。
