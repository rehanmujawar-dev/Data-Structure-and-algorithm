# Linked List

## 1. What is a Linked List?

**Definition:**

A Linked List is a linear data structure in which elements (nodes) are stored in non-contiguous memory locations.

Each node contains two parts:

1. **Data:** Stores the actual value.
2. **Pointer (Next):** Stores the address of the next node.

Unlike arrays, linked list elements are not stored in continuous memory locations.

**Example:**

```text
HEAD
  |
  v
+------+------+
|  10  |   *--|---->
+------+------+
              |
              v
       +------+------+
       |  20  |   *--|---->
       +------+------+
                    |
                    v
             +------+------+
             |  30  | NULL |
             +------+------+
```

## 2. Representation of Linked List

A linked list consists of multiple nodes connected using pointers.

**Each node contains:**

- Data field
- Next pointer field

**Node Representation:**

```text
+-------------+-------------+
|    DATA     |    NEXT     |
+-------------+-------------+
```

**Example:**

```text
HEAD
 |
 v
+------+------+
|  10  | 2000 |
+------+------+
          |
          v
+------+------+
|  20  | 3000 |
+------+------+
          |
          v
+------+------+
|  30  | NULL |
+------+------+
```

Here:

- HEAD stores the address of the first node.
- 10, 20, 30 are data values.
- NEXT stores the address of the next node.
- NULL indicates the end of the linked list.

## 3. Representation of Linked List in Memory

In an array, elements are stored in continuous memory locations.

But in a linked list, nodes are stored at different memory locations and connected using pointers.

**Example:**

Suppose we have three nodes:

| Memory Address | Data | Next |
|---|---|---|
| 1000 | 10 | 2500 |
| 2500 | 20 | 4000 |
| 4000 | 30 | NULL |

**Memory Representation:**

```text
HEAD = 1000

Memory Address: 1000
+------+------+
|  10  | 2500 |
+------+------+
          |
          v
Memory Address: 2500
+------+------+
|  20  | 4000 |
+------+------+
          |
          v
Memory Address: 4000
+------+------+
|  30  | NULL |
+------+------+
```

**Important Points:**

- Nodes are stored in non-contiguous memory locations.
- Each node contains data and a pointer.
- The first node is accessed using HEAD.
- The last node contains NULL in its next pointer.
- Memory is allocated dynamically using `malloc()` in C.

## 4. Types of Linked List

There are four main types of linked lists:

1. **Singly Linked List:** Each node points to the next node.
2. **Doubly Linked List:** Each node contains pointers to both previous and next nodes.
3. **Circular Singly Linked List:** The last node points to the first node.
4. **Circular Doubly Linked List:** Each node has previous and next pointers, and the last and first nodes are connected.

## 5. Advantages of Linked List

1. Dynamic memory allocation.
2. Size can increase or decrease at runtime.
3. Insertion and deletion are easy.
4. No need for continuous memory locations.
5. Efficient memory utilization when compared with fixed-size arrays.

## 6. Disadvantages of Linked List

1. Extra memory is required for pointers.
2. Random access is not possible.
3. Searching takes more time.
4. Pointer handling makes implementation complex.
5. No direct access to elements using an index.

## 7. Applications of Linked List

1. Implementation of stacks and queues.
2. Dynamic memory management.
3. Music playlists.
4. Browser forward and backward navigation.
5. Undo and redo operations.
6. Polynomial representation.
7. Graph representation using adjacency lists.

---

# Singly Linked List

## 1. What is a Singly Linked List?

**Definition:**

A Singly Linked List is a type of linked list in which each node contains two fields: Data and Next Pointer.

The next pointer stores the address of the next node.

The last node contains NULL, which indicates the end of the list.

**Representation:**

```text
HEAD
 |
 v
+------+------+
| DATA | NEXT |---->
+------+------+
              |
              v
       +------+------+
       | DATA | NEXT |---->
       +------+------+
                    |
                    v
             +------+------+
             | DATA | NULL |
             +------+------+
```

## 2. Structure of Singly Linked List in C

In C, we use a structure to create a node.

**Syntax:**

```c
struct node
{
    int data;
    struct node *next;
};
```

**Explanation:**

- `struct node` defines a node.
- `int data` stores the value.
- `struct node *next` stores the address of the next node.

**Creating a Node:**

```c
struct node *newnode;

newnode = (struct node *)malloc(sizeof(struct node));
```

Here, `malloc()` dynamically allocates memory for a new node.

---

## 3. Operations on Singly Linked List

The main operations of a singly linked list are:

1. Creation
2. Traversal (Display)
3. Insertion
4. Deletion
5. Searching
6. Updating

### 1. Creation Operation

**Definition:**

Creation is the process of creating nodes dynamically and connecting them using pointers.

**Algorithm:**

1. Start.
2. Create a new node using `malloc()`.
3. Enter data into the new node.
4. Set the next pointer of the new node to NULL.
5. If HEAD is NULL, assign the new node to HEAD.
6. Otherwise, traverse to the last node.
7. Connect the last node to the new node.
8. Repeat for additional nodes.
9. Stop.

**C Code:**

```c
#include <stdio.h>
#include <stdlib.h>

struct node
{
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
        newnode = (struct node *)malloc(sizeof(struct node));

        printf("Enter data: ");
        scanf("%d", &newnode->data);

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
        }

        printf("Do you want to continue? (1/0): ");
        scanf("%d", &choice);
    }
}
```

### 2. Traversal (Display) Operation

**Definition:**

Traversal means visiting each node of the linked list one by one to display its data.

**Algorithm:**

1. Start.
2. Check whether HEAD is NULL.
3. If HEAD is NULL, display "List is Empty".
4. Otherwise, assign HEAD to TEMP.
5. Display the data of TEMP.
6. Move TEMP to the next node.
7. Repeat until TEMP becomes NULL.
8. Stop.

**C Code:**

```c
void display()
{
    struct node *temp;

    if (head == NULL)
    {
        printf("List is Empty");
    }
    else
    {
        temp = head;

        while (temp != NULL)
        {
            printf("%d -> ", temp->data);
            temp = temp->next;
        }

        printf("NULL");
    }
}
```

### 3. Insertion Operation

**Definition:**

Insertion is the process of adding a new node to the linked list.

There are three types of insertion:

1. Insertion at the Beginning.
2. Insertion at the End.
3. Insertion at a Specific Position.

#### A. Insertion at Beginning

**Algorithm:**

1. Start.
2. Create a new node.
3. Enter data into the new node.
4. Assign HEAD to the next pointer of the new node.
5. Assign the new node to HEAD.
6. Stop.

**C Code:**

```c
void insert_begin()
{
    struct node *newnode;

    newnode = (struct node *)malloc(sizeof(struct node));

    printf("Enter data: ");
    scanf("%d", &newnode->data);

    newnode->next = head;
    head = newnode;
}
```

#### B. Insertion at End

**Algorithm:**

1. Start.
2. Create a new node.
3. Enter data into the new node.
4. Set its next pointer to NULL.
5. If HEAD is NULL, assign the new node to HEAD.
6. Otherwise, traverse to the last node.
7. Connect the last node to the new node.
8. Stop.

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
    }
}
```

#### C. Insertion at Specific Position

**Algorithm:**

1. Start.
2. Enter the position and data.
3. Create a new node.
4. If position is 1, connect the new node before HEAD and update HEAD.
5. Otherwise, traverse to the node just before the required position.
6. If the position is invalid, display an error.
7. Set the new node's next pointer to the current node's next pointer.
8. Set the current node's next pointer to the new node.
9. Stop.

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
        newnode->next = head;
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
    temp->next = newnode;
}
```

### 4. Deletion Operation

**Definition:**

Deletion is the process of removing a node from the linked list.

There are three types of deletion:

1. Deletion at the Beginning.
2. Deletion at the End.
3. Deletion at a Specific Position.

#### A. Deletion at Beginning

**Algorithm:**

1. Start.
2. Check whether HEAD is NULL.
3. If HEAD is NULL, display "List is Empty".
4. Otherwise, assign HEAD to TEMP.
5. Move HEAD to the next node.
6. Free the TEMP node.
7. Stop.

**C Code:**

```c
void delete_begin()
{
    struct node *temp;

    if (head == NULL)
    {
        printf("List is Empty");
    }
    else
    {
        temp = head;
        head = head->next;
        free(temp);
    }
}
```

#### B. Deletion at End

**Algorithm:**

1. Start.
2. Check whether HEAD is NULL.
3. If HEAD is NULL, display "List is Empty".
4. If only one node exists, free it and set HEAD to NULL.
5. Otherwise, traverse to the second-last node.
6. Store the last node in TEMP.
7. Set the second-last node's next pointer to NULL.
8. Free the TEMP node.
9. Stop.

**C Code:**

```c
void delete_end()
{
    struct node *temp, *prev;

    if (head == NULL)
    {
        printf("List is Empty");
    }
    else if (head->next == NULL)
    {
        free(head);
        head = NULL;
    }
    else
    {
        temp = head;

        while (temp->next != NULL)
        {
            prev = temp;
            temp = temp->next;
        }

        prev->next = NULL;
        free(temp);
    }
}
```

#### C. Deletion at Specific Position

**Algorithm:**

1. Start.
2. Enter the position.
3. Check whether the list is empty or position is invalid.
4. If position is 1, delete the first node and update HEAD.
5. Otherwise, traverse to the node before the required position.
6. Store the node to be deleted in TEMP.
7. Connect the previous node to the next node of TEMP.
8. Free TEMP.
9. Stop.

**C Code:**

```c
void delete_position()
{
    struct node *temp, *prev;
    int pos, i;

    printf("Enter position: ");
    scanf("%d", &pos);

    if (head == NULL || pos < 1)
    {
        printf("Invalid Position");
        return;
    }

    if (pos == 1)
    {
        temp = head;
        head = head->next;
        free(temp);
        return;
    }

    prev = head;

    for (i = 1; i < pos - 1 && prev != NULL; i++)
    {
        prev = prev->next;
    }

    if (prev == NULL || prev->next == NULL)
    {
        printf("Invalid Position");
        return;
    }

    temp = prev->next;
    prev->next = temp->next;

    free(temp);
}
```

### 5. Searching Operation

**Definition:**

Searching means finding a particular element in the linked list.

**Algorithm:**

1. Start.
2. Enter the value to be searched.
3. Assign HEAD to TEMP.
4. Set POSITION to 1.
5. Compare TEMP's data with the search value.
6. If both are equal, display the position.
7. Otherwise, move TEMP to the next node.
8. Repeat until TEMP becomes NULL.
9. If the value is not found, display "Element Not Found".
10. Stop.

**C Code:**

```c
void search()
{
    struct node *temp;
    int key, pos = 1;

    printf("Enter element to search: ");
    scanf("%d", &key);

    temp = head;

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
6. Otherwise, update the data of TEMP.
7. Stop.

**C Code:**

```c
void update()
{
    struct node *temp;
    int pos, value, i;

    printf("Enter position: ");
    scanf("%d", &pos);

    if (pos < 1)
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

## 4. Complete C Program for Singly Linked List

```c
#include <stdio.h>
#include <stdlib.h>

struct node
{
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
        newnode = (struct node *)malloc(sizeof(struct node));

        if (newnode == NULL)
        {
            printf("Memory Allocation Failed");
            return;
        }

        printf("Enter data: ");
        scanf("%d", &newnode->data);

        newnode->next = NULL;

        if (head == NULL)
            head = newnode;
        else
        {
            temp = head;

            while (temp->next != NULL)
                temp = temp->next;

            temp->next = newnode;
        }

        printf("Continue? (1/0): ");
        scanf("%d", &choice);
    }
}

void display()
{
    struct node *temp = head;

    if (head == NULL)
    {
        printf("List is Empty\n");
        return;
    }

    while (temp != NULL)
    {
        printf("%d -> ", temp->data);
        temp = temp->next;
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

    newnode->next = head;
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
        head = newnode;
    else
    {
        temp = head;

        while (temp->next != NULL)
            temp = temp->next;

        temp->next = newnode;
    }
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
    free(temp);
}

void delete_end()
{
    struct node *temp, *prev = NULL;

    if (head == NULL)
    {
        printf("List is Empty\n");
        return;
    }

    temp = head;

    if (temp->next == NULL)
    {
        free(temp);
        head = NULL;
        return;
    }

    while (temp->next != NULL)
    {
        prev = temp;
        temp = temp->next;
    }

    prev->next = NULL;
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

    printf("Not Found\n");
}

int main()
{
    int choice;

    while (1)
    {
        printf("\n--- SINGLY LINKED LIST ---\n");
        printf("1. Create\n");
        printf("2. Display\n");
        printf("3. Insert at Beginning\n");
        printf("4. Insert at End\n");
        printf("5. Delete at Beginning\n");
        printf("6. Delete at End\n");
        printf("7. Search\n");
        printf("8. Exit\n");

        printf("Enter choice: ");
        scanf("%d", &choice);

        switch (choice)
        {
            case 1:
                create();
                break;

            case 2:
                display();
                break;

            case 3:
                insert_begin();
                break;

            case 4:
                insert_end();
                break;

            case 5:
                delete_begin();
                break;

            case 6:
                delete_end();
                break;

            case 7:
                search();
                break;

            case 8:
                exit(0);

            default:
                printf("Invalid Choice\n");
        }
    }

    return 0;
}
```

---

## 5. Time Complexity of Singly Linked List

| Operation | Time Complexity |
|---|---|
| Creation (n nodes) | O(n) |
| Traversal | O(n) |
| Insertion at Beginning | O(1) |
| Insertion at End | O(n) |
| Insertion at Specific Position | O(n) |
| Deletion at Beginning | O(1) |
| Deletion at End | O(n) |
| Deletion at Specific Position | O(n) |
| Searching | O(n) |
| Updating by Position | O(n) |

**Note:** Insertion at the end becomes O(1) if a tail pointer is maintained.

---

## 6. Difference Between Array and Linked List

| Array | Linked List |
|---|---|
| Fixed size (in ordinary static arrays) | Dynamic size |
| Continuous memory allocation | Non-contiguous memory allocation |
| Direct access is possible | Sequential access is required |
| Insertion and deletion are costly | Insertion and deletion can be efficient |
| No extra pointer memory required | Extra pointer memory required |
| Better cache locality | Comparatively poor cache locality |

## 7. Difference Between Linked List and Singly Linked List

| Linked List | Singly Linked List |
|---|---|
| General linear data structure | Specific type of linked list |
| Can have different types | Contains only next pointer |
| Includes singly, doubly and circular types | Each node points only to the next node |
| May have different node structures | Node contains data and next pointer |

