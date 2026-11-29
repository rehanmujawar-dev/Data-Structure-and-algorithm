# Tree 

## 1. What is a Tree?

**Definition:**

A Tree is a non-linear data structure that consists of nodes connected by edges. It is used to represent hierarchical relationships between elements.

**Example:**

```text
             A
           /   \
          B     C
         / \   / \
        D   E F   G
```

In this tree:
- A is the root node.
- B and C are children of A.
- D, E, F, and G are leaf nodes.

---

## 2. Basic Tree Terminologies

### 1. Node

A node is an individual element of a tree that contains data.

**Example:** A, B, C, D, E, F, G are nodes.

### 2. Root Node

The topmost node of a tree is called the root node.

**Example:** A is the root node.

### 3. Edge

An edge is a connection between two nodes.

**Example:** A-B, A-C, B-D are edges.

### 4. Parent Node

A node that has one or more child nodes is called a parent node.

**Example:** A is the parent of B and C.

### 5. Child Node

A node that is directly connected below another node is called its child.

**Example:** B and C are children of A.

### 6. Sibling Nodes

Nodes that have the same parent are called siblings.

**Example:** B and C are siblings. D and E are also siblings.

### 7. Leaf Node (External Node)

A node that does not have any child is called a leaf node.

**Example:** D, E, F, and G are leaf nodes.

### 8. Internal Node (Non-Leaf Node)

A node that has at least one child is called an internal node.

**Example:** A, B, and C are internal nodes.

### 9. Degree of a Node

The number of children of a particular node is called the degree of that node.

**Example:**
- Degree of A = 2
- Degree of B = 2
- Degree of D = 0

### 10. Degree of a Tree

The maximum degree of any node in a tree is called the degree of the tree.

**Example:** The degree of the above tree is 2.

### 11. Path

A sequence of connected nodes from one node to another is called a path.

**Example:** A → B → D is a path.

### 12. Path Length

The number of edges present in a path is called its path length.

**Example:** A → B → D has a path length of 2.

### 13. Ancestor

All the nodes that appear above a particular node on the path from the root are called ancestors.

**Example:** A and B are ancestors of D.

### 14. Descendant

All the nodes that appear below a particular node are called descendants.

**Example:** D and E are descendants of B.

### 15. Level of a Node

The level of a node represents its position in the tree.

- Root node is at Level 0.
- Its children are at Level 1.
- Their children are at Level 2.

**Example:** D, E, F, and G are at Level 2.

### 16. Depth of a Node

The number of edges from the root node to a particular node is called the depth of that node.

**Example:** Depth of D = 2.

### 17. Height of a Node

The number of edges in the longest downward path from a node to a leaf node is called the height of that node.

**Example:** Height of B = 1.

### 18. Height of a Tree

The height of a tree is the height of its root node.

**Example:** Height of the above tree = 2.

### 19. Subtree

A subtree is a smaller tree formed by a node and all its descendants.

**Example:** The tree having B as its root and D and E as children is a subtree.

### 20. Forest

A collection of disjoint trees is called a forest.

**Example:** If the root node of a tree is removed, the remaining subtrees form a forest.

---

## 3. Tree Representation

A tree can be represented using different methods:

1. Array Representation
2. Linked List Representation

### Linked List Representation in C

Each node contains:
- Data
- Pointer to the left child
- Pointer to the right child

**C Structure:**

```c
struct Node
{
    int data;
    struct Node *left;
    struct Node *right;
};
```

### Creating a New Node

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
```

---

## 4. Types of Trees

1. General Tree
2. Binary Tree
3. Binary Search Tree (BST)
4. Full Binary Tree
5. Complete Binary Tree
6. Perfect Binary Tree
7. Balanced Binary Tree
8. Skewed Binary Tree
9. AVL Tree
10. B-Tree

---

## 5. Important Properties of a Binary Tree

1. Maximum number of nodes at level L = `2^L` (root level = 0).

2. Maximum number of nodes in a binary tree of height H = `2^(H+1) - 1`.

3. Minimum number of nodes in a binary tree of height H = `H + 1` (for a non-empty tree).

4. In a binary tree, every node can have a maximum of 2 children.

5. A tree containing N nodes has exactly `N - 1` edges.

---

## 6. Applications of Trees

1. File and folder management systems.
2. Database indexing.
3. Expression evaluation.
4. Searching and sorting.
5. Artificial Intelligence.
6. Computer networks.
7. HTML and XML document representation.
8. Decision-making systems.

---

## 7. Summary

| Terminology | Meaning |
|---|---|
| Node | Individual element of a tree |
| Root | Topmost node |
| Edge | Connection between two nodes |
| Parent | Node having children |
| Child | Node below its parent |
| Sibling | Nodes having the same parent |
| Leaf | Node with no children |
| Internal Node | Node having at least one child |
| Degree | Number of children |
| Path | Sequence of connected nodes |
| Ancestor | Nodes above a particular node |
| Descendant | Nodes below a particular node |
| Level | Position of a node from the root |
| Depth | Number of edges from root |
| Height | Longest downward path to a leaf |
| Subtree | A smaller tree inside a tree |
| Forest | Collection of disjoint trees |
