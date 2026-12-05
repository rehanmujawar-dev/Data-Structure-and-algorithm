# Doubly Linked List

## 1. What is a Doubly Linked List?

**Definition:**

A Doubly Linked List is a linear data structure in which each node contains three fields:

1. **Previous (Prev):** Stores the address of the previous node.
2. **Data:** Stores the actual value.
3. **Next:** Stores the address of the next node.

In a doubly linked list, we can traverse in both forward and backward directions.

**Example:**

```text
          HEAD
            |
            v
NULL <- [10] <--> [20] <--> [30] -> NULL
                              |
                              v
                             TAIL
```

## 2. Representation of Doubly Linked List

Each node contains three parts:

```text
+----------+----------+----------+
|   PREV   |   DATA   |   NEXT   |
+----------+----------+----------+
```

**Explanation:**

- PREV stores the address of the previous node.
- DATA stores the actual data.
- NEXT stores the address of the next node.

**Example:**

```text
HEAD
 |
 v
+------+------+------+
| NULL |  10  | 2000 |---->
+------+------+------+
                    |
                    v
             +------+------+------+
       <-----| 1000 |  20  | 3000 |---->
             +------+------+------+
                                |
                                v
                         +------+------+------+
                   <-----| 2000 |  30  | NULL |
                         +------+------+------+
```

## 3. Representation of Doubly Linked List in Memory

In a doubly linked list, nodes are stored in non-contiguous memory locations.

Each node contains:

- Previous node address.
- Data value.
- Next node address.

**Example:**

Suppose we have three nodes:

| Memory Address | Prev | Data | Next |
|---|---|---|---|
| 1000 | NULL | 10 | 2500 |
| 2500 | 1000 | 20 | 4000 |
| 4000 | 2500 | 30 | NULL |

**Memory Representation:**

```text
HEAD = 1000

Address: 1000
+------+------+------+
| NULL |  10  | 2500 |
+------+------+------+
                    |
                    v
Address: 2500
+------+------+------+
| 1000 |  20  | 4000 |
+------+------+------+
                    |
                    v
Address: 4000
+------+------+------+
| 2500 |  30  | NULL |
+------+------+------+
```

**Important Points:**

1. HEAD stores the address of the first node.
2. The first node's PREV pointer is NULL.
3. The last node's NEXT pointer is NULL.
4. Each node is connected to both its previous and next nodes.
5. Traversal is possible in both directions.

## 4. Structure of Doubly Linked List in C

In C, we use a structure to create a doubly linked list node.

**Syntax:**

```c
struct node
{
    struct node *prev;
    int data;
    struct node *next;
};
```

**Explanation:**

- `struct node *prev` stores the address of the previous node.
- `int data` stores the value.
- `struct node *next` stores the address of the next node.

**Creating a Node:**

```c
struct node *newnode;

newnode = (struct node *)malloc(sizeof(struct node));
```

## 5. Operations on Doubly Linked List

The main operations are:

1. Creation
2. Traversal (Forward and Backward)
3. Insertion
4. Deletion
5. Searching
6. Updating

### 1. Creation Operation

**Definition:**

Creation is the process of creating nodes dynamically and connecting them using PREV and NEXT pointers.

**Algorithm:**

1. Start.
2. Create a new node using `malloc()`.
3. Enter data into the new node.
4. Set PREV and NEXT pointers to NULL.
5. If HEAD is NULL, assign the new node to HEAD.
6. Otherwise, traverse to the last node.
7. Set the last node's NEXT pointer to the new node.
8. Set the new node's PREV pointer to the last node.
9. Repeat for additional nodes.
10. Stop.

**C Code:**

```c
void create()
{
    struct node *newnode, *temp;
    int choice = 1;

    while (choice)
    {
        newnode = (struct node *)malloc(sizeof(struct node));

        printf("Enter data: ");
        scanf("%d", &newnode->data);

        newnode->prev = NULL;
        newnode->next = NULL;

        if (head == NULL)
        {
            head = newnode;
        }
        else
        {
            temp = head;

            while (temp->next != NULL)
            {
                temp = temp->next;
            }

            temp->next = newnode;
            newnode->prev = temp;
        }

        printf("Continue? (1/0): ");
        scanf("%d", &choice);
    }
}
```

### 2. Traversal Operation

**Definition:**

Traversal means visiting each node one by one to access or display its data.

There are two types of traversal:

**A. Forward Traversal**

In forward traversal, we move from the first node to the last node using the NEXT pointer.

**Algorithm:**

1. Start.
2. Check whether HEAD is NULL.
3. If HEAD is NULL, display "List is Empty".
4. Otherwise, assign HEAD to TEMP.
5. Display TEMP's data.
6. Move TEMP to TEMP->next.
7. Repeat until TEMP becomes NULL.
8. Stop.

**C Code:**

```c
void display_forward()
{
    struct node *temp = head;

    if (head == NULL)
    {
        printf("List is Empty");
        return;
    }

    while (temp != NULL)
    {
        printf("%d <-> ", temp->data);
        temp = temp->next;
    }

    printf("NULL");
}
```

**B. Backward Traversal**

In backward traversal, we move from the last node to the first node using the PREV pointer.

**Algorithm:**

1. Start.
2. Check whether HEAD is NULL.
3. If HEAD is NULL, display "List is Empty".
4. Otherwise, assign HEAD to TEMP.
5. Traverse to the last node using NEXT.
6. Display TEMP's data.
7. Move TEMP to TEMP->prev.
8. Repeat until TEMP becomes NULL.
9. Stop.

**C Code:**

```c
void display_backward()
{
    struct node *temp = head;

    if (head == NULL)
    {
        printf("List is Empty");
        return;
    }

    while (temp->next != NULL)
    {
        temp = temp->next;
    }

    while (temp != NULL)
    {
        printf("%d <-> ", temp->data);
        temp = temp->prev;
    }

    printf("NULL");
}
```

### 3. Insertion Operation

**Definition:**

Insertion is the process of adding a new node to the doubly linked list.

There are three types of insertion:

1. Insertion at Beginning.
2. Insertion at End.
3. Insertion at Specific Position.

#### A. Insertion at Beginning

**Algorithm:**

1. Start.
2. Create a new node.
3. Enter data into the new node.
4. Set newnode->prev to NULL.
5. Set newnode->next to HEAD.
6. If HEAD is not NULL, set HEAD->prev to newnode.
7. Assign newnode to HEAD.
8. Stop.

**C Code:**

```c
void insert_begin()
{
    struct node *newnode;

    newnode = (struct node *)malloc(sizeof(struct node));

    printf("Enter data: ");
    scanf("%d", &newnode->data);

    newnode->prev = NULL;
    newnode->next = head;

    if (head != NULL)
    {
        head->prev = newnode;
    }

    head = newnode;
}
```

#### B. Insertion at End

**Algorithm:**

1. Start.
2. Create a new node.
3. Enter data into the new node.
4. Set newnode->next to NULL.
5. If HEAD is NULL, set newnode->prev to NULL and assign it to HEAD.
6. Otherwise, traverse to the last node.
7. Set the last node's NEXT pointer to newnode.
8. Set newnode's PREV pointer to the last node.
9. Stop.

**C Code:**

```c
void insert_end()
{
    struct node *newnode, *temp;

    newnode = (struct node *)malloc(sizeof(struct node));

    printf("Enter data: ");
    scanf("%d", &newnode->data);

    newnode->next = NULL;

    if (head == NULL)
    {
        newnode->prev = NULL;
        head = newnode;
    }
    else
    {
        temp = head;

        while (temp->next != NULL)
        {
            temp = temp->next;
        }

        temp->next = newnode;
        newnode->prev = temp;
    }
}
```

#### C. Insertion at Specific Position

**Algorithm:**

1. Start.
2. Enter the position and data.
3. Create a new node.
4. If position is 1, insert the node at the beginning.
5. Otherwise, traverse to the node just before the required position.
6. If the position is invalid, display an error.
7. Set newnode->next to temp->next.
8. Set newnode->prev to temp.
9. If temp->next is not NULL, update its PREV pointer to newnode.
10. Set temp->next to newnode.
11. Stop.

**C Code:**

```c
void insert_position()
{
    struct node *newnode, *temp;
    int pos, i;

    printf("Enter position: ");
    scanf("%d", &pos);

    if (pos < 1)
    {
        printf("Invalid Position");
        return;
    }

    newnode = (struct node *)malloc(sizeof(struct node));

    printf("Enter data: ");
    scanf("%d", &newnode->data);

    if (pos == 1)
    {
        newnode->prev = NULL;
        newnode->next = head;

        if (head != NULL)
            head->prev = newnode;

        head = newnode;
        return;
    }

    temp = head;

    for (i = 1; i < pos - 1 && temp != NULL; i++)
    {
        temp = temp->next;
    }

    if (temp == NULL)
    {
        printf("Invalid Position");
        free(newnode);
        return;
    }

    newnode->next = temp->next;
    newnode->prev = temp;

    if (temp->next != NULL)
        temp->next->prev = newnode;

    temp->next = newnode;
}
```

### 4. Deletion Operation

**Definition:**

Deletion is the process of removing a node from the doubly linked list.

There are three types of deletion:

1. Deletion at Beginning.
2. Deletion at End.
3. Deletion at Specific Position.

#### A. Deletion at Beginning

**Algorithm:**

1. Start.
2. Check whether HEAD is NULL.
3. If HEAD is NULL, display "List is Empty".
4. Otherwise, store HEAD in TEMP.
5. Move HEAD to HEAD->next.
6. If HEAD is not NULL, set HEAD->prev to NULL.
7. Free TEMP.
8. Stop.

**C Code:**

```c
void delete_begin()
{
    struct node *temp;

    if (head == NULL)
    {
        printf("List is Empty");
        return;
    }

    temp = head;
    head = head->next;

    if (head != NULL)
    {
        head->prev = NULL;
    }

    free(temp);
}
```

#### B. Deletion at End

**Algorithm:**

1. Start.
2. Check whether HEAD is NULL.
3. If HEAD is NULL, display "List is Empty".
4. Otherwise, traverse to the last node.
5. If only one node exists, set HEAD to NULL.
6. Otherwise, set the previous node's NEXT pointer to NULL.
7. Free the last node.
8. Stop.

**C Code:**

```c
void delete_end()
{
    struct node *temp;

    if (head == NULL)
    {
        printf("List is Empty");
        return;
    }

    temp = head;

    if (temp->next == NULL)
    {
        head = NULL;
        free(temp);
        return;
    }

    while (temp->next != NULL)
    {
        temp = temp->next;
    }

    temp->prev->next = NULL;

    free(temp);
}
```

#### C. Deletion at Specific Position

**Algorithm:**

1. Start.
2. Enter the position.
3. Check whether HEAD is NULL or position is invalid.
4. Traverse to the required node.
5. If the node does not exist, display an error.
6. If the node is the first node, update HEAD.
7. Otherwise, connect the previous node to the next node.
8. If the next node exists, update its PREV pointer.
9. Free the deleted node.
10. Stop.

**C Code:**

```c
void delete_position()
{
    struct node *temp;
    int pos, i;

    printf("Enter position: ");
    scanf("%d", &pos);

    if (head == NULL || pos < 1)
    {
        printf("Invalid Position");
        return;
    }

    temp = head;

    for (i = 1; i < pos && temp != NULL; i++)
    {
        temp = temp->next;
    }

    if (temp == NULL)
    {
        printf("Invalid Position");
        return;
    }

    if (temp->prev != NULL)
    {
        temp->prev->next = temp->next;
    }
    else
    {
        head = temp->next;
    }

    if (temp->next != NULL)
    {
        temp->next->prev = temp->prev;
    }

    free(temp);
}
```

### 5. Searching Operation

**Definition:**

Searching means finding a particular element in the doubly linked list.

**Algorithm:**

1. Start.
2. Enter the element to be searched.
3. Assign HEAD to TEMP.
4. Set POSITION to 1.
5. Compare TEMP's data with the search element.
6. If both are equal, display the position.
7. Otherwise, move TEMP to the next node.
8. Repeat until TEMP becomes NULL.
9. If the element is not found, display "Element Not Found".
10. Stop.

**C Code:**

```c
void search()
{
    struct node *temp = head;
    int key, pos = 1;

    printf("Enter element: ");
    scanf("%d", &key);

    while (temp != NULL)
    {
        if (temp->data == key)
        {
            printf("Element found at position %d", pos);
            return;
        }

        temp = temp->next;
        pos++;
    }

    printf("Element Not Found");
}
```

### 6. Updating Operation

**Definition:**

Updating means changing the data value of an existing node.

**Algorithm:**

1. Start.
2. Enter the position and new value.
3. Assign HEAD to TEMP.
4. Traverse to the required position.
5. If the position is invalid, display an error.
6. Otherwise, update TEMP's data.
7. Stop.

**C Code:**

```c
void update()
{
    struct node *temp = head;
    int pos, value, i;

    printf("Enter position: ");
    scanf("%d", &pos);

    if (pos < 1)
    {
        printf("Invalid Position");
        return;
    }

    for (i = 1; i < pos && temp != NULL; i++)
    {
        temp = temp->next;
    }

    if (temp == NULL)
    {
        printf("Invalid Position");
    }
    else
    {
        printf("Enter new value: ");
        scanf("%d", &value);

        temp->data = value;
    }
}
```

---

## 6. Complete C Program for Doubly Linked List

```c
#include <stdio.h>
#include <stdlib.h>

struct node
{
    struct node *prev;
    int data;
    struct node *next;
};

struct node *head = NULL;

void create()
{
    struct node *newnode, *temp;
    int choice = 1;

    while (choice)
    {
        newnode = malloc(sizeof(struct node));

        if (newnode == NULL)
        {
            printf("Memory Allocation Failed\n");
            return;
        }

        printf("Enter data: ");
        scanf("%d", &newnode->data);

        newnode->prev = NULL;
        newnode->next = NULL;

        if (head == NULL)
        {
            head = newnode;
        }
        else
        {
            temp = head;

            while (temp->next != NULL)
                temp = temp->next;

            temp->next = newnode;
            newnode->prev = temp;
        }

        printf("Continue? (1/0): ");
        scanf("%d", &choice);
    }
}

void display_forward()
{
    struct node *temp = head;

    if (head == NULL)
    {
        printf("List is Empty\n");
        return;
    }

    while (temp != NULL)
    {
        printf("%d <-> ", temp->data);
        temp = temp->next;
    }

    printf("NULL\n");
}

void display_backward()
{
    struct node *temp = head;

    if (head == NULL)
    {
        printf("List is Empty\n");
        return;
    }

    while (temp->next != NULL)
        temp = temp->next;

    while (temp != NULL)
    {
        printf("%d <-> ", temp->data);
        temp = temp->prev;
    }

    printf("NULL\n");
}

void insert_begin()
{
    struct node *newnode = malloc(sizeof(struct node));

    if (newnode == NULL)
        return;

    printf("Enter data: ");
    scanf("%d", &newnode->data);

    newnode->prev = NULL;
    newnode->next = head;

    if (head != NULL)
        head->prev = newnode;

    head = newnode;
}

void insert_end()
{
    struct node *newnode = malloc(sizeof(struct node));
    struct node *temp;

    if (newnode == NULL)
        return;

    printf("Enter data: ");
    scanf("%d", &newnode->data);

    newnode->next = NULL;

    if (head == NULL)
    {
        newnode->prev = NULL;
        head = newnode;
        return;
    }

    temp = head;

    while (temp->next != NULL)
        temp = temp->next;

    temp->next = newnode;
    newnode->prev = temp;
}

void delete_begin()
{
    struct node *temp;

    if (head == NULL)
    {
        printf("List is Empty\n");
        return;
    }

    temp = head;
    head = head->next;

    if (head != NULL)
        head->prev = NULL;

    free(temp);
}

void delete_end()
{
    struct node *temp;

    if (head == NULL)
    {
        printf("List is Empty\n");
        return;
    }

    temp = head;

    if (temp->next == NULL)
    {
        head = NULL;
        free(temp);
        return;
    }

    while (temp->next != NULL)
        temp = temp->next;

    temp->prev->next = NULL;
    free(temp);
}

void search()
{
    struct node *temp = head;
    int key, pos = 1;

    printf("Enter element: ");
    scanf("%d", &key);

    while (temp != NULL)
    {
        if (temp->data == key)
        {
            printf("Found at position %d\n", pos);
            return;
        }

        temp = temp->next;
        pos++;
    }

    printf("Element Not Found\n");
}

int main()
{
    int choice;

    while (1)
    {
        printf("\n--- DOUBLY LINKED LIST ---\n");
        printf("1. Create\n");
        printf("2. Display Forward\n");
        printf("3. Display Backward\n");
        printf("4. Insert at Beginning\n");
        printf("5. Insert at End\n");
        printf("6. Delete at Beginning\n");
        printf("7. Delete at End\n");
        printf("8. Search\n");
        printf("9. Exit\n");

        printf("Enter choice: ");
        scanf("%d", &choice);

        switch (choice)
        {
            case 1:
                create();
                break;

            case 2:
                display_forward();
                break;

            case 3:
                display_backward();
                break;

            case 4:
                insert_begin();
                break;

            case 5:
                insert_end();
                break;

            case 6:
                delete_begin();
                break;

            case 7:
                delete_end();
                break;

            case 8:
                search();
                break;

            case 9:
                exit(0);

            default:
                printf("Invalid Choice\n");
        }
    }

    return 0;
}
```

---

## 7. Time Complexity of Doubly Linked List

| Operation | Time Complexity |
|---|---|
| Creation (n nodes) | O(n) |
| Forward Traversal | O(n) |
| Backward Traversal | O(n) |
| Insertion at Beginning | O(1) |
| Insertion at End | O(n) |
| Insertion at Specific Position | O(n) |
| Deletion at Beginning | O(1) |
| Deletion at End | O(n) |
| Deletion at Specific Position | O(n) |
| Searching | O(n) |
| Updating by Position | O(n) |

**Note:** If a TAIL pointer is maintained, insertion and deletion at the end can be performed in O(1) time.

---

## 8. Advantages of Doubly Linked List

1. Traversal is possible in both forward and backward directions.
2. Insertion and deletion are easier when the target node is known.
3. We can move to the previous node directly.
4. Deletion of a given node does not require searching for its previous node.
5. Useful for implementing navigation systems.

## 9. Disadvantages of Doubly Linked List

1. Requires extra memory for the PREV pointer.
2. More complex than a singly linked list.
3. Pointer management is difficult.
4. Insertion and deletion require updating multiple pointers.
5. Requires more memory than a singly linked list.

## 10. Applications of Doubly Linked List

1. Browser forward and backward navigation.
2. Music playlists (next and previous songs).
3. Undo and redo operations.
4. Image viewers (next and previous images).
5. Deque implementation.
6. Navigation systems.
7. LRU Cache implementation.

## 11. Difference Between Singly Linked List and Doubly Linked List

| Singly Linked List | Doubly Linked List |
|---|---|
| Contains two fields | Contains three fields |
| Data and NEXT pointer | PREV, DATA and NEXT pointers |
| Traversal in one direction | Traversal in both directions |
| Requires less memory | Requires more memory |
| Cannot directly access previous node | Can directly access previous node |
| Deletion requires access to previous node | Deletion is easier when node is known |
| Simple implementation | Comparatively complex implementation |
