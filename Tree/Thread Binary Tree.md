# Threaded Binary Tree 

## 1. What is a Threaded Binary Tree?

**Definition:**

A Threaded Binary Tree is a special type of Binary Tree in which NULL pointers are replaced with special links called **Threads**.

These threads point to the inorder predecessor or inorder successor of a node.

**Main Purpose:**

The main purpose of a Threaded Binary Tree is to perform tree traversal without using recursion or an additional stack.

### Example of a Normal Binary Tree

```text
              20
             /  \
            10   30
```

In a normal Binary Tree:
- Node 10 has NULL left and right pointers.
- Node 30 has NULL left and right pointers.

A Threaded Binary Tree uses some of these NULL pointers to connect nodes according to inorder traversal.

**Inorder Traversal:**

```text
10 → 20 → 30
```

---

## 2. Why Do We Need a Threaded Binary Tree?

In a normal Binary Tree, traversal is generally performed using:

1. Recursion
2. Stack

Both methods require additional memory for traversal.

A Threaded Binary Tree uses NULL pointers as threads to make traversal possible without recursion or an auxiliary stack.

**Advantages of this approach:**
- No recursion required for traversal.
- No auxiliary stack required.
- Easy access to inorder predecessor and successor.

---

## 3. Types of Threaded Binary Trees

There are three main types of Threaded Binary Trees:

1. Left Threaded Binary Tree
2. Right Threaded Binary Tree
3. Fully Threaded Binary Tree (Double Threaded Binary Tree)

### 1. Left Threaded Binary Tree

**Definition:**

In a Left Threaded Binary Tree, NULL left pointers are replaced with threads pointing to the inorder predecessor of the node.

**Example:**

```text
              20
             /  \
            10   30
```

Inorder sequence:

```text
10 → 20 → 30
```

The left pointer of node 30 is NULL in the normal tree. In a left-threaded tree, it can point to its inorder predecessor, node 20.

**Properties:**
- NULL left pointers are replaced by threads.
- Threads point to inorder predecessors.
- Right pointers are normal child pointers or NULL.

### 2. Right Threaded Binary Tree

**Definition:**

In a Right Threaded Binary Tree, NULL right pointers are replaced with threads pointing to the inorder successor of the node.

**Example:**

```text
              20
             /  \
            10   30
```

Inorder sequence:

```text
10 → 20 → 30
```

The right pointer of node 10 is NULL in a normal tree. In a right-threaded tree, it can point to its inorder successor, node 20.

**Properties:**
- NULL right pointers are replaced by threads.
- Threads point to inorder successors.
- Left pointers are normal child pointers or NULL.

### 3. Fully Threaded Binary Tree (Double Threaded Binary Tree)

**Definition:**

A Fully Threaded Binary Tree is a tree in which NULL left and NULL right pointers are replaced with threads.

- Left threads point to inorder predecessors.
- Right threads point to inorder successors.

**Example:**

```text
              20
             /  \
            10   30
```

Inorder sequence:

```text
10 → 20 → 30
```

Threads:
- Left thread of node 10 points to its predecessor, if one exists.
- Right thread of node 10 points to node 20.
- Left thread of node 30 points to node 20.
- Right thread of node 30 points to its successor, if one exists.

**Properties:**
- Both left and right NULL pointers can be replaced with threads.
- Supports inorder traversal in both directions.
- Makes predecessor and successor navigation easier.

---

## 4. Representation of Threaded Binary Tree in C

A Threaded Binary Tree requires additional flags to distinguish between child pointers and thread pointers.

**C Structure:**

```c
struct Node
{
    int data;

    struct Node *left;
    struct Node *right;

    int lbit;
    int rbit;
};
```

**Explanation:**

| Variable | Meaning |
|---|---|
| data | Stores node value |
| left | Left child or predecessor thread |
| right | Right child or successor thread |
| lbit | Indicates whether left is a child or thread |
| rbit | Indicates whether right is a child or thread |

**Flag Convention:**

```text
lbit = 0 → Left pointer is a thread
lbit = 1 → Left pointer is a child

rbit = 0 → Right pointer is a thread
rbit = 1 → Right pointer is a child
```

---

## 5. Operations of Threaded Binary Tree

The main operations are:

1. Creation
2. Insertion
3. Inorder Traversal
4. Finding Inorder Successor
5. Finding Inorder Predecessor
6. Deletion

### 1. Creation

**Definition:**

Creation means creating a new node and initializing its data, pointers, and thread flags.

**C Code:**

```c
struct Node* createNode(int value)
{
    struct Node *newNode;

    newNode = (struct Node*)malloc(sizeof(struct Node));

    newNode->data = value;

    newNode->left = NULL;
    newNode->right = NULL;

    newNode->lbit = 0;
    newNode->rbit = 0;

    return newNode;
}
```

### 2. Inorder Successor

**Definition:**

The inorder successor of a node is the next node visited in inorder traversal.

**Algorithm:**

1. If the right pointer is a thread, return the right pointer.
2. Otherwise, move to the right child.
3. Continue moving to the left child until no left child exists.
4. Return that node.

**C Code:**

```c
struct Node* inorderSuccessor(struct Node *ptr)
{
    if(ptr->rbit == 0)
        return ptr->right;

    ptr = ptr->right;

    while(ptr->lbit == 1)
        ptr = ptr->left;

    return ptr;
}
```

### 3. Inorder Traversal

**Definition:**

Inorder traversal visits nodes in the following order:

```text
Left → Root → Right
```

A Threaded Binary Tree performs inorder traversal without recursion or a stack.

**Algorithm:**

1. Start from the root.
2. Move to the leftmost node.
3. Visit the current node.
4. Find its inorder successor.
5. Repeat until all nodes are visited.

**C Code:**

```c
void inorder(struct Node *root)
{
    struct Node *ptr = root;

    if(root == NULL)
        return;

    // Find leftmost node
    while(ptr->lbit == 1)
        ptr = ptr->left;

    while(ptr != NULL)
    {
        printf("%d ", ptr->data);

        ptr = inorderSuccessor(ptr);
    }
}
```

---

## 6. Advantages of Threaded Binary Tree

1. **No Recursion:** Traversal can be performed without recursive function calls.
2. **No Extra Stack:** No auxiliary stack is required for inorder traversal.
3. **Efficient Traversal:** Inorder traversal is straightforward.
4. **Better Pointer Utilization:** NULL pointers are used as threads.
5. **Easy Navigation:** Inorder predecessor and successor can be accessed efficiently.

---

## 7. Disadvantages of Threaded Binary Tree

1. **Complex Implementation:** More difficult to implement than a normal Binary Tree.
2. **Extra Flags:** Additional flags are required to identify threads and child pointers.
3. **Insertion Complexity:** Insertion requires careful thread adjustment.
4. **Deletion Complexity:** Deletion requires updating predecessor and successor threads.
5. **Memory Overhead:** Additional flag fields require memory.

---

## 8. Applications of Threaded Binary Tree

1. Efficient inorder tree traversal.
2. Applications where recursive traversal is undesirable.
3. Memory-conscious tree navigation.
4. Expression tree traversal.
5. Maintaining predecessor and successor relationships.

---

## 9. Difference Between Normal Binary Tree and Threaded Binary Tree

| Normal Binary Tree | Threaded Binary Tree |
|---|---|
| NULL pointers remain NULL. | NULL pointers are replaced with threads where possible. |
| Traversal commonly uses recursion or stack. | Inorder traversal can avoid recursion and stack. |
| No thread flags required. | Requires thread flags. |
| Predecessor and successor are not directly connected. | Threads provide predecessor or successor links. |
| Easier to implement. | More complex to implement. |

---

## 10. Difference Between Types of Threaded Binary Trees

| Left Threaded | Right Threaded | Double Threaded |
|---|---|---|
| Uses left NULL pointers as threads. | Uses right NULL pointers as threads. | Uses both left and right NULL pointers as threads. |
| Points to inorder predecessor. | Points to inorder successor. | Points to both predecessor and successor. |
| Supports predecessor navigation. | Supports successor navigation. | Supports both directions. |

---

## 11. Time Complexity

Let `n` be the total number of nodes.

| Operation | Time Complexity |
|---|---|
| Inorder Traversal | O(n) |
| Finding Successor | O(h) worst case |
| Finding Predecessor | O(h) worst case |
| Creation of one node | O(1) |
| Insertion | Depends on search and thread updates |
| Deletion | Depends on search and thread updates |

Here, `h` represents the height of the tree.

**Note:** Inorder traversal takes O(n) time overall and O(1) auxiliary space when using the threaded links.
