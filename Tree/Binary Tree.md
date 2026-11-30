# Binary Tree 

## 1. What is a Binary Tree?

**Definition:**

A Binary Tree is a non-linear hierarchical data structure in which each node can have a maximum of two children.

These two children are called:
1. Left Child
2. Right Child

**Example:**

```text
              A
             / \
            B   C
           / \   \
          D   E   F
```

In this binary tree:
- A is the Root Node.
- B and C are children of A.
- D and E are children of B.
- F is the right child of C.

**Important Point:**

Every node in a binary tree can have:
- Zero children
- One child
- Two children

---

## 2. Structure of a Binary Tree in C

In C, a binary tree is represented using a linked list.

Each node contains three parts:

1. Data
2. Pointer to Left Child
3. Pointer to Right Child

**C Structure:**

```c
struct Node
{
    int data;
    struct Node *left;
    struct Node *right;
};
```

**Explanation:**

- `data` stores the value of the node.
- `left` stores the address of the left child.
- `right` stores the address of the right child.

---

## 3. Creating a Binary Tree Node in C

```c
#include <stdio.h>
#include <stdlib.h>

struct Node
{
    int data;
    struct Node *left;
    struct Node *right;
};

struct Node* createNode(int value)
{
    struct Node *newNode;

    newNode = (struct Node*)malloc(sizeof(struct Node));

    newNode->data = value;
    newNode->left = NULL;
    newNode->right = NULL;

    return newNode;
}

int main()
{
    struct Node *root;

    root = createNode(10);

    root->left = createNode(20);
    root->right = createNode(30);

    printf("Root Node: %d", root->data);

    return 0;
}
```

**Output:**

```text
Root Node: 10
```

**Tree Structure:**

```text
           10
          /  \
         20   30
```

---

## 4. Types of Binary Trees

### 1. Full Binary Tree (Strict Binary Tree)

A Full Binary Tree is a binary tree in which every node has either zero or exactly two children.

**Example:**

```text
              A
             / \
            B   C
           / \
          D   E
```

**Properties:**
- Every node has either 0 or 2 children.
- No node has exactly one child.

### 2. Complete Binary Tree

A Complete Binary Tree is a binary tree in which all levels are completely filled except possibly the last level.

The last level must be filled from left to right.

**Example:**

```text
              A
             / \
            B   C
           / \  /
          D   E F
```

**Properties:**
- All levels except the last are completely filled.
- The last level is filled from left to right.

### 3. Perfect Binary Tree

A Perfect Binary Tree is a binary tree in which all internal nodes have exactly two children and all leaf nodes are at the same level.

**Example:**

```text
              A
             / \
            B   C
           / \ / \
          D  E F  G
```

**Properties:**
- Every internal node has exactly two children.
- All leaf nodes are at the same level.
- Every level is completely filled.

### 4. Balanced Binary Tree

A Balanced Binary Tree is a binary tree in which the heights of the left and right subtrees of every node differ by at most 1.

**Example:**

```text
              A
             / \
            B   C
           /
          D
```

**Properties:**
- The height difference between left and right subtrees is at most 1.
- Searching can be efficient when the tree remains balanced.

### 5. Skewed Binary Tree

A Skewed Binary Tree is a binary tree in which every node has only one child.

There are two types:

**A. Left Skewed Binary Tree**

```text
          A
         /
        B
       /
      C
     /
    D
```

**B. Right Skewed Binary Tree**

```text
    A
     \
      B
       \
        C
         \
          D
```

**Properties:**
- Each node has only one child, except the leaf node.
- It behaves like a linked list.

---

## 5. Binary Tree Traversal

**Definition:**

Tree Traversal is the process of visiting every node of a tree exactly once in a specific order.

There are two main types:

1. Depth First Search (DFS)
2. Breadth First Search (BFS)

### A. Depth First Search (DFS)

DFS explores a branch of the tree before moving to another branch.

It has three main types:

**1. Inorder Traversal (Left → Root → Right)**

Steps:
1. Traverse the left subtree.
2. Visit the root node.
3. Traverse the right subtree.

**2. Preorder Traversal (Root → Left → Right)**

Steps:
1. Visit the root node.
2. Traverse the left subtree.
3. Traverse the right subtree.

**3. Postorder Traversal (Left → Right → Root)**

Steps:
1. Traverse the left subtree.
2. Traverse the right subtree.
3. Visit the root node.

**Example Tree:**

```text
              A
             / \
            B   C
           / \
          D   E
```

**Traversal Outputs:**

| Traversal | Output |
|---|---|
| Inorder | D B E A C |
| Preorder | A B D E C |
| Postorder | D E B C A |

### B. Breadth First Search (BFS)

BFS visits nodes level by level from left to right.

It uses a Queue data structure.

**Example:**

```text
              A
             / \
            B   C
           / \
          D   E
```

**BFS Output:**

```text
A B C D E
```

---

## 6. Binary Tree Traversal Programs in C

**Inorder Traversal:**

```c
void inorder(struct Node *root)
{
    if(root != NULL)
    {
        inorder(root->left);
        printf("%d ", root->data);
        inorder(root->right);
    }
}
```

**Preorder Traversal:**

```c
void preorder(struct Node *root)
{
    if(root != NULL)
    {
        printf("%d ", root->data);
        preorder(root->left);
        preorder(root->right);
    }
}
```

**Postorder Traversal:**

```c
void postorder(struct Node *root)
{
    if(root != NULL)
    {
        postorder(root->left);
        postorder(root->right);
        printf("%d ", root->data);
    }
}
```

**Time Complexity of Traversals:**

| Traversal | Time Complexity |
|---|---|
| Inorder | O(n) |
| Preorder | O(n) |
| Postorder | O(n) |
| BFS | O(n) |

Where `n` is the total number of nodes.

---

## 7. Properties of Binary Tree

1. Maximum number of nodes at level L = `2^L` (root level = 0).
2. Maximum number of nodes in a binary tree of height H = `2^(H+1) - 1`.
3. Maximum number of leaf nodes in a binary tree of height H = `2^H`.
4. Minimum number of nodes in a binary tree of height H = `H + 1`.
5. A binary tree with N nodes has exactly `N - 1` edges.
6. Every node can have a maximum of two children.

**Note:** Height is measured in edges, and the root is at level 0.

---

## 8. Applications of Binary Tree

1. Expression Trees.
2. Binary Search Trees.
3. Searching and Sorting.
4. Database Indexing.
5. Decision Trees.
6. Priority Queues (using heaps).
7. Hierarchical Data Representation.

---

## 9. Difference Between General Tree and Binary Tree

| General Tree | Binary Tree |
|---|---|
| A node can have any number of children. | A node can have at most two children. |
| No fixed limit on children. | Maximum two children. |
| Children do not necessarily have left/right positions. | Children are identified as left and right. |
| Used in hierarchical structures. | Used in searching, sorting, and expression evaluation. |

---
