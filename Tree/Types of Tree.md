# Types of Trees

## 1. Introduction

A Tree is a non-linear data structure that consists of nodes connected by edges. It is used to represent hierarchical relationships between data elements.

There are different types of trees in Data Structures and Algorithms (DSA).

## 2. Types of Trees

The major types of trees are:

1. General Tree
2. Binary Tree
3. Binary Search Tree (BST)
4. Full Binary Tree
5. Complete Binary Tree
6. Perfect Binary Tree
7. Balanced Binary Tree
8. Skewed Binary Tree
9. AVL Tree
10. Red-Black Tree
11. B-Tree
12. B+ Tree
13. Heap Tree
14. Threaded Binary Tree
15. Trie (Prefix Tree)

---

## 3. General Tree

**Definition:**

A General Tree is a non-linear data structure in which each node can have any number of child nodes.

**Diagram:**

```text
              A
           /  |  \
          B   C   D
         / \      |
        E   F     G
```

**Properties:**
- A node can have any number of children.
- There is one root node.
- It represents hierarchical data.

**Applications:**
- File systems.
- Organization charts.
- Family trees.

---

## 4. Binary Tree

**Definition:**

A Binary Tree is a non-linear data structure in which each node can have a maximum of two children.

These children are called:
1. Left Child
2. Right Child

**Diagram:**

```text
              A
             / \
            B   C
           / \   \
          D   E   F
```

**Properties:**
- Maximum two children per node.
- Each node has a left and right pointer.
- Used in searching and sorting.

**Applications:**
- Expression trees.
- Binary Search Trees.
- Heap Trees.

---

## 5. Binary Search Tree (BST)

**Definition:**

A Binary Search Tree is a special type of Binary Tree in which:

- All values in the left subtree are smaller than the root.
- All values in the right subtree are greater than the root.
- Both left and right subtrees follow the same rule.

**Diagram:**

```text
              50
             /  \
            30   70
           / \   / \
          20 40 60 80
```

**Properties:**
- Left child contains smaller values.
- Right child contains greater values.
- Inorder traversal gives sorted order (for distinct values under the above rule).

**Applications:**
- Searching data.
- Insertion and deletion.
- Maintaining sorted data.

---

## 6. Full Binary Tree (Strict Binary Tree)

**Definition:**

A Full Binary Tree is a Binary Tree in which every node has either zero or exactly two children.

**Diagram:**

```text
              A
             / \
            B   C
           / \
          D   E
```

**Properties:**
- Every internal node has exactly two children.
- Leaf nodes have zero children.
- No node has only one child.

---

## 7. Complete Binary Tree

**Definition:**

A Complete Binary Tree is a Binary Tree in which all levels are completely filled except possibly the last level.

The last level must be filled from left to right.

**Diagram:**

```text
              A
             / \
            B   C
           / \  /
          D   E F
```

**Properties:**
- All levels except the last are full.
- The last level is filled from left to right.
- Commonly represented using an array.

**Applications:**
- Heap data structure.
- Priority queues.

---

## 8. Perfect Binary Tree

**Definition:**

A Perfect Binary Tree is a Binary Tree in which all internal nodes have exactly two children and all leaf nodes are at the same level.

**Diagram:**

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

**Formula:**

Maximum number of nodes at height H:

`2^(H+1) - 1`

---

## 9. Balanced Binary Tree

**Definition:**

A Balanced Binary Tree is a Binary Tree in which the heights of the left and right subtrees of every node differ by at most 1.

**Diagram:**

```text
              A
             / \
            B   C
           / \   \
          D   E   F
```

**Properties:**
- The height difference between the left and right subtrees is at most 1 at every node.
- Helps maintain efficient searching.
- AVL Trees are a type of self-balancing Binary Search Tree.

**Applications:**
- Efficient searching.
- Database systems.
- Maintaining sorted data.

---

## 10. Skewed Binary Tree

**Definition:**

A Skewed Binary Tree is a Binary Tree in which every node has only one child.

There are two types:

### A. Left Skewed Binary Tree

```text
          A
         /
        B
       /
      C
     /
    D
```

### B. Right Skewed Binary Tree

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
- Every node has only one child, except the leaf node.
- It behaves like a linked list.
- Searching can take O(n) time.

---

## 11. AVL Tree

**Definition:**

An AVL Tree is a self-balancing Binary Search Tree in which the difference between the heights of the left and right subtrees of every node is at most 1.

**Balance Factor Formula:**

`Balance Factor = Height of Left Subtree - Height of Right Subtree`

Possible balance factors:

- -1
- 0
- +1

**Diagram:**

```text
              30
             /  \
            20   40
           /       \
          10        50
```

**Properties:**
- It is a self-balancing BST.
- Uses rotations to maintain balance.
- Searching, insertion, and deletion take O(log n) time.

**Types of Rotations:**
1. LL Rotation
2. RR Rotation
3. LR Rotation
4. RL Rotation

---

## 12. Red-Black Tree

**Definition:**

A Red-Black Tree is a self-balancing Binary Search Tree in which every node is assigned either a red or black color.

**Properties:**
1. Every node is either red or black.
2. The root is black.
3. All NULL leaves are considered black.
4. A red node cannot have a red child.
5. Every path from a node to its descendant NULL leaves contains the same number of black nodes.

**Applications:**
- Maps and sets in programming libraries.
- Operating systems.
- Efficient searching and updating.

---

## 13. B-Tree

**Definition:**

A B-Tree is a self-balancing multiway search tree in which a node can contain multiple keys and have multiple children.

**Diagram:**

```text
                [20 | 40]
               /    |    \
          [5|10] [25|30] [50|60]
```

**Properties:**
- A node can store multiple keys.
- A node can have multiple children.
- All leaf nodes are at the same level.
- Maintains sorted data.

**Applications:**
- Database indexing.
- File systems.
- Disk storage.

---

## 14. B+ Tree

**Definition:**

A B+ Tree is a type of balanced multiway search tree in which actual records or record pointers are stored at the leaf level, while internal nodes store keys for navigation.

**Diagram:**

```text
                [20 | 40]
               /    |    \
              /     |     \
          [5|10] [20|30] [40|50]
             <---- Linked Leaves ---->
```

**Properties:**
- Data records or pointers are stored at leaf nodes.
- Internal nodes are used for searching.
- Leaf nodes are linked together.
- Supports efficient range queries.

**Applications:**
- Database indexing.
- File systems.
- Range searching.

---

## 15. Heap Tree

**Definition:**

A Heap is a Complete Binary Tree that follows the Heap Property.

There are two types:

### A. Max Heap

In a Max Heap, the parent node is greater than or equal to its children.

**Diagram:**

```text
              50
             /  \
            30   40
           / \
          10  20
```

### B. Min Heap

In a Min Heap, the parent node is smaller than or equal to its children.

**Diagram:**

```text
              10
             /  \
            20   30
           / \
          40  50
```

**Applications:**
- Heap Sort.
- Priority Queues.
- Scheduling algorithms.

---

## 16. Threaded Binary Tree

**Definition:**

A Threaded Binary Tree is a Binary Tree in which NULL child pointers are replaced with special links called threads. These threads point to the inorder predecessor or successor.

**Properties:**
- Reduces unused NULL pointers.
- Supports traversal without recursion or an auxiliary stack.
- Can be single-threaded or double-threaded.

**Applications:**
- Efficient tree traversal.
- Memory-efficient navigation.

---

## 17. Trie (Prefix Tree)

**Definition:**

A Trie is a special tree-like data structure used to store and search strings efficiently.

**Diagram:**

```text
                 Root
                /    \
               C      D
               |      |
               A      O
               |      |
               T      G
```

The diagram represents the words CAT and DOG.

**Properties:**
- Stores strings character by character.
- Common prefixes are shared.
- Searching depends on the length of the word.

**Applications:**
- Autocomplete.
- Dictionary applications.
- Spell checkers.
- Prefix searching.

---

## 18. Difference Between Important Binary Trees

| Type | Main Property |
|---|---|
| Full Binary Tree | Every node has 0 or 2 children |
| Complete Binary Tree | Last level filled from left to right |
| Perfect Binary Tree | All levels completely filled |
| Balanced Binary Tree | Height difference at every node is at most 1 |
| Skewed Binary Tree | Every node has only one child |
| Binary Search Tree | Left values smaller, right values greater |

---

## 19. Applications of Different Trees

| Tree Type | Applications |
|---|---|
| General Tree | File systems |
| Binary Tree | Expression evaluation |
| BST | Searching and sorting |
| AVL Tree | Fast searching |
| Red-Black Tree | Maps and sets |
| B-Tree | Database indexing |
| B+ Tree | Database range queries |
| Heap Tree | Priority queues |
| Trie | Autocomplete |
| Threaded Binary Tree | Tree traversal |

---
