Opens an item.
### Synopsis
```c
Item OpenItem(Item FoundItem, void *args)
```

### Description
This procedure opens an item for access.

### Arguments
* `item` The number of the item to open. To find the item number of a system item, use [FindItem()](FindItem), [FindDevice()](FindDevice), [FindFolio()](FindFolio), or [FindNamedItem()](FindNamedItem).
* `args` A pointer to an array of tag arguments. Currently, there are no system items that require tag arguments; for these and for any future items you're not sending tag arguments to, this argument must be `NULL`. If you send tag arguments (for any items in the future that use them), the tag arguments can be in any order, and the last element of the array must be the value `TAG_END`. For a list of tag arguments for each item type, see the [Portfolio Items](Portfolio-Items).

### Return Value
The procedure returns the number of the item that was opened or an error code if an error occurs.

**Note:** The item number for the opened item is not always the same as the item number returned by [FindItem()](FindItem). When accessing the opened item you should use the return from [OpenItem()](OpenItem), not the return from [FindItem()](FindItem). You can also call the [FindAndOpenItem()](FindAndOpenItem) function for to do both a search and an open operation in an atomic manner.

### Implementation
SWI implemented in kernel folio V20.

### Associated Files
[item.h](https://github.com/trapexit/3do-devkit/blob/master/include/3do/item.h)

### Notes
To close an opened item, use [CloseItem()](CloseItem).

### See Also
[CloseItem()](CloseItem), [FindItem()](FindItem)