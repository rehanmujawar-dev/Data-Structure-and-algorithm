# AVL Tree 

## 1. What is an AVL Tree?

**Definition:**

An AVL Tree is a self-balancing Binary Search Tree (BST) in which the difference between the heights of the left subtree and right subtree of every node is at most 1.

AVL stands for **Adelson-Velsky and Landis**, named after its inventors.

**Example:**

```text
              30
             /  \
            20   40
           /       \
          10        50
```

**Properties:**

1. AVL Tree is a self-balancing Binary Search Tree.
2. The left subtree contains smaller values.
3. The right subtree contains greater values.
4. The height difference between left and right subtrees cannot be greater than 1.
5. Rotations are used to maintain balance.

---

## 2. Balance Factor (BF)

**Definition:**

The Balance Factor is the difference between the height of the left subtree and the height of the right subtree of a node.

**Formula:**

```text
Balance Factor = Height of Left Subtree - Height of Right Subtree
```

**Possible Balance Factors:**

- BF = 0 → Balanced
- BF = +1 → Left Heavy
- BF = -1 → Right Heavy
- BF > +1 → Unbalanced
- BF < -1 → Unbalanced

**Example:**

```text
              30
             /  \
            20   40
           /
          10
```

For node 30:

```text
Height of Left Subtree = 1
Height of Right Subtree = 0

BF = 1 - 0
BF = +1
```

Therefore, node 30 is balanced.

---

## 3. Why Do We Need an AVL Tree?

In a normal Binary Search Tree, inserting sorted data can create a skewed tree.

**Example of an Unbalanced BST:**

```text
    10
      \
       20
         \
          30
            \
             40
```

This tree behaves like a linked list.

Searching may take O(n) time.

**AVL Tree Solution:**

AVL Tree automatically balances itself using rotations.

```text
              20
             /  \
            10   30
                   \
                    40
```

Searching, insertion, and deletion take O(log n) time.

---

## 4. Types of Rotations in AVL Tree

There are four types of rotations:

1. LL Rotation (Left-Left)
2. RR Rotation (Right-Right)
3. LR Rotation (Left-Right)
4. RL Rotation (Right-Left)

### 1. LL Rotation (Left-Left Case)

**Definition:**

LL rotation occurs when a node becomes unbalanced because a new node is inserted into the left subtree of its left child.

**Example:**

Insert: 30, 20, 10

**Before Rotation:**

```text
          30
         /
        20
       /
      10
```

Balance Factor of 30 = +2.

**Solution:**

Perform Right Rotation on node 30.

**After Rotation:**

```text
          20
         /  \
        10   30
```

**Result:** Tree becomes balanced.

### 2. RR Rotation (Right-Right Case)

**Definition:**

RR rotation occurs when a node becomes unbalanced because a new node is inserted into the right subtree of its right child.

**Example:**

Insert: 10, 20, 30

**Before Rotation:**

```text
    10
      \
       20
         \
          30
```

Balance Factor of 10 = -2.

**Solution:**

Perform Left Rotation on node 10.

**After Rotation:**

```text
          20
         /  \
        10   30
```

**Result:** Tree becomes balanced.

### 3. LR Rotation (Left-Right Case)

**Definition:**

LR rotation occurs when a node becomes unbalanced because a new node is inserted into the right subtree of its left child.

**Example:**

Insert: 30, 10, 20

**Before Rotation:**

```text
          30
         /
        10
          \
           20
```

Balance Factor of 30 = +2.

**Solution:**

LR rotation requires two steps:

1. Perform Left Rotation on node 10.
2. Perform Right Rotation on node 30.

**Step 1: Left Rotation on 10**

```text
          30
         /
        20
       /
      10
```

**Step 2: Right Rotation on 30**

```text
          20
         /  \
        10   30
```

**Result:** Tree becomes balanced.

### 4. RL Rotation (Right-Left Case)

**Definition:**

RL rotation occurs when a node becomes unbalanced because a new node is inserted into the left subtree of its right child.

**Example:**

Insert: 10, 30, 20

**Before Rotation:**

```text
    10
      \
       30
      /
     20
```

Balance Factor of 10 = -2.

**Solution:**

RL rotation requires two steps:

1. Perform Right Rotation on node 30.
2. Perform Left Rotation on node 10.

**Step 1: Right Rotation on 30**

```text
    10
      \
       20
         \
          30
```

**Step 2: Left Rotation on 10**

```text
          20
         /  \
        10   30
```

**Result:** Tree becomes balanced.

---

## 5. Summary of AVL Rotations

| Case | Insertion Position | Rotation |
|---|---|---|
| LL | Left of Left Child | Right Rotation |
| RR | Right of Right Child | Left Rotation |
| LR | Right of Left Child | Left + Right Rotation |
| RL | Left of Right Child | Right + Left Rotation |

**Easy Trick to Remember:**

- LL → Right Rotation
- RR → Left Rotation
- LR → Left Rotation + Right Rotation
- RL → Right Rotation + Left Rotation

---

## 6. AVL Tree Insertion Algorithm

**Algorithm: INSERT(root, key)**

1. If root is NULL, create a new node and return it.
2. If key is smaller than root data, insert into the left subtree.
3. If key is greater than root data, insert into the right subtree.
4. If key is equal to root data, return root (duplicates are not allowed).
5. Update the height of the current node.
6. Calculate the Balance Factor.
7. Check the four rotation cases:
   - LL Case: BF > 1 and key < root->left->data.
   - RR Case: BF < -1 and key > root->right->data.
   - LR Case: BF > 1 and key > root->left->data.
   - RL Case: BF < -1 and key < root->right->data.
8. Perform the required rotation.
9. Return the updated root.

---

## 7. AVL Tree Program in C (Insertion and Rotations)

```c
#include <stdio.h>
#include <stdlib.h>

struct Node
{
    int data;
    struct Node *left;
    struct Node *right;
    int height;
};

// Get maximum value
int max(int a, int b)
{
    return (a > b) ? a : b;
}

// Get height
int height(struct Node *N)
{
    if (N == NULL)
        return 0;

    return N->height;
}

// Create new node
struct Node* createNode(int value)
{
    struct Node *newNode;

    newNode = (struct Node*)malloc(sizeof(struct Node));

    newNode->data = value;
    newNode->left = NULL;
    newNode->right = NULL;
    newNode->height = 1;

    return newNode;
}

// Calculate Balance Factor
int getBalance(struct Node *N)
{
    if (N == NULL)
        return 0;

    return height(N->left) - height(N->right);
}

// Right Rotation
struct Node* rightRotate(struct Node *y)
{
    struct Node *x = y->left;
    struct Node *T2 = x->right;

    x->right = y;
    y->left = T2;

    y->height = 1 + max(height(y->left),
                        height(y->right));

    x->height = 1 + max(height(x->left),
                        height(x->right));

    return x;
}

// Left Rotation
struct Node* leftRotate(struct Node *x)
{
    struct Node *y = x->right;
    struct Node *T2 = y->left;

    y->left = x;
    x->right = T2;

    x->height = 1 + max(height(x->left),
                        height(x->right));

    y->height = 1 + max(height(y->left),
                        height(y->right));

    return y;
}

// Insert Node
struct Node* insert(struct Node *root, int key)
{
    if (root == NULL)
        return createNode(key);

    if (key < root->data)
        root->left = insert(root->left, key);

    else if (key > root->data)
        root->right = insert(root->right, key);

    else
        return root;

    // Update height
    root->height = 1 + max(height(root->left),
                           height(root->right));

    // Get Balance Factor
    int balance = getBalance(root);

    // LL Case
    if (balance > 1 && key < root->left->data)
        return rightRotate(root);

    // RR Case
    if (balance < -1 && key > root->right->data)
        return leftRotate(root);

    // LR Case
    if (balance > 1 && key > root->left->data)
    {
        root->left = leftRotate(root->left);
        return rightRotate(root);
    }

    // RL Case
    if (balance < -1 && key < root->right->data)
    {
        root->right = rightRotate(root->right);
        return leftRotate(root);
    }

    return root;
}

// Inorder Traversal
void inorder(struct Node *root)
{
    if (root != NULL)
    {
        inorder(root->left);
        printf("%d ", root->data);
        inorder(root->right);
    }
}

// Main Function
int main()
{
    struct Node *root = NULL;

    root = insert(root, 30);
    root = insert(root, 20);
    root = insert(root, 10);
    root = insert(root, 40);
    root = insert(root, 50);

    printf("Inorder Traversal: ");
    inorder(root);

    return 0;
}
```

**Output:**

```text
Inorder Traversal: 10 20 30 40 50
```

---

## 8. Time Complexity of AVL Tree

| Operation | Time Complexity |
|---|---|
| Searching | O(log n) |
| Insertion | O(log n) |
| Deletion | O(log n) |
| Traversal | O(n) |
| Rotation | O(1) |

**Space Complexity:**

- Recursive insertion: O(log n) auxiliary stack space in an AVL tree.
- Tree storage: O(n).

---

## 9. Advantages of AVL Tree

1. Maintains a balanced tree automatically.
2. Searching is very fast.
3. Prevents the tree from becoming skewed.
4. Provides O(log n) searching, insertion, and deletion.
5. Suitable for applications involving frequent searching.

## 10. Disadvantages of AVL Tree

1. Implementation is more complex than a normal BST.
2. Rotations are required to maintain balance.
3. Extra memory is needed to store node heights.
4. Insertion and deletion require balance-factor updates.

---

## 11. Applications of AVL Tree

1. Database indexing.
2. Memory management.
3. Searching applications.
4. Dictionaries and lookup systems.
5. Maintaining sorted data.
6. Applications requiring frequent searching.

---

## 12. Difference Between BST and AVL Tree

| BST | AVL Tree |
|---|---|
| Binary Search Tree. | Self-balancing Binary Search Tree. |
| May become skewed. | Maintains balance. |
| Searching can take O(n). | Searching takes O(log n). |
| No rotations required. | Rotations are required. |
| No balance factor needed. | Uses a balance factor. |
