---
title: "408Debits"
date: 2026-12-06T13:04:52+08:00
draft: false
description: ""
categories: ["知识梳理"]
tags: ["计算机网络", "数据结构", "计算机组成原理", "操作系统"]
---

{{< katex >}}

## 一棵二叉树的前序序列和中序序列分别对应一种合法的进栈和出栈次序

```cpp
#include <iostream>
#include <cstring>
#include <stack>

using namespace std;

const int N = 100010;
const int M = 2 * N; // 二叉树每个节点最多2条出边

// 链式前向星变量
int h[N];       // 头指针，初始化为 -1
int e[M];       // 终点
int ne[M];      // 下一条边
int type[M];    // 边的类型：0表示左孩子，1表示右孩子
int idx;        // 边的索引

// 模拟栈轨迹所需的变量
stack<int> stk;

// 加边函数：x -> y, t: 0(左), 1(右)
void addEdge(int x, int y, int t) {
    e[idx] = y;
    type[idx] = t;
    ne[idx] = h[x];
    h[x] = idx++;
}

// 获取左孩子节点编号，如果没有返回 -1
int getLeft(int u) {
    for (int i = h[u]; i != -1; i = ne[i]) {
        if (type[i] == 0) return e[i];
    }
    return -1;
}

// 获取右孩子节点编号，如果没有返回 -1
int getRight(int u) {
    for (int i = h[u]; i != -1; i = ne[i]) {
        if (type[i] == 1) return e[i];
    }
    return -1;
}

// 模拟中序遍历的栈行为
void inorderSimulation(int root) {
    int curr = root;

    while (curr != -1 || !stk.empty()) {
        // 1. 一路向左，全部入栈
        while (curr != -1) {
            cout << "+" << curr << " "; // 入栈打印
            stk.push(curr);
            curr = getLeft(curr);
        }

        // 2. 左边没了，弹出栈顶
        curr = stk.top();
        stk.pop();

        // 3. 出栈打印
        cout << "-" << curr << " ";

        // 4. 转向右孩子
        curr = getRight(curr);
    }
    cout << endl;
}

int main() {
    // 优化 IO
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    // 初始化头指针
    memset(h, -1, sizeof h);
    idx = 0;

    /*
     * 构建如下二叉树:
     *       1
     *      / \
     *     2   3
     *    / \
     *   4   5
     */
    
    // 添加边：父节点, 子节点, 类型(0左 1右)
    addEdge(1, 2, 0); // 1 的左孩子是 2
    addEdge(1, 3, 1); // 1 的右孩子是 3
    addEdge(2, 4, 0); // 2 的左孩子是 4
    addEdge(2, 5, 1); // 2 的右孩子是 5

    int root = 1;
    
    cout << "栈轨迹模拟 (中序): ";
    inorderSimulation(root);
    // 预期输出: +1 +2 +4 -4 -2 +5 -5 -1 +3 -3

    return 0;
}
```


|遍历|对应关系|
|---|---|
|前序遍历|入栈顺序|
|中序遍历|出栈顺序|
|后序遍历|第二次出栈|


## 不同二叉树结构数量的计算

### 问题
如何计算 \( n \) 个节点的不同二叉树结构的种数？（以 6 个节点为例）

### 结论
\( n \) 个节点的不同二叉树结构数量等于第 \( n \) 个**卡特兰数** \( C_n \)。

特别地，当 \( n = 6 \) 时：

$$
C_6 = 132
$$

### 递推公式

定义 \( T(n) \) 为有 \( n \) 个节点的不同二叉树结构数量（左右孩子有区分，只看形状）。

$$
T(0) = 1 \quad \text{（空树）}
$$

$$
T(n) = \sum_{i=0}^{n-1} T(i) \cdot T(n-1-i) \quad (n \geq 1)
$$

其中 \( i \) 表示左子树的节点数，\( n-1-i \) 表示右子树的节点数。

#### 计算过程（到 n=6）

| n | T(n) | 计算过程 |
|---|------|----------|
| 0 | 1    | 空树 |
| 1 | 1    | 只有根 |
| 2 | 2    | \( T(0)T(1) + T(1)T(0) \) |
| 3 | 5    | \( T(0)T(2) + T(1)T(1) + T(2)T(0) \) |
| 4 | 14   | ... |
| 5 | 42   | ... |
| **6** | **132** | \( T(0)T(5)+T(1)T(4)+T(2)T(3)+T(3)T(2)+T(4)T(1)+T(5)T(0) \) |

### 公式法

卡特兰数的通项公式：

$$
T(n) = C_n = \dfrac{1}{n+1} \binom{2n}{n}
$$

当 \( n=6 \) 时：

$$
C_6 = \dfrac{1}{7} \binom{12}{6} = \dfrac{1}{7} \times 924 = 132
$$

### 递推公式的推导逻辑

一棵有 \( n \) 个节点的二叉树可拆分为：

1. 根节点（1 个）
2. 左子树（\( i \) 个节点）
3. 右子树（\( n-1-i \) 个节点）

由于左右子树相互独立，当左子树有 \( i \) 个节点时，结构种数为 \( T(i) \times T(n-1-i) \)。

将 \( i \) 从 0 到 \( n-1 \) 的所有情况求和，即得到递推公式。
