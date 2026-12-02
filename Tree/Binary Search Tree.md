# Binary Search Tree 

## 1. What is a Binary Search Tree (BST)?

**Definition:**

A Binary Search Tree (BST) is a special type of Binary Tree in which each node follows a specific ordering rule.

1. All values in the left subtree are smaller than the root node.
2. All values in the right subtree are greater than the root node.
3. Both left and right subtrees must also follow the BST property.

**Example:**

```text
                 50
                /  \
               30   70
              / \   / \
             20 40 60 80
```

**Explanation:**

- Left subtree of 50 contains smaller values (30, 20, 40).
- Right subtree of 50 contains greater values (70, 60, 80).
- Every subtree follows the same BST rule.

---

## 2. Structure of BST in C

In C, a BST is implemented using a linked list.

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

---

## 3. Properties of Binary Search Tree

1. Each node can have a maximum of two children.
2. The left child contains a smaller value than its parent.
3. The right child contains a greater value than its parent.
4. Left and right subtrees must also be Binary Search Trees.
5. Duplicate values are not allowed in the convention used here.
6. Inorder traversal of a BST gives elements in ascending order.
7. The minimum value is present in the leftmost node.
8. The maximum value is present in the rightmost node.
9. Searching depends on the height of the tree.
10. A BST can become skewed if elements are inserted in sorted order.

---

## 4. Operations of Binary Search Tree

The main operations of BST are:

1. Creation
2. Insertion
3. Searching
4. Deletion
5. Traversal
6. Finding Minimum and Maximum

### 1. Creation Operation

**Definition:**

Creation means creating a new node and allocating memory dynamically using `malloc()`.

**C Code:**

```c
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

**Explanation:**

- `malloc()` allocates memory.
- `data` stores the value.
- `left` and `right` are initialized to NULL.

### 2. Insertion Operation

**Definition:**

Insertion is the operation of adding a new node to the BST while maintaining the BST property.

**Algorithm: INSERT(root, value)**

1. If root is NULL, create a new node and return it.
2. If value is smaller than root data, insert into the left subtree.
3. If value is greater than root data, insert into the right subtree.
4. If value is equal to root data, do not insert the duplicate.
5. Return the updated root.

**Example:**

Insert: 50, 30, 70, 20, 40

```text
                 50
                /  \
               30   70
              / \
             20 40
```

**C Code:**

```c
struct Node* insert(struct Node *root, int value)
{
    if(root == NULL)
        return createNode(value);

    if(value < root->data)
        root->left = insert(root->left, value);

    else if(value > root->data)
        root->right = insert(root->right, value);

    return root;
}
```

### 3. Searching Operation

**Definition:**

Searching is the operation of finding a particular value in a Binary Search Tree.

**Algorithm: SEARCH(root, key)**

1. If root is NULL, return NULL (element not found).
2. If key is equal to root data, return root.
3. If key is smaller than root data, search in the left subtree.
4. If key is greater than root data, search in the right subtree.

**Example:**

Search: 40

```text
                 50
                /  \
               30   70
              / \
             20 40
```

**Steps:**

1. Compare 40 with 50.
2. 40 is smaller than 50, move left.
3. Compare 40 with 30.
4. 40 is greater than 30, move right.
5. Element 40 is found.

**C Code:**

```c
struct Node* search(struct Node *root, int key)
{
    if(root == NULL || root->data == key)
        return root;

    if(key < root->data)
        return search(root->left, key);

    return search(root->right, key);
}
```

### 4. Deletion Operation

**Definition:**

Deletion is the operation of removing a node from a BST while maintaining the BST property.

There are three cases of deletion.

**Case 1: Deleting a Leaf Node**

A leaf node is a node that has no children.

Example: Delete 20.

**Before Deletion:**

```text
                 50
                /  \
               30   70
              / \
             20 40
```

**After Deletion:**

```text
                 50
                /  \
               30   70
                \
                 40
```

**Explanation:**

Simply remove the leaf node.

**Case 2: Deleting a Node with One Child**

If a node has only one child, replace the node with its child.

**Before Deletion:**

```text
              50
             /
            30
              \
               40
```

Delete 30.

**After Deletion:**

```text
              50
             /
            40
```

**Explanation:**

Connect the parent directly to the deleted node's child.

**Case 3: Deleting a Node with Two Children**

If a node has two children, replace it with either:

1. Inorder Successor (smallest value in the right subtree).
2. Inorder Predecessor (largest value in the left subtree).

**Example:**

Delete 50.

**Before Deletion:**

```text
                 50
                /  \
               30   70
              / \   / \
             20 40 60 80
```

Inorder Successor of 50 = 60.

**After Deletion:**

```text
                 60
                /  \
               30   70
              / \     \
             20 40     80
```

**C Code for Deletion:**

```c
struct Node* findMin(struct Node *root)
{
    while(root->left != NULL)
        root = root->left;

    return root;
}

struct Node* deleteNode(struct Node *root, int key)
{
    if(root == NULL)
        return root;

    if(key < root->data)
        root->left = deleteNode(root->left, key);

    else if(key > root->data)
        root->right = deleteNode(root->right, key);

    else
    {
        // Case 1: No child
        if(root->left == NULL && root->right == NULL)
        {
            free(root);
            return NULL;
        }

        // Case 2: One child
        else if(root->left == NULL)
        {
            struct Node *temp = root->right;
            free(root);
            return temp;
        }

        else if(root->right == NULL)
        {
            struct Node *temp = root->left;
            free(root);
            return temp;
        }

        // Case 3: Two children
        struct Node *temp = findMin(root->right);

        root->data = temp->data;

        root->right = deleteNode(root->right, temp->data);
    }

    return root;
}
```

### 5. Traversal Operation

**Definition:**

Traversal is the process of visiting every node of a tree exactly once.

There are three main DFS traversal methods.

**A. Inorder Traversal (Left → Root → Right)**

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

**B. Preorder Traversal (Root → Left → Right)**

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

**C. Postorder Traversal (Left → Right → Root)**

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

**Example Tree:**

```text
                 50
                /  \
               30   70
              / \
             20 40
```

| Traversal | Output |
|---|---|
| Inorder | 20 30 40 50 70 |
| Preorder | 50 30 20 40 70 |
| Postorder | 20 40 30 70 50 |

**Important:** Inorder traversal of a BST produces sorted order.

### 6. Finding Minimum and Maximum

**Minimum:**

The smallest value is present in the leftmost node.

```c
struct Node* findMin(struct Node *root)
{
    if(root == NULL)
        return NULL;

    while(root->left != NULL)
        root = root->left;

    return root;
}
```

**Maximum:**

The largest value is present in the rightmost node.

```c
struct Node* findMax(struct Node *root)
{
    if(root == NULL)
        return NULL;

    while(root->right != NULL)
        root = root->right;

    return root;
}
```

---

## 5. Complete BST Program in C

The following program performs insertion, searching, deletion, and tree traversal.

```c
#include <stdio.h>
#include <stdlib.h>

struct Node
{
    int data;
    struct Node *left;
    struct Node *right;
};

// Create Node
struct Node* createNode(int value)
{
    struct Node *newNode;

    newNode = (struct Node*)malloc(sizeof(struct Node));

    newNode->data = value;
    newNode->left = NULL;
    newNode->right = NULL;

    return newNode;
}

// Insert Node
struct Node* insert(struct Node *root, int value)
{
    if(root == NULL)
        return createNode(value);

    if(value < root->data)
        root->left = insert(root->left, value);

    else if(value > root->data)
        root->right = insert(root->right, value);

    return root;
}

// Search Node
struct Node* search(struct Node *root, int key)
{
    if(root == NULL || root->data == key)
        return root;

    if(key < root->data)
        return search(root->left, key);

    return search(root->right, key);
}

// Inorder Traversal
void inorder(struct Node *root)
{
    if(root != NULL)
    {
        inorder(root->left);
        printf("%d ", root->data);
        inorder(root->right);
    }
}

// Preorder Traversal
void preorder(struct Node *root)
{
    if(root != NULL)
    {
        printf("%d ", root->data);
        preorder(root->left);
        preorder(root->right);
    }
}

// Postorder Traversal
void postorder(struct Node *root)
{
    if(root != NULL)
    {
        postorder(root->left);
        postorder(root->right);
        printf("%d ", root->data);
    }
}

// Find Minimum
struct Node* findMin(struct Node *root)
{
    while(root != NULL && root->left != NULL)
        root = root->left;

    return root;
}

// Delete Node
struct Node* deleteNode(struct Node *root, int key)
{
    if(root == NULL)
        return root;

    if(key < root->data)
        root->left = deleteNode(root->left, key);

    else if(key > root->data)
        root->right = deleteNode(root->right, key);

    else
    {
        if(root->left == NULL)
        {
            struct Node *temp = root->right;
            free(root);
            return temp;
        }

        else if(root->right == NULL)
        {
            struct Node *temp = root->left;
            free(root);
            return temp;
        }

        struct Node *temp = findMin(root->right);

        root->data = temp->data;

        root->right = deleteNode(root->right, temp->data);
    }

    return root;
}

// Main Function
int main()
{
    struct Node *root = NULL;
    struct Node *result;

    root = insert(root, 50);
    root = insert(root, 30);
    root = insert(root, 70);
    root = insert(root, 20);
    root = insert(root, 40);

    printf("Inorder: ");
    inorder(root);

    printf("\nPreorder: ");
    preorder(root);

    printf("\nPostorder: ");
    postorder(root);

    result = search(root, 40);

    if(result != NULL)
        printf("\nElement Found");
    else
        printf("\nElement Not Found");

    root = deleteNode(root, 30);

    printf("\nAfter Deletion: ");
    inorder(root);

    return 0;
}
```

**Output:**

```text
Inorder: 20 30 40 50 70
Preorder: 50 30 20 40 70
Postorder: 20 40 30 70 50
Element Found
After Deletion: 20 40 50 70
```

---

## 6. Time Complexity of BST Operations

Let `n` be the total number of nodes and `h` be the height of the tree.

| Operation | Average Case | Worst Case |
|---|---|---|
| Insertion | O(log n) | O(n) |
| Searching | O(log n) | O(n) |
| Deletion | O(log n) | O(n) |
| Find Minimum | O(log n) | O(n) |
| Find Maximum | O(log n) | O(n) |
| Traversal | O(n) | O(n) |

**Note:**

- Average case assumes a reasonably balanced tree.
- Worst case occurs when the BST becomes skewed.
- A balanced BST has height O(log n).
- A skewed BST has height O(n).

---

## 7. Advantages of Binary Search Tree

1. **Fast Searching:** Searching is efficient in a reasonably balanced BST.
2. **Easy Insertion:** New elements can be inserted while maintaining BST ordering.
3. **Easy Deletion:** Nodes can be deleted using three standard cases.
4. **Sorted Data:** Inorder traversal gives data in ascending order.
5. **Dynamic Memory:** Nodes can be created and deleted dynamically.
6. **Minimum and Maximum:** Minimum and maximum values can be found by following left and right pointers.

---

## 8. Disadvantages of Binary Search Tree

1. **Unbalanced Tree:** A BST can become skewed.
2. **Slow Searching:** Searching may take O(n) time in the worst case.
3. **Complex Deletion:** Deleting a node with two children requires finding a successor or predecessor.
4. **Extra Memory:** Pointers require additional memory.
5. **No Automatic Balancing:** A normal BST does not automatically balance itself.

---

## 9. Applications of Binary Search Tree

1. Searching and sorting applications.
2. Maintaining sorted data.
3. Dictionary implementation.
4. Database searching.
5. Symbol tables in compilers.
6. Finding minimum and maximum elements.
7. Implementing ordered sets and maps.

---

## 10. Difference Between Binary Tree and Binary Search Tree

| Binary Tree | Binary Search Tree |
|---|---|
| Each node has at most two children. | Each node has at most two children. |
| No specific ordering rule. | Follows BST ordering rules. |
| Searching may take O(n). | Searching takes O(log n) on average. |
| Inorder traversal is not necessarily sorted. | Inorder traversal gives sorted order. |
| Used for hierarchical representation. | Used for efficient searching and sorting. |
