# C++ 英语词汇表（C++ Glossary）

> **用途**：读 cppreference、看会议演讲、写英文注释和 commit message 时对照。共 39 个词条，按语言机制分组。
> **约定**：音标以英式为主；`n.` 名词、`v.` 动词、`adj.` 形容词、`限定符` 关键字作限定用。术语以 C++20 为准，个别标注 C++11/17。

## 目录

- [1. 类与对象](#1-类与对象)
- [2. 继承与多态](#2-继承与多态)
- [3. 模板与泛型](#3-模板与泛型)
- [4. 名字、作用域与链接](#4-名字作用域与链接)
- [5. 指针、引用与值类别](#5-指针引用与值类别)
- [6. 函数、运算符与错误处理](#6-函数运算符与错误处理)
- [7. 类型与内存](#7-类型与内存)
- [8. 容易混淆的词](#8-容易混淆的词)
- [9. 代码怎么念](#9-代码怎么念)
- [10. 词形变化速查](#10-词形变化速查)
- [11. 书写规范提醒](#11-书写规范提醒)

## 1. 类与对象

| 词条 | 词性 | 音标 | 释义 | 常见搭配 |
|---|---|---|---|---|
| **class** | n. | /klɑːs/ | 类：用户定义类型，封装数据与操作 | base class；abstract class；class template |
| **object** | n. | /ˈɒbdʒɪkt/ | 对象：类的实例；也指内存中一块具类型的存储 | object-oriented；temporary object；object file |
| **constructor** | n. | /kənˈstrʌktə(r)/ | 构造函数：对象创建时初始化 | default/copy/move constructor；initializer list |
| **destructor** | n. | /dɪˈstrʌktə(r)/ | 析构函数：对象销毁时清理资源 | virtual destructor；destructor is called automatically |
| **encapsulation** | n. | /ɪnˌkæpsjuˈleɪʃn/ | 封装：隐藏实现细节，只暴露接口 | data encapsulation；break encapsulation |
| **abstraction** | n. | /æbˈstrækʃn/ | 抽象：抽取本质接口，忽略实现 | data abstraction；leaky abstraction |
| **friend** | n./adj. | /frend/ | 友元；友元的：可访问私有成员的类或函数 | friend function；friend class；friend declaration |

> `object` 有歧义：OOP 里是"对象"，链接/编译语境里是"目标文件"（object file）。看上下文。

## 2. 继承与多态

| 词条 | 词性 | 音标 | 释义 | 常见搭配 |
|---|---|---|---|---|
| **inheritance** | n. | /ɪnˈherɪtəns/ | 继承：派生类复用/扩展基类 | single/multiple inheritance；inherit from |
| **polymorphism** | n. | /ˌpɒlɪˈmɔːfɪzəm/ | 多态：同一接口不同实现；运行时/编译时多态 | runtime polymorphism；dynamic dispatch |
| **virtual** | adj. | /ˈvɜːtʃuəl/ | 虚的：虚函数/虚继承，支持动态绑定 | virtual function；pure virtual；virtual destructor |
| **override** | v./n. | /ˌəʊvəˈraɪd/ | 重写/覆盖：派生类改写基类虚函数；`override` 说明符 | override specifier；override a virtual function |

> `override` 关键字（C++11）让编译器检查"确实覆盖了某个虚函数"，写错签名会直接报错，比不写安全。

## 3. 模板与泛型

| 词条 | 词性 | 音标 | 释义 | 常见搭配 |
|---|---|---|---|---|
| **template** | n. | /ˈtempleɪt/ | 模板：参数化类型/函数的泛型机制 | class template；function template；template parameter |
| **instantiation** | n. | /ɪnˌstænʃiˈeɪʃn/ | 实例化：用具体类型/值生成模板实例 | implicit/explicit instantiation |
| **specialization** | n. | /ˌspeʃəlaɪˈzeɪʃn/ | 特化：为特定模板参数提供专门实现 | full/partial specialization；explicit specialization |

> 顺序：写 `template` → 编译器按需 `instantiation` → 某个类型要特殊处理就 `specialization`。三者是"定义—生成—特例"的关系。

## 4. 名字、作用域与链接

| 词条 | 词性 | 音标 | 释义 | 常见搭配 |
|---|---|---|---|---|
| **namespace** | n. | /ˈneɪmspeɪs/ | 命名空间：避免名字冲突的作用域容器 | namespace scope；anonymous namespace；using namespace |
| **scope** | n. | /skəʊp/ | 作用域：名字可见的范围 | block scope；scope resolution operator `::` |
| **declaration** | n. | /ˌdekləˈreɪʃn/ | 声明：引入名字/类型，不分配存储 | forward declaration；declaration vs definition |
| **definition** | n. | /ˌdefɪˈnɪʃn/ | 定义：提供实体完整描述，函数给实现、对象分配存储 | one definition rule (ODR) |
| **initialization** | n. | /ɪˌnɪʃəlaɪˈzeɪʃn/ | 初始化：对象创建时赋初值 | copy/direct/list initialization；default member initializer |
| **static** | adj. | /ˈstætɪk/ | 静态的：静态存储期、静态成员、内部链接 | static member；static local variable；static_cast |
| **inline** | adj./adv. | /ˈɪnlaɪn/ | 内联：建议内联展开；C++17 起可修饰变量，也用于内联命名空间 | inline function；inline variable；inline namespace |

> `static` 一名三义：存储期（函数内静态变量）、类成员（属于类而非对象）、链接性（内部链接）。读到时要先判断是哪一种。

## 5. 指针、引用与值类别

| 词条 | 词性 | 音标 | 释义 | 常见搭配 |
|---|---|---|---|---|
| **reference** | n. | /ˈrefrəns/ | 引用：对象的别名，必须绑定且不可重绑定 | lvalue reference；const reference；reference collapsing |
| **pointer** | n. | /ˈpɔɪntə(r)/ | 指针：存储地址的对象，可为空、可重指向 | null pointer；smart pointer；pointer arithmetic |
| **lvalue** | n. | /ˈelvæljuː/ | 左值：有持久身份、可取地址的表达式 | lvalue reference；lvalue-to-rvalue conversion |
| **rvalue** | n. | /ˈɑːvæljuː/ | 右值：临时对象/将亡值，可被移动 | rvalue reference；xvalue；prvalue |
| **move** | v./n. | /muːv/ | 移动：移动语义，转移资源而非拷贝 | move constructor；move assignment；`std::move` |

> `std::move(x)` **本身不移动任何东西**，它只是把 `x` 强制转换成右值引用，真正搬资源的是移动构造/移动赋值。读作 "std move of x"。

## 6. 函数、运算符与错误处理

| 词条 | 词性 | 音标 | 释义 | 常见搭配 |
|---|---|---|---|---|
| **overload** | v./n. | /ˌəʊvəˈləʊd/ | 重载：同名不同参数（个数/类型/顺序）的函数或运算符 | function overload；overload resolution |
| **operator** | n. | /ˈɒpəreɪtə(r)/ | 运算符：运算符重载、运算符函数 | operator overloading；operator precedence |
| **lambda** | n. | /ˈlæmdə/ | lambda 表达式/匿名函数：内联可调用对象 | lambda expression；capture list |
| **closure** | n. | /ˈkləʊʒə(r)/ | 闭包：lambda 捕获环境后形成的可调用对象及其类型 | closure type；capture by reference |
| **exception** | n. | /ɪkˈsepʃn/ | 异常：错误处理机制，throw/catch | exception safety；`noexcept`；stack unwinding |
| **assertion** | n. | /əˈsɜːʃn/ | 断言：运行时条件检查；`static_assert` 为编译期 | `assert` macro；static assertion |

> 区别：`assert` 在 `NDEBUG` 下被移除，属于调试手段；`static_assert` 在编译期求值；`exception` 是运行期错误传播机制。三者不能互相替代。

## 7. 类型与内存

| 词条 | 词性 | 音标 | 释义 | 常见搭配 |
|---|---|---|---|---|
| **const** | 限定符 | /kɒnst/ | 常量/只读：不可修改的限定；const 成员函数承诺不改对象 | const correctness；const member function；const_cast |
| **aggregate** | n./adj. | /ˈæɡrɪɡət/ | 聚合体/聚合类型；聚合的：可用花括号逐成员初始化 | aggregate initialization；aggregate type |
| **alignment** | n. | /əˈlaɪnmənt/ | 对齐：对象地址需满足的边界要求 | `alignof`；`std::align`；over-aligned type |
| **allocator** | n. | /ˈæləkeɪtə(r)/ | 分配器：管理内存分配/释放的策略对象 | `std::allocator`；allocator_traits；stateful allocator |
| **container** | n. | /kənˈteɪnə(r)/ | 容器：存储元素的标准库类型 | sequence/associative container；container adaptor |
| **iterator** | n. | /ɪˈtəreɪtə(r)/ | 迭代器：泛化指针，遍历容器 | iterator category；iterator invalidation |
| **algorithm** | n. | /ˈælɡərɪðəm/ | 算法：`<algorithm>` 中的标准库算法 | `std::sort`；algorithm header |

> 聚合初始化要求类型是 aggregate（无用户声明构造函数、无私有/保护非静态成员、无虚函数等），一旦加了构造函数就不再是聚合体。

## 8. 容易混淆的词

**declaration / definition**：声明告诉编译器"有这么个名字、什么类型"；定义为函数提供实现、为对象分配存储。`extern int x;` 是声明，`int x;` 是定义。一个实体可以声明多次，只能定义一次（ODR）。

**overload / override**：`overload` 是同一作用域内**同名不同参数**（编译期选）；`override` 是派生类**改写基类虚函数**（运行期派发）。中文都常译"重载/重写"，英文绝不能互换。

**class / object / instance**：`class` 是类型，`object` 是内存中的实体，`instance` 强调"由某个类实例化而来"。说 "an object of class Foo"，不说 "an instance class Foo"。

**constructor / destructor**：构造在对象**出生**时自动调用，析构在**死亡**时自动调用。不要手动调析构函数（除非 placement new 等极少数场景），RAII 靠的就是这个自动性。

**virtual / pure virtual**：`virtual void f();` 有默认实现；`virtual void f() = 0;` 是纯虚函数，使类成为抽象类，不能实例化。

**lvalue / rvalue**：`lvalue` 有名字、可取地址、活得久；`rvalue` 是临时值。C++11 细分为 `lvalue`、`xvalue`（将亡值）、`prvalue`（纯右值），合称 `glvalue`/`rvalue`。

**move / copy**：`move` 转移资源所有权（源对象进入有效但未指定状态）；`copy` 复制一份。移动构造接受 `T&&`，拷贝构造接受 `const T&`。

**reference / pointer**：引用是别名，必须初始化、不能为空、不能改绑；指针是对象，可为空、可重指向、可做算术。函数参数优先 `const T&`，需要可空或重绑定时才用指针。

**encapsulation / abstraction / inheritance / polymorphism**：OOP 四词，`encapsulation` 管"藏"，`abstraction` 管"简"，`inheritance` 管"复用/扩展"，`polymorphism` 管"同一接口多种行为"。

**exception / assertion**：`exception` 处理**可恢复的运行时错误**（文件打不开、内存不足）；`assertion` 检查**程序员假设**，违反即 bug，release 版通常移除。

**scope / lifetime / linkage**：`scope` 是名字可见的范围（编译期概念）；`lifetime` 是对象存在的时间（运行期概念）；`linkage` 决定跨翻译单元能否找到同一实体。

## 9. 代码怎么念

| 写法 | 读法 |
|---|---|
| `std::vector<int>` | std vector of int |
| `std::map<std::string, int>` | std map of string to int |
| `T* p` | pointer to T / p is a pointer to T |
| `T& r` | reference to T |
| `T&& r` | rvalue reference to T |
| `const T& r` | const reference to T |
| `a::b` | a colon colon b（口语常读 b in namespace a） |
| `p->f()` | p arrow f |
| `x = y` / `x == y` | assignment / equality |
| `template<typename T>` | template with a type parameter T |
| `virtual void f() = 0;` | pure virtual function |
| `std::move(x)` | std move of x |
| `noexcept` | no except |
| `a \|\| b` | a or b（逻辑或） |
| `a \| b` | a bitwise or b |

## 10. 词形变化速查

| 名词 | 形容词 | 动词 |
|---|---|---|
| inheritance | — | inherit |
| polymorphism | polymorphic | — |
| encapsulation | — | encapsulate |
| abstraction | abstract | abstract（away） |
| construction | — | construct |
| destruction | — | destruct |
| instantiation | instantiable | instantiate |
| specialization | specialized | specialize |
| declaration | declarative | declare |
| definition | — | define |
| initialization | — | initialize |
| allocation | — | allocate |
| alignment | aligned | align |
| assertion | — | assert |
| iteration | — | iterate |
| overload | overloaded | overload |
| override | — | override |

## 11. 书写规范提醒

1. **大小写**：标准库类型小写（`std::vector`、`std::string`），用户类型习惯大写开头（`MyClass`）；宏全大写（`NDEBUG`、`NULL`）。
2. **`std::` 前缀**：正式文本和面试里说 "std vector"，不要省略成 "vector" 以致和数学向量混淆。
3. `override`、`final` 是**上下文关键字**，写在函数声明参数表之后：`void f() override;`，不是 `override void f();`。
4. `noexcept` 连写，中间没有空格或连字符。
5. `nullptr`（C++11）替代 `NULL` 和 `0`；说 "null pointer" 时不要写 "null point"。
6. `undefined behavior`（美式）/ `undefined behaviour`（英式）都行，缩写 UB；同一文档里统一拼写。
7. `std::move` 是**转换**不是**移动**；写注释时别说 "move the object here"，容易误导。
8. 模板参数用 `typename` 或 `class` 均可；C++20 起概念写作 `template<std::integral T>`。
