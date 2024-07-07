# About Items
Items are system-maintained handles for shared resources. Each item contains a globally unique identification number and a pointer to the resource. Items can refer to any one of many different system components such as data structures, I/O devices, folios, tasks, and so on. You need to understand and use the item function calls in order to use these various system components.

The procedure for working with an item is the same, regardless of the item type. The procedure is as follows:
* Define the necessary parameters (tag arguments) for the item you want.
* Create or open the item using the tag arguments.
* Use the item.
* Delete or close the item when you're finished with it.

Portfolio provides a set of kernel calls that manage items while they're in use. These calls allow a task to check for the existence of an item, find the item number of a named object, get a pointer to an item, lock and unlock an item, and change the item's priority and owner.

To create items for you application, you need to include the following header files:
* [kernelnodes.h](https://github.com/trapexit/3do-devkit/tree/master/include/3do/kernelnodes.h)
* [nodes.h](https://github.com/trapexit/3do-devkit/tree/master/include/3do/nodes.h)
* [folio.h](https://github.com/trapexit/3do-devkit/tree/master/include/3do/folio.h)
* [item.h](https://github.com/trapexit/3do-devkit/tree/master/include/3do/item.h)
* [types.h](https://github.com/trapexit/3do-devkit/tree/master/include/3do/types.h)

These header files declare structures, types, parameters, routine definitions, and other definitions needed for items. You also need the include file for some items that are associated with that folio. For example, to create an item used by the [Audio folio](Music-and-Audio], you'll have to include the [audio.h](https://github.com/trapexit/3do-devkit/tree/master/include/3do/audio.h) file.

The kernel creates and keeps track of items in system memory. When the kernel creates an item, it creates a node for that item using the `ItemNode` data structure:
```c
typedef struct ItemNode
{
    struct ItemNode *n_Next; /* pointer to next itemnode in list */
    struct ItemNode *n_Prev; /* pointer to previous itemnode in list */
    uint8 n_SubsysType;      /* what folio manages this node */
    uint8 n_Type;            /* what type of node for the folio */
    uint8 n_Priority;        /* queueing priority */
    uint8 n_Flags;           /* misc flags, see below */
    int32 n_Size;            /* total size of node including hdr */
    char *n_Name;            /* ptr to null terminated string or NULL*/
    uint8 n_Version;         /* version of of this itemnode */
    uint8 n_Revision;        /* revision of this itemnode */
    uint8 n_FolioFlags;      /* flags for this item's folio */
    uint8 n_ItemFlags;       /* additional system item flags */
    Item  n_Item;            /* ItemNumber for this data structure */
    Item  n_Owner;           /* creator, present owner, disposer */
    void *n_ReservedP;       /* Reserved pointer */
} ItemNode, *ItemNodeP;
```

The fields in this data structure define the status of the item and give information about the item. User tasks can't change their values, but they can look at them for information such as the version and revision numbers of an item (useful for items such as folios or devices). [LookupItem()](LookupItem), described later, returns a pointer to the `ItemNode` structure for a specific item.

## Creating or Opening an Item
To use most items such as message ports and semaphores, a task must first create them. The system, however, supplies some items premade on disk: folios, devices, and drivers. To use a folio or a device, a task opens it instead of creating it from scratch.

The difference between item creation and item opening is important: a created item is owned by the creating task, which can delete the item at any time. A created item is automatically deleted if the owning task quits without deleting it. On the other hand, an opened item is owned by the original creator and is shared among tasks. When a task opens the item, the item is loaded into memory and the kernel registers the opening task as a user. When another task opens the same item, the kernel registers that task as well.

# Creating an Item
To create an item, use the [CreateItem()](CreateItem) function call:
```c
Item CreateItem(int32 ct, const TagArg *p)
```
The `ct` argument specifies the type of folio in which the item is used and, the type of item within that folio. This value must always be present-it defines the item type. To generate this value, use the [MkNodeID()](MkNodeID) macro, which accepts the folio type and folio item values, and then returns the proper value for [CreateItem()](CreateItem).
The `p` argument is a pointer to additional arguments that define the characteristics of the item. These arguments, known as tag arguments, are specific to each item type, and are discussed later in the chapter.

[CreateItem()](CreateItem) returns the item number of the newly created item or an error code (a negative value) if an error occurs.

## Specifying the Item Type
To come up with the item type value for [CreateItem()](CreateItem), use [MkNodeID()](MkNodeID):
```c
int32 MkNodeID(Int32 folioNum, Int32 itemTypeNum)
```
The macro accepts two values: `folioNum`, which specifies the number of the folio responsible for the item, and `itemTypeNum`, which specifies the item type for the item being created. This item type number is folio-specific. Both values are set by constants defined within the header file for the appropriate folio. For example, [audio.h](https://github.com/trapexit/3do-devkit/tree/master/include/3do/audio.h) defines `AUDIONODE` as the constant that specifies the [Audio folio](Music-and-Audio], and lists audio folio item constants such as `AUDIO_TEMPLATE_NODE`. The Portfolio I/O Model lists the constants for all the folio types and folio items used for each folio. To use those constants, you must be sure to include the `.h` file of the proper folio. The constants for kernel items, such as message ports or tasks, are in the [kernelnodes.h](https://github.com/trapexit/3do-devkit/tree/master/include/3do/kernelnodes.h) file.
User tasks can't create the following items: `drivers`, `devices`, `firqs`, and `timers`. These items can only be created by privileged tasks.

## Tag Arguments
The values of the tag arguments determine the values of the fields in an item's `ItemNode` structure. [CreateItem()](CreateItem) creates an [ItemNode](ItemNode) structure for a new item. The call reads the values of the tag arguments, interprets them, and writes the corresponding values in the `ItemNode` fields.

All item types use a standard set of tag arguments defined in [item.h](https://github.com/trapexit/3do-devkit/tree/master/include/3do/item.h). Many items also use additional tag arguments to specify properties that are unique to those item types.

To define values for an item's associated tag arguments, you must first declare an array of type `TagArg`, which is defined in [types.h](https://github.com/trapexit/3do-devkit/tree/master/include/3do/types.h) as follows:

**Example 1:** _Defining values for an item's associated tag argument._
```c
typedef struct TagArg
{
    uint32  ta_Tag;
    TagData ta_Arg;
} TagArg, *TagArgP;
```
The first field, `ta_Tag`, is a value that specifies the type of tag argument. The second field, `ta_Arg`, is a 32-bit value that contains the actual argument.

The standard tag argument types for all items are defined in [item.h](https://github.com/trapexit/3do-devkit/tree/master/include/3do/item.h). They include:
* `TAG_ITEM_PRI` sets the priority of an item.
* `TAG_ITEM_NAME` sets the name of an item.
* `TAG_ITEM_VERSION` sets the version number of an item.
* `TAG_ITEM_REVISION` sets the revision number of an item.
* `TAG_ITEM_UNIQUE_NAME` specifies the item must be uniquely named within its type.
* `TAG_ITEM_END` or `TAG_END` ends a list of tag arguments.

The value for each of these arguments is precisely the same as the value for corresponding fields in `ItemNode`. When an item is created, these values are simply written into the appropriate `ItemNode` fields.

You'll find custom tag arguments used for each item type in [Portfolio Items](Portfolio-Items).

When you provide tag arguments for an item, some of the arguments for that item, are required and some are optional. You must provide values for required tag arguments. You must also provide specific values for optional tag arguments, because any values that you do not provide are filled in with default values by the operating system when it creates the item. Defaults aren't guaranteed to be 0, so you must provide the value of 0 if that's what you want set for a tag argument.

If an entire array of tag arguments is optional and you want to use the system default values for all the arguments, then you do not need to declare the `TagArg` array in your application. Instead, pass `NULL` as the pointer to the tag arguments argument. When you create a tag arguments array, its general format is:

**Example 2:** _Tag arguments array._
```c
TagArg TagArrayName[] =
{
    command tag,    value assigned,
    ...             ...
    TAG_END,        0
};
```
`TagArrayName` is the name of the array for the tag argument values; command tag is the name of the tag argument, and value assigned is the value assigned to that tag argument. The last tag argument in an array is always called TAG_END, and must be set to 0. This signals the end of the tag argument list.

## VarArgs Tag Arguments
Most functions in Portfolio that accept tag arguments have a split personality. The standard version of a function has a parameter of type `const TagArg *`. A varargs version of a function, which is denoted with the `VA` suffix, [CreateItemVA()](CreateItemVA) for example. The varargs functions offer a much more convenient way to provide the system with tag arguments.

When you use the varargs versions of a function, you do not need to create arrays of `TagArg` structures to pass to the function. Instead, you can construct a tag list on the stack directly within the function call. Example 3 shows a standard call with `TagArg` structures:

**Example 3:** _A standard function call with TagArg structures._
```c
{
    TagArg tags[3];

    tags[0].ta_Tag = CREATEMSG_TAG_REPLYPORT;
    tags[0].ta_Arg = (void*)replyPort;
    tags[1].ta_Tag = CREATEMSG_TAG_MSG_IS_SMALL;
    tags[1].ta_Arg = 0;
    tags[2].ta_Tag = TAG_END;

    item = CreateItem(MKNODEID(KERNELNODE, MESSAGENODE), tags);
}
```
Instead of this cumbersome and error prone array, you can build the tag list on the stack using the [CreateItemVA()](CreateItemVA) function as shown in Example 4:

**Example 4:** _Using VarArgs to provide tag arguments._
```c
{
    item = CreateItemVA(MKNODEID(KERNELNODE, MESSAGENODE),
                        CREATEMSG_TAG_REPLYPORT,    replyPort,
                        CREATEMSG_TAG_MSG_IS_SMALL, 0,
                        TAG_END);
}
```
As you can see, this method of providing tag arguments is much easier to read and maintain. There is no casting needed, no array to maintain, and so on.

## The Item Number
Once an item is created, the call that creates it returns a positive 32-bit number, which is the unique item number for the new item. A task uses this number whenever it needs to refer to the item in later calls-this item number is important, and should be stashed away in a handy variable. If an error occurs, a negative number is returned.

## The Easy Way Out
Now that you've seen the details of creating items using [CreateItem()](CreateItem), you should know that most folios provide higher-level convenience calls that do the same thing for commonly used items in a folio, which makes programming much easier. The convenience calls usually take arguments that define the characteristics of the item, translate arguments into the appropriate tag arguments, and then call a lower-level item creation call to create the item. Some of those calls include:
* [CreateIOReq()](CreateIOReq) creates an IOReq.
* [CreateScreenGroup()](CreateScreenGroup) creates a screen group.
* [CreateMsgPort()](CreateMsgPort) creates a message port.
* [CreateMsg()](CreateMsg) creates a message.
* [CreateSemaphore()](CreateSemaphore) creates a semaphore.
* [CreateThread()](CreateThread) creates a thread.

Generally, use a convenience call whenever one is available for the type of item you want to create.





























































































