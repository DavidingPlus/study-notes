---
title: "Tiny LSM"
slug: "2c152fd7"
published: 2026-12-14 19:54:53
updated: 2026-12-14 20:04:00
category: ""
draft: false
lang: zh_CN
---

<meta name="referrer" content="no-referrer"/>

参考链接：

1. [Lab 介绍 - Tiny-LSM-Lab](https://vanilla-beauty.github.io/tiny-lsm/book/)
2. [Vanilla-Beauty/tiny-lsm: A KV storage engine based on LSM Tree, supporting Redis RESP](https://github.com/Vanilla-Beauty/tiny-lsm)

# Lab 1 跳表 SkipList

Lab 1 实现的是一个内存有序 KV 容器：既可以快速读写单个 Key，也可以按 Key 的顺序访问一段数据。后续的 MemTable 将以它为基础组织内存数据。

![跳表在 LSM Tree 中的位置](https://cdn.davidingplus.cn/images/2026/12/14/00-lsm-context.svg)

<!-- more -->

## 1. 跳表的基本原理

### 1.1 从有序链表到跳表

普通有序链表查找一个元素需要逐个比较；跳表则在底层链表之上增加若干层稀疏索引，通过高层指针跳过中间节点。

![多层双向跳表](https://cdn.davidingplus.cn/images/2026/12/14/01-skiplist.svg)

- Level 0 包含所有数据节点，高层只包含其中一部分。
- 每一层都是有序链表，节点一旦出现在某层，就一定出现在所有更低的层。
- HEAD 是哨兵节点，不存储业务 KV；图中省略尾部空指针。

> 本文数字 Key 均代表等长字符串，如 `"10"`、`"20"`，实际比较遵循字符串字典序。

### 1.2 查找过程

以查找 `"40"` 为例，从 HEAD 的最高活动层开始，先跳到 10，再跳到 30；继续向右会超过目标，于是下降，直到在 Level 0 找到候选节点 40。

![查找 40 的搜索路径](https://cdn.davidingplus.cn/images/2026/12/14/02-search.svg)

定位规则：只要后继 Key 小于目标 Key，就继续右移；否则下降一层。最终得到 Level 0 中目标 Key 的前驱，再检查后继是否匹配。

| 操作             | 期望时间 | 最坏时间 |
| ---------------- | -------- | -------- |
| 查找、插入、删除 | O(log n) | O(n)     |
| 全量遍历         | O(n)     | O(n)     |

期望空间复杂度为 O(n)。对数时间的分析以随机高度分布合理、最大层数足以覆盖数据规模为前提。

## 2. Lab 1.1：跳表的 CRUD

### 2.1 SkipNode 与 SkipList

跳表有两个视角：从 SkipList 的逻辑结构看，节点可能同时参与多层链表；从 SkipNode 的物理结构看，内存中只有一个节点对象。

![逻辑层级与物理节点的对应关系](https://cdn.davidingplus.cn/images/2026/12/14/03-node-layout.svg)

因此，节点内部需要为每一层分别维护 `m_forward[i]` 和 `m_backward[i]`。图中节点 10 的 `m_forward[0]`、`m_forward[1]` 指向同一个节点 20，而 `m_forward[2]` 指向节点 30。

纵向虚线只是同一节点在不同层级上的逻辑映射，不需要额外的上下指针；改变数组下标即可切换层级。

| 类型     | 主要职责                                              |
| -------- | ----------------------------------------------------- |
| SkipNode | 存储 KV、事务 ID，以及各层的前驱和后继                |
| SkipList | 管理 HEAD、最大层数、当前活动层数、容量与随机高度生成 |

HEAD 的指针数组按最大层数分配，普通节点则按自身的高度分配。

### 2.2 forward 与 backward 的所有权设计

![shared_ptr 与 weak_ptr 的关系](https://cdn.davidingplus.cn/images/2026/12/14/04-ownership.svg)

如果前驱和后继都使用 `shared_ptr`，相邻节点会互相持有所有权，外部引用消失后仍无法释放。因此后继使用 `shared_ptr`，前驱使用 `weak_ptr`，访问前驱时通过 `lock()` 获取临时强引用。

这种设计既保留了反向访问能力，又避免了循环引用。析构时逐步断开前向连接，还可以避免长链递归释放造成的栈深度问题。

### 2.3 randomLevel：随机决定节点高度

`randomLevel()` 决定新节点参与多少层链表，而不是决定它插入的位置。返回 4 表示该节点参与 Level 0～3。

![随机高度形成的索引结构](https://cdn.davidingplus.cn/images/2026/12/14/05-random-level.svg)

采用抛硬币式的随机晋升：初始高度为 1，每次以 50% 的概率增加一层，直到失败或达到最大层数。

![每层的晋升概率和期望节点数量](https://cdn.davidingplus.cn/images/2026/12/14/06-level-probability.svg)

例如 1024 个节点中，预计约 512 个进入 Level 1、256 个进入 Level 2。图中的概率表示节点**至少到达该层**的概率。

如果所有节点都只有一层，就退化为普通链表；如果所有节点的层数完全相同，各层也无法提供有效的稀疏索引。随机高度使跳表不必依赖全局重建或树旋转来保持期望意义上的平衡。

### 2.4 put：插入与更新

假设插入 Key `"25"`，随机高度为 2。

![插入节点前后及各层前驱](https://cdn.davidingplus.cn/images/2026/12/14/07-insertion.svg)

插入可以拆成两个阶段：

1. 从高层向低层搜索，同时记录目标位置在各层的前驱 `update[i]`。
2. 创建新节点，在其参与的每一层，将前驱、新节点、后继的双向指针重新连接。

`update` 是本次插入的临时路径记录，不是节点内部的 `m_backward`。如果新节点高度超过当前活动层数，新层的前驱为 HEAD，并更新活动层数。

相同 Key、相同事务 ID 的重复写入只更新 Value，不创建新的节点。本阶段通常使用事务 ID `0`，多版本数据的处理留到 Lab 5.1。

### 2.5 remove：物理删除

假设删除刚才插入的 25，只需在它参与的 Level 0 和 Level 1 分别执行局部重连。

![删除节点前后的双向连接变化](https://cdn.davidingplus.cn/images/2026/12/14/08-removal.svg)

找到目标节点后，通过它自身的 backward 和 forward 获得各层前驱与后继，直接让两者重新连接。如果后继为空，只更新前驱即可。最高活动层为空时可以降低当前层数，但至少保留一层。

注意区别：跳表的 `remove` 是物理删除，而 LSM 上层会使用删除标记（Tombstone）屏蔽磁盘中的旧值。只移除内存节点无法阻止旧 SSTable 数据被再次查询到。

### 2.6 get：单点查询

`get` 与 `put` 的定位思路相同，但不修改指针；它返回迭代器，而不是直接返回 Value。

| 调用           | Level 0 前驱 | 后继候选 | 返回结果         |
| -------------- | ------------ | -------- | ---------------- |
| `get("30", 0)` | 20           | 30       | 指向 30 的迭代器 |
| `get("35", 0)` | 30           | 40       | 空迭代器         |

### 2.7 size_bytes：容量统计

实验中的容量是逻辑数据字节数，不是实际堆内存占用：

`key.size() + value.size() + sizeof(uint64_t)`

| 操作                    | 容量变化 | 总容量 |
| ----------------------- | -------- | -----: |
| 插入 `("ab", "xyz", 0)` | +2 +3 +8 |   13 B |
| 插入 `("cd", "p", 0)`   | +2 +1 +8 |   24 B |
| 更新 `("ab", "x", 0)`   | -3 +1    |   22 B |
| 删除 `"cd"`             | -2 -1 -8 |   11 B |

容量不包括 vector、智能指针等对象开销。该统计值为后续 MemTable 的容量管理提供依据。

## 3. Lab 1.2：迭代器

### 3.1 BaseIterator 与 SkipListIterator

`BaseIterator` 抽象统一的迭代器访问接口，`SkipListIterator` 则将其落实到跳表节点。后续的其他存储组件可以拥有不同的内部组织方式，同时复用这一接口。

### 3.2 有序遍历

![迭代器沿着 Level 0 前进](https://cdn.davidingplus.cn/images/2026/12/14/09-iterator.svg)

跳表的高层用于搜索，**全量遍历只使用 Level 0**，否则会跳过数据。

| 接口           | 语义                              |
| -------------- | --------------------------------- |
| `begin()`      | 指向第一个实际数据节点，而非 HEAD |
| `end()`        | 空节点指针，表示尾后位置          |
| `operator++()` | 沿 Level 0 移至下一节点           |
| `operator*()`  | 读取当前节点的 KV                 |
| `operator==()` | 比较同类型迭代器指向的节点        |

无论插入顺序如何，遍历结果都按 Key 有序。例如依次插入 30、10、20，输出仍然是 10、20、30。

官方实验框架中，`is_end()` 检查节点指针是否为空；`is_valid()` 还要求 Key 非空。该规则是本实验的接口约定，不代表所有 KV 数据库都不支持空 Key。迭代器持有智能指针也不等同于并发安全。

## 4. Lab 1.3：范围查询

### 4.1 前缀查询

字符串按字典序排列时，相同前缀的 Key 自然形成连续区间。

![前缀 user 的左闭右开区间](https://cdn.davidingplus.cn/images/2026/12/14/10-prefix.svg)

`begin_preffix` 定位第一个匹配节点，`end_preffix` 定位匹配区间之后的第一个节点（保留官方接口中的拼写）。例如查找 `"user:"`，结果为 `user:01`、`user:02`、`user:03`。

没有匹配项时，首尾迭代器应相等；如果匹配区间延伸到跳表末尾，则结束迭代器就是全局 `end()`。

### 4.2 单调谓词查询

前缀只是连续范围的一种情况。`iters_monotony_predicate` 将其推广到通过函数描述的连续区间，要求谓词不仅能判断是否匹配，还能告诉跳表应该向哪个方向搜索。

![单调谓词的三种返回值](https://cdn.davidingplus.cn/images/2026/12/14/11-predicate.svg)

以查找 `["25", "60")` 为例：

```cpp
[](const std::string& key) -> int
{
    if (key < "25") return 1;   // 目标在右侧
    if (key >= "60") return -1; // 目标在左侧
    return 0;                    // 匹配
}
```

谓词的返回值必须随有序 Key 呈现 `正数 → 0 → 负数` 的分区（其中部分区间允许为空）。不能用一对迭代器表示离散匹配，例如只选择 10 和 50。

### 4.3 如何利用双向跳表定位边界

官方实验建议先利用高层索引找到任意匹配节点，再从该节点向左右两侧确定范围。

![从区间中的节点 40 向两侧确定边界](https://cdn.davidingplus.cn/images/2026/12/14/12-range-boundary.svg)

例子中先命中 40：向左通过 backward 找到最左匹配节点 30，向右通过 forward 找到最右匹配节点 50。最后取 50 在 Level 0 的后继 60 作为结束迭代器。

边界扩展时可以先尝试高层指针，只有下一跳仍在匹配区间内才移动；否则降低层级继续确认边界。如果只沿 Level 0 逐个扩展，定位范围的代价为期望 O(log n + k)，其中 k 为匹配节点数。

最终返回 `[begin, end)`，实际包含 30、40、50，**不包含 60**。没有匹配节点时，返回 `std::nullopt`。

```cpp
// result 是谓词查询返回的 optional 迭代器对
if (result)
{
    auto [first, last] = *result;
    for (auto it = first; it != last; ++it)
    {
        auto [key, value] = *it;
        // 使用匹配结果
    }
}
```

> 官方文档对谓词方向和结束迭代器的部分表述存在歧义。这里沿用上一版笔记中根据 `lab2` 源码提示与测试整理的方向约定和左闭右开语义。本阶段不展开事务可见性过滤。

## 5. 总结与复盘

Lab 1 的核心是三个设计：节点内部存储多层指针、随机高度建立稀疏索引、统一迭代器提供有序访问。双向连接则为物理删除以及谓词查询的向左回溯提供支持。

测试时重点关注以下边界：空跳表、重复插入、删除最高层唯一节点、容量统计、范围右端不存在、无匹配项、匹配区间延伸至末尾。实验测试入口为 `xmake run test_skiplist`。

相关源码集中于 `include/skiplist/skiplist.h`、`src/skiplist/skipList.cpp`、`include/iterator/iterator.h` 与 `test/test_skiplist.cpp`。

## 参考资料

- [Tiny-LSM 官方实验文档](https://vanilla-beauty.github.io/tiny-lsm/book/)
- [Lab 1.1：跳表的 CRUD](https://vanilla-beauty.github.io/tiny-lsm/book/lab1/lab1.1-SkipList-crud.html)
- [Lab 1.2：迭代器](https://vanilla-beauty.github.io/tiny-lsm/book/lab1/lab1.2-Iterator-query.html)
- [Lab 1.3：范围查询](https://vanilla-beauty.github.io/tiny-lsm/book/lab1/lab1.3-range-query.html)
- [Tiny-LSM 源码（lab2 分支）](https://github.com/Vanilla-Beauty/tiny-lsm/tree/lab2)



