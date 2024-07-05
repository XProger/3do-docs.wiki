# About Linked Lists
Linked lists are used throughout Portfolio and in applications you create with it. To make using lists easier (and to meet the needs of system software and its lists), the kernel defines a special type of linked list, known as a Portfolio list. The kernel also provides a variety of functions for creating and managing Portfolio lists.

Like all linked lists, Portfolio lists are dynamic; they can expand and contract as needed. Their contents, known as nodes, are ordered (there is a first node, a second node, and so on), and you can add a new node at any position in a list. The following sections explain how Portfolio lists are different from other linked lists.

# Characteristics of Portfolio Lists
Unlike ordinary linked lists, which contain only nodes, Portfolio lists also contain a special component known as an anchor, which marks both ends of the list. The anchor (which is implemented as a C union) serves as both the beginning-of-list marker (known as the head anchor) and the end-of-list marker (known as the tail anchor). Figure 1 illustrates an anchored list.

![image](https://github.com/XProger/3do-docs/assets/796763/3a3c3fe1-6b07-4872-9d61-5843fed2422f)

**Figure 1:** _Anchored list._

When a task traverses a Portfolio list, it determines whether it's at the beginning or end of the list by testing to see if the subsequent node is an anchor.

As the previous illustration shows, Portfolio lists are doubly linked: Each node contains two pointers, one to point to the following node or anchor and one to the previous node or anchor. As a result, back-to-front list traversals are as efficient as front-to-back traversals.

# Characteristics of Nodes
In Portfolio lists, there are special data structures that contain only information needed for list management. This information includes the necessary forward and backward pointers, a priority value (described later in this section), and other fields that are used primarily by the operating system. A node can also have a name. Use the [FindNamedNode()](FindNamedNode) call to find a node by name.

To create a list component, you define a data structure whose first field is a node. An example is the NoteTracker structure defined in the music library:

**Example 1:** _The Note Tracker structure in the music library._
```c
typedef struct NoteTracker
{
    Node    nttr_Node;
    int8    nttr_Note;
    int8    nttr_MixerChannel;
    uint8   nttr_Flags;
    int8    nttr_Channel;  /* MIDI */
    Item    nttr_Instrument;
} NoteTracker;
```
To pass such a component to one of the many list-manipulation functions that takes a Node structure as an argument, you simply cast the argument to type Node. Here's an example:
```c
AddTail(&DSPPData.dspp_ExternalList, (Node*)dext);
```
Every node in a list has a priority (a value from 0-255 that is stored in the `n_Priority` field of the `Node` structure). When you use a list, you have the option of keeping its nodes sorted by priority (done automatically by the kernel if you use [InsertNodeFromHead()](InsertNodeFromHead) or [InsertNodeFromTail()](InsertNodeFromTail)), or you can specify other ways to arrange the contents (by using the [UniversalInsertNode()](UniversalInsertNode) function). You can also change the priority of a node in a list with the [SetNodePri()](SetNodePri) function, whereupon the kernel automatically repositions the node in the list to reflect its new priority value.

A node can be in only one list at a time.

# Creating and Initializing a List
To create an empty linked list, you first create a variable of type List. You then initialize the list, which gives the list a name and initializes its head and tail anchors, by calling the [InitList()](InitList) function:
```c
void InitList(List *l, const char *name)
```
The `l` argument is a pointer to the list to be initialized. The name argument is the name of the list.

Another way to initialize a list is by using the `INITLIST` macro. This macro lets you define a fully initialized List as a variable. By using the macro, you avoid the need to call the [InitList()](InitList) function. Here is an example of using the `INITLIST` macro to create a variable called listOfStuff:
```c
static List listOfStuff = INITLIST(listOfStuff, "List Name");
```

# Adding a Node to a List
You can add a node to a list in any of the following ways:
* The beginning or end of a list.
* A position in the list that corresponds to the node's priority.
* A position in the list determined by comparing one or more values contained in the node to values of nodes currently in the list, or relative to another node already in the list.

The following sections describe each of these cases.

## Adding a Node to the Head of a List
To add a node to the head of a list, use the [AddHead()](AddHead) function:
```c
void AddHead(List *l, Node *n)
```
The `l` argument is a pointer to the list to which to add the node, while the `n` argument is a pointer to the node to add.

## Adding a Node to the Tail of a List
To add a node to the tail of a list, use the [AddTail()](AddTail) function:
```c
void AddTail(List *l, Node *n)
```
The `l` argument is a pointer to the list to which to add the node, while the `n` argument is a pointer to the node to add.

## Adding a Node After Another Node in a List
To add a node to a list and position it after another node already in the list, use the [InsertNodeAfter()](InsertNodeAfter) function:
```c
void InsertNodeAfter(Node *oldNode, Node *newNode)
```
The `oldNode` argument is a pointer to a node already in the list, while the `newNode` argument is a pointer to the new node to insert.

## Adding a Node Before Another Node in a List
To add a node to a list and position it before another node already in the list, use the [InsertNodeBefore()](InsertNodeBefore) function:
```c
void InsertNodeBefore(Node *oldNode, Node *newNode)
```
The `oldNode` argument is a pointer to a node already in the list, while the `newNode` argument is a pointer to the new node to insert.

## Adding a Node According to Its Priority
The nodes in a list are often arranged by priority. To insert a new node immediately before any other nodes of the same priority, use the [InsertNodeFromHead()](InsertNodeFromHead) function:
```c
void InsertNodeFromHead(List *l, Node *n)
```
As in the other functions for adding nodes, the `l` argument is a pointer to the list to which to add the node, while the `n` argument is a pointer to the node to add.

The name [InsertNodeFromHead()](InsertNodeFromHead) refers to the way the kernel traverses the list to find the correct position for a new node: it compares the priority of the new node to the priorities of nodes already in the list, beginning at the head of the list, and inserts the new node immediately after nodes with higher priorities. If the priorities of all the nodes in the list are higher than the priority of the new node, the node is added to the end of the list.

To insert a new node immediately after all other nodes of the same priority, you use the [InsertNodeFromTail()](InsertNodeFromTail) function:
```c
void InsertNodeFromTail(List *l, Node *n)
```
Again, the `l` argument is a pointer to the list to which to add the node, while the `n` argument is a pointer to the node to add. As with [InsertNodeFromHead()](InsertNodeFromHead), the name [InsertNodeFromTail()](InsertNodeFromTail) refers to the way the kernel traverses the list to find the correct position for the new node: it compares the priority of the new node to the priorities of nodes already in the list, beginning at the tail of the list, and inserts the new node immediately before nodes with lower priorities. If the priorities of all the nodes in the list are lower, the node is added to the head of the list.

## Adding a Node According to Other Node Values
Arranging list nodes by priority is only one way to order a list. You can arrange the nodes in a list by node values other than priority by using the [UniversalInsertNode()](UniversalInsertNode) function to insert new nodes:
```c
void UniversalInsertNode(List *l, Node *n, bool (*f)(Node *n, Node *m))
```
The `l` argument is a pointer to the list to which to add the node, while the `n` argument is a pointer to the node to add. Like [InsertNodeFromHead()](InsertNodeFromHead), [UniversalInsertNode()](UniversalInsertNode) compares the node to be inserted with nodes already in the list, beginning with the first node. The difference is that it uses the comparison function `f` provided by your task to compare the new node to existing nodes. If the comparison function returns `TRUE`, the new node is inserted immediately before the node to which it was compared. If the comparison function always returns `FALSE`, the new node becomes the last node in the list. The comparison function, whose arguments are pointers to two nodes, can use any data in the nodes for the comparison.

# Changing the Priority of a Node
List nodes are often ordered by priority. You can change the priority of a list node (and thereby change its position in the list) by using the [SetNodePri()](SetNodePri) function:
```c
uint8 SetNodePri(Node *n, uint8 newpri)
```
The `n` argument is a pointer to the list node whose priority you want to change. The `newpri` argument specifies the new priority for the node (a value from 0 to 255). The function returns the previous priority of the node. When you change the priority of a node, the kernel automatically moves the node immediately.

# Removing a Node From a List
You can remove the first node, the last node, or a specific node from a list. The following sections explain how to do it.

## Removing the First Node
To remove the first node from a list, use the [RemHead()](RemHead) function:
```c
Node *RemHead(List *l)
```
The `l` argument is a pointer to the list from which you want to remove the node. The function returns a pointer to the node that was removed from the list or `NULL` if the list was empty.

## Removing the Last Node
To remove the last node from a list, use the [RemTail()](RemTail) function:
```c
Node *RemTail(List *l)
```
The `l` argument is a pointer to the list from which you want to remove the node. The function returns a pointer to the node that was removed from the list or `NULL` if the list was empty.

## Removing a Specific Node
To remove a specific node from a list, use the [RemNode()](RemNode) function:
```c
void RemNode(Node *n)
```
The `n` argument is a pointer to the node you want to remove. Because a node can be only in one list, the node is automatically removed from the correct list.

# Finding out If a List Is Empty
To find out if a list is empty, use [IsListEmpty()](IsListEmpty):
```c
bool IsListEmpty(const List *l)
```
The `l` argument is a pointer to the list to check. The macro returns `TRUE` if the list is empty or `FALSE` if it isn't.

# Traversing a List
You can traverse a list equally quickly from front to back or from back to front. The following sections explain how.

## Traversing a List From Front to Back
To traverse a list from front to back, use [ScanList()](ScanList). It iterates through all of the elements in the list.

**Example 1:** _Traversing a list front to back._
```c
ScanList(list, n, DataType)
{
    /* here you can dereference "n" */
}
```
[ScanList()](ScanList) is a macro made up of the simpler macros [FirstNode()](FirstNode), [IsNode()](IsNode), and [NextNode()](NextNode).
Use [FirstNode()](FirstNode) to get the first node in a list:
```c
Node *FirstNode(const List *l)
```
The `l` argument is a pointer to the list the node is in. The macro returns a pointer to the first node in the list or, if the list is empty, a pointer to the tail anchor.

To check to see if a node is an actual node rather than the tail anchor, use [IsNode()](IsNode):
```c
bool IsNode(const List *l, const Node *n)
```
The `l` argument is a pointer to the list containing the node; the `n` argument is a pointer to the node to check. The macro returns `FALSE` if it is the tail anchor or `TRUE` for any other node. [IsNode()](IsNode) returns `TRUE` for any node that is not the tail anchor, no matter if the node is in the specified list.)

To go from one node to its successor in the same list, use [NextNode()](NextNode):
```c
Node *NextNode(const Node *n)
```
The `n` argument is a pointer to the current node. (This node must be in a list.) The macro returns a pointer to the next node in the list or, if the current node is the last node in the list, to the tail anchor.

## Traversing a List From Back to Front
To traverse a list from front to back, use the [ScanListB()](ScanListB) macro. It iterates through all the elements in the list.

**Example 2:** _Traversing a list back to front._
```c
ScanListB(list, n, DataType)
{
    /* here you can dereference "n" */
}
```
[ScanListB()](ScanListB) is a macro made up of the simpler macros [LastNode()](LastNode), [IsNodeB()](IsNodeB), and [PrevNode()](PrevNode).

Use [LastNode()](LastNode) to get the last node in a list:
```c
Node *LastNode(const List *l)
```
The `l` argument is a pointer to the list the node is in. The macro returns a pointer to the last node in the list or, if the list is empty, a pointer to the head anchor.

To check to see if a node is an actual node rather than the head anchor, use [IsNodeB()](IsNodeB):
```c
bool IsNodeB(const List *l, const Node *n)
```
The `l` argument is a pointer to the list containing the node to check; the `n` argument is a pointer to the node to check. The macro returns `FALSE` if it is the head anchor or `TRUE` for any other node. (The macro returns `TRUE` for any node that is not the head anchor, whether or not the node is in the specified list.)

To go from one node to its predeccessor in the list, use the [PrevNode()](PrevNode) macro:
```c
Node *PrevNode(const Node *n)
```
The `n` argument is a pointer to the current node. (This node must be in a list.) The macro returns a pointer to the previous node in the list or, if the current node is the first node in the list, to the head anchor.

# Finding a Node by Name
Because list nodes can have names, you can search for a node with a particular name with the [FindNamedNode()](FindNamedNode) function:
```c
Node *FindNamedNode(const List *l, const char *name)
```
The `l` argument is a pointer to the list to search; the `name` argument is the name of the node for which to search. The function returns a pointer to the Node structure or `NULL` if the named node is not found. The search is not case-sensitive; that is, the kernel does not distinguish uppercase and lowercase letters in the node names.

# Finding a Node by Its Ordinal Position
You can find a node that appears in a given position from the beginning or end of a list. To find a node from the beginning of a list, use the [FindNodeFromHead()](FindNodeFromHead) function:
```c
Node *FindNodeFromHead(const List *l, uint32 position)
```
The `l` argument is a pointer to the list to search; the `position` argument is the position of the node sought within the list, counting from the head of the list. The first node in the list has position 0. The function returns a pointer to the node, or `NULL` if there are not enough nodes in the list for the requested position.

To find a node from the end of a list, use the [FindNodeFromTail()](FindNodeFromTail) function:
```c
Node *FindNodeFromTail(const List *l, uint32 position)
```
The `l` argument is a pointer to the list to search; the `position` argument is the position of the node sought within the list, counting from the tail of the list. The last node in the list has position 0. The function returns a pointer to the node, or `NULL` if there are not enough nodes in the list for the requested position.

# Determining the Ordinal Position of a Node
Given a list and a node, you can determine the position of the node within the list, counting from the beginning or the end of the list. To determine the position of a node relative to the beginning of a list, use the [GetNodePosFromHead()](GetNodePosFromHead) function:
```c
int32 GetNodePosFromHead(const List *l, const Node *n);
```
The `l` argument is a pointer to the list in which the node is located; the `n` argument is the node to find in the list. The function scans the list looking for the node, and returns the position of the node within the list. The first node in the list has position 0. If the node cannot be located in the list, the function returns -1.

To determine the position of a node relative to the end of a list, use the [GetNodePosFromTail()](GetNodePosFromTail) function:
```c
int32 GetNodePosFromTail(const List *l, const Node *n);
```
The `l` argument is a pointer to the list in which the node is located; the `n` argument is the node to find in the list. The function scans the list looking for the node, and returns the position of the node relative to the end of the list. The last node in the list has position 0. If the node cannot be located in the list, the function returns -1.

# Counting the Number of Nodes in a List
To count the number of nodes in a list, use the [GetNodeCount()](GetNodeCount) function:
```c
uint32 GetNodeCount(const List *l);
```
The `l` argument is a pointer to the list of which you want count the nodes. The function returns the number of nodes currently in the list.

# Example
Example 3 illustrates how to traverse a list.

**Example 3:** _List traversal._
```c
void DumpList(const List *theList)
{
    Node *n;

    ScanList(theList, n, Node)
    {
        printf("Node = 0x%lx\n", n);
    }
}
```

# Primary Data Structures
The following sections describe the most important data structures that use linked lists. With the exception of the `n_Name` field in a Node structure (which you use to name a node), tasks perform all normal operations involving lists by using the function calls described in this chapter.

## The Node Structure
The `Node` data structure is the standard structure for any named node in a linked list. The `n_Name` field lets you easily locate any node in a linked list.

**Example 4:** _The Node data structure._
```c
typedef struct Node
{
    struct Node          *n_Next;        /* pointer to next node in list */
    struct Node          *n_Prev;        /* pointer to previous node in list */
    uint8                 n_SubsysType;  /* what folio manages this node */
    uint8                 n_Type;        /* what type of node for the folio */
    uint8                 n_Priority;    /* queueing priority */
    uint8                 n_Flags;       /* flags used by the system */
    int32                 n_Size;        /* total size of node including hdr */
    char                 *n_Name;        /* ptr to null terminated string or NULL */
} Node, *NodeP;
/* n_Flag bits */
/* bits 4-7 are reserved for the system */
/* bits 0-3 are available for node specific use by the system */
#define NODE_RSRV1       0x40
#define NODE_SIZELOCKED  0x20           /* The size of this item has been         

                                        /* locked down */
#define NODE_ITEMVALID  0x10            /* This is an ItemNode */
#define NODE_NAMEVALID  0x80            /* This node's namefield is valid */
```

## MinNode and NamelessNode Structures
In addition to the regular Node structure, Portfolio also defines the `MinNode` and `NamelessNode` structures. These structures can be used in place of the full Node structure when defining your own lists. These structures have much less overhead than the Node structure, so your lists use less memory.
The `NamelessNode` structure is identical to the `Node` structure, except that it doesn't have the `n_Name` field. You can use the `NamelessNode` structure in place of a Node structure for all the functions and macros explained in this chapter, except for the [FindNamedNode()](FindNamedNode) and [DumpNode()](DumpNode) functions. Since these functions use the `n_Name` field, they cannot handle the `NamelessNode`.

**Example 5:** _The NamelessNode structure._
```c
/* Node structure used when the Name is not needed */
typedef struct NamelessNode
{
    struct NamelessNode *n_Next;
    struct NamelessNode *n_Prev;
    uint8 n_SubsysType;
    uint8 n_Type;
    uint8 n_Priority;
    uint8 n_Flags;
    int32 n_Size;
} NamelessNode, *NamelessNodeP;
```
The `MinNode` structure is very small, and provides just enough information to link within lists. It can be used with most functions and macros explained in this chapter, except for [SetNodePri()](SetNodePri), [InsertNodeFromTail()](InsertNodeFromTail), [InsertNodeFromHead()](InsertNodeFromHead), [FindNamedNode()](FindNamedNode), and [DumpNode()](DumpNode). These functions use the extra fields found in the Node structure, and cannot work with the simple MinNode structure.

**Example 6:** _The MinNode structure._
```c
/* Node structure used for linking only */
typedef struct MinNode
{
    struct MinNode *n_Next;
    struct MinNode *n_Prev;
} MinNode;
```

## The List Data Structure
The List data structure is the means by which nodes are linked together.

**Example 7:** _The List data structure._
```c
typedef struct List
{
    Node l;                   /* A list is a node itself */
    ListAnchor ListAnchor;    /* Anchor point for list of nodes */
} List, *ListP;
```

## The ListAnchor Union
The ListAnchor union contains the forward and backward pointers for the first and last node of any linked list.

**Example 8:** _The ListAnchor union._
```c
typedef union ListAnchor
{
    struct             /* ptr to first node */
    {                  /* anchor for lastnode */
        Link links;
        Link *filler;        
    } head;
    struct
    {
        Link *filler;
        Link links;    /* ptr to lastnode */
    } tail;            /* anchore for firstnode */
} ListAnchor;
```

## The Link Data Structure
The Link data structure contains the forward and backward pointers for a linked list.

**Example 9:** _The Link data structure._
```c
typedef struct Link
{
    struct Link *flink;    /* forward (next) link  */
    struct Link *blink;    /* backward (prev) link */
} Link;
```

# Function Calls
The following list contains the function calls that handle linked lists. See [Kernel Folio Calls](Kernel-Folio-Calls) for more information on these calls.

## Initializing a List
The following calls initialize a list:
* [InitList()](InitList) Initializes a list.
* `INITLIST` Statically initializes a list.

## Adding Nodes to a List
The following calls handle nodes:
* [AddHead()](AddHead) Adds a node to the head of a list.
* [AddTail()](AddTail) Adds a node to the tail of a list.
* [InsertNodeAfter()](InsertNodeAfter) Inserts a node after another node already in a list.
* [InsertNodeBefore()](InsertNodeBefore) Inserts a node before another node already in a list.
* [InsertNodeFromHead()](InsertNodeFromHead) Inserts a node into a list.
* [InsertNodeFromTail()](InsertNodeFromTail) Inserts a node into a list.
* [UniversalInsertNode()](UniversalInsertNode) Inserts a node into a list.

## Changing the Priority of a List Node
The following call changes the priority of a node:
* [SetNodePri()](SetNodePri) Changes the priority of a list node.

## Removing Nodes From a List
The following calls remove nodes from a list:
* [RemHead()](RemHead) Removes the first node from a list.
* [RemNode()](RemNode) Removes a specified node from a list.
* [RemTail()](RemTail) Removes the last node from a list.

## Checking to See If a List Is Empty
The following call checks if a list is empty:
* [IsListEmpty()](IsListEmpty) Checks whether a list is empty.

## Testing Nodes and Lists
The following calls are used to test nodes and lists:
* [IsNode()](IsNode) Checks whether a node is an actual node or the tail (end-of-list) anchor.
* [IsNodeB()](IsNodeB) Tests whether the node is an actual node or the head (beginning-of-list) anchor.

## Traversing a Linked List
The following calls are used to traverse a list:
* [FirstNode()](FirstNode) Gets the first node in a list.
* [LastNode()](LastNode) Gets the last node in a list.
* [NextNode()](NextNode) Gets the next node in a list.
* [PrevNode()](PrevNode) Gets the previous node in a list.
* [ScanList()](ScanList) Walks through all the nodes in a list.
* [ScanListB()](ScanListB) Walks through all the nodes in a list backwards.

## Finding a Node by Name
The following call finds a node by name.
* [FindNamedNode()](FindNamedNode) Finds a node by specifying its name.

## Ordinal Node Position Functions
The following functions deal with nodes using their ordinal position in a list.
* [FindNodeFromHead()](FindNodeFromHead) Finds a node in a list by counting from the head of the list.
* [FindNodeFromTail()](FindNodeFromTail) Finds a node in a list by counting from the tail of the list.
* [GetNodePosFromHead()](GetNodePosFromHead) Determines the position of a node within a list, counting from the head of the list.
* [GetNodePosFromTail()](GetNodePosFromTail) Determines the position of a node within a list, counting from the tail of the list.

## Counting the Nodes in a List
* [GetNodeCount()](GetNodeCount) Counts the number of nodes in a list.
* [DumpNode()](DumpNode) Prints contents of a node to the debugging terminal.