* [AbortIO](AbortIO) Aborts an I/O operation.
* [AddHead](AddHead) Adds a node to the head of a list.
* [AddTail](AddTail) Adds a node to the tail of a list.
* [AllocMem](AllocMem) Allocate a memory block of a specific type.
* [AllocMemBlocks](AllocMemBlocks) Transfers pages of memory from the system-wide free memory pool.
* [AllocMemFromMemList](AllocMemFromMemList) Allocates memory from a private memory pool.
* [AllocMemFromMemLists](AllocMemFromMemLists) Allocates a memory block from a list of memory lists.
* [AllocMemList](AllocMemList) Creates a private memory list.
* [AllocSignal](AllocSignal) Allocates signals.
* [AvailMem](AvailMem) Gets information about available memory.
* [CallFolio](CallFolio) Invokes from the folio vector table a folio procedure that doesn't return a value.
* [CallFolioRet](CallFolioRet) Invokes from the folio vector table a folio procedure that returns a value.
* [CheckIO](CheckIO) Checks for I/O request completion.
* [CheckItem](CheckItem) Checks to see if an item exists.
* [ClearCurrentSignals](ClearCurrentSignals) Clears some received signal bits.
* [CloseItem](CloseItem) Closes a system item.
* [CloseNamedDevice](CloseNamedDevice) Closes a device previously opened with [OpenNamedDevice()](OpenNamedDevice).
* [ControlMem](ControlMem) Controls memory permissions and ownership.
* [CountBits](CountBits) Counts the number of bits set in a word.
* [CreateBufferedMsg](CreateBufferedMsg) Creates a buffered message.
* [CreateIOReq](CreateIOReq) Creates an I/O request.
* [CreateItem](CreateItem) Creates an item.
* [CreateMemDebug](CreateMemDebug) Initializes memory debugging package.
* [CreateMsg](CreateMsg) Creates a standard message.
* [CreateMsgPort](CreateMsgPort) Creates a message port.
* [CreateSemaphore](CreateSemaphore) Creates a semaphore.
* [CreateSmallMsg](CreateSmallMsg) Creates a small message.
* [CreateThread](CreateThread) Creates a thread.
* [CreateUniqueMsgPort](CreateUniqueMsgPort) Creates a message port with a unique name.
* [CreateUniqueSemaphore](CreateUniqueSemaphore) Creates a semaphore with a unique name.
* [DeleteIOReq](DeleteIOReq) Deletes an I/O request.
* [DeleteItem](DeleteItem) Deletes an item.
* [DeleteMemDebug](DeleteMemDebug) Releases memory debugging resources.
* [DeleteMsg](DeleteMsg) Deletes a message.
* [DeleteMsgPort](DeleteMsgPort) Deletes a message port.
* [DeleteSemaphore](DeleteSemaphore) Deletes a semaphore.
* [DeleteThread](DeleteThread) Deletes a thread.
* [DoIO](DoIO) Performs synchronous I/O.
* [DumpMemDebug](DumpMemDebug) Dumps memory allocation debugging information.
* [DumpNode](DumpNode) Prints contents of a node.
* [DumpTagList](DumpTagList) Prints contents of a tag list.
* [exit](exit) Exits from a task or thread.
* [ffs](ffs) Finds the first set bit.
* [FindAndOpenDevice](FindAndOpenDevice) Finds a device by name and opens it.
* [FindAndOpenFolio](FindAndOpenFolio) Finds a folio by name and opens it.
* [FindAndOpenItem](FindAndOpenItem) Finds an item by type and tags and opens it.
* [FindAndOpenNamedItem](FindAndOpenNamedItem) Finds an item by name and opens it.
* [FindDevice](FindDevice) Finds a device by name.
* [FindFolio](FindFolio) Finds a folio by name.
* [FindItem](FindItem) Finds an item by type and tags.
* [FindLSB](FindLSB) Finds the least-significant bit.
* [FindMSB](FindMSB) Finds the highest-numbered bit.
* [FindMsgPort](FindMsgPort) Finds a message port by name.
* [FindNamedItem](FindNamedItem) Finds an item by name.
* [FindNamedNode](FindNamedNode) Finds a node by name.
* [FindNodeFromHead](FindNodeFromHead) Returns a pointer to a node appearing at a given ordinal position from the head of the list.
* [FindNodeFromTail](FindNodeFromTail) Returns a pointer to a node appearing at a given ordinal position from the tail of the list.
* [FindSemaphore](FindSemaphore) Finds a semaphore by name.
* [FindTagArg](FindTagArg) Looks through a tag list for a specific tag.
* [FindTask](FindTask) Finds a task by name.
* [FindVersionedItem](FindVersionedItem) Finds an item by name and version.
* [FirstNode](FirstNode) Gets the first node in a list.
* [free](free) Frees memory from [malloc()](malloc).
* [FreeMem](FreeMem) Frees memory from [AllocMem()](AllocMem).
* [FreeMemList](FreeMemList) Frees a memory list.
* [FreeMemToMemList](FreeMemToMemList) Frees a private block of memory.
* [FreeMemToMemLists](FreeMemToMemLists) Returns memory to the free pool.
* [FreeSignal](FreeSignal) Frees signals.
* [GetBankBits](GetBankBits) Finds out which VRAM bank contains a memory location.
* [GetCurrentSignals](GetCurrentSignals) Gets the currently received signal bits.
* [GetFolioFunc](GetFolioFunc) Returns a pointer to a folio function.
* [GetMemAllocAlignment](GetMemAllocAlignment) Gets the memory-allocation alignment size
* [GetMemTrackSize](GetMemTrackSize) Get the size of a block of memory allocated with MEMTYPE_TRACKSIZE.
* [GetMemType](GetMemType) Gets the type of the specified memory.
* [GetMsg](GetMsg) Gets a message from a message port.
* [GetNodeCount](GetNodeCount) Counts the number of nodes in a list.
* [GetNodePosFromHead](GetNodePosFromHead) Gets the ordinal position of a node within a list, counting from the head of the list.
* [GetNodePosFromTail](GetNodePosFromTail) Gets the ordinal position of a node within a list, counting from the tail of the list.
* [GetPageSize](GetPageSize) Gets the number of bytes in a memory page.
* [GetSysErr](GetSysErr) Gets the error string for an error.
* [GetTagArg](GetTagArg) Finds a TagArg in list and returns its ta_Arg field.
* [GetTaskSignals](GetTaskSignals) Gets the currently received signal bits.
* [GetThisMsg](GetThisMsg) Gets a specific message.
* [InitList](InitList) Initializes a list.
* [InsertNodeAfter](InsertNodeAfter) Inserts a node into a list after another node already in the list.
* [InsertNodeBefore](InsertNodeBefore) Inserts a node into a list before another node already in the list.
* [InsertNodeFromHead](InsertNodeFromHead) Inserts a node into a list.
* [InsertNodeFromTail](InsertNodeFromTail) Inserts a node into a list.
* [IsEmptyList](IsEmptyList) Checks whether a list is empty.
* [IsItemOpened](IsItemOpened) Determines whether a task or thread has opened a given item.
* [IsListEmpty](IsListEmpty) Checks whether a list is empty.
* [IsMemReadable](IsMemReadable) Determines whether a region of memory is fully readable by the current task.
* [IsMemWritable](IsMemWritable) Determines whether a region of memory is fully writable by the current task.
* [IsNode](IsNode) Checks that a node pointer is not the head list anchor.
* [IsNodeB](IsNodeB) Checks that a node pointer is not the tail list anchor.
* [LastNode](LastNode) Gets the last node in a list.
* [LockItem](LockItem) Locks an item.
* [LockSemaphore](LockSemaphore) Locks a semaphore.
* [LookupItem](LookupItem) Gets a pointer to an item.
* [malloc](malloc) Allocates memory.
* [MkNodeID](MkNodeID) Creates an item type value
* [NextNode](NextNode) Gets the next node in a list.
* [NextTagArg](NextTagArg) Finds the next TagArg in a tag list.
* [OpenItem](OpenItem) Opens an item.
* [OpenNamedDevice](OpenNamedDevice) Opens a named device.
* [PrevNode](PrevNode) Gets the previous node in a list.
* [PrintError](PrintError) Prints the error string for an error
* [PrintfSysErr](PrintfSysErr) Prints the error string for an error.
* [ReadHardwareRandomNumber](ReadHardwareRandomNumber) Gets a 32-bit random number.
* [RemHead](RemHead) Removes the first node from a list.
* [RemNode](RemNode) Removes a node from a list.
* [RemTail](RemTail) Removes the last node from a list.
* [ReplyMsg](ReplyMsg) Sends a reply to a message.
* [ReplySmallMsg](ReplySmallMsg) Sends a reply to a small message.
* [SampleSystemTime](SampleSystemTime) Samples the system time with very low overhead.
* [SampleSystemTimeTV](SampleSystemTimeTV) Samples the system time with very low overhead.
* [SanityCheckMemDebug](SanityCheckMemDebug) Checks all current memory allocations to make sure all of the allocation cookies are intact
* [ScanList](ScanList) Walks through all the nodes in a list.
* [ScanListB](ScanListB) Walks through all the nodes in a list backwards.
* [ScavengeMem](ScavengeMem) Returns task's free memory pages to the system memory pool.
* [SendIO](SendIO) Requests asynchronous I/O.
* [SendMsg](SendMsg) Sends a message.
* [SendSignal](SendSignal) Sends a signal to another task.
* [SendSmallMsg](SendSmallMsg) Sends a small message.
* [SetItemOwner](SetItemOwner) Changes the owner of an item.
* [SetItemPri](SetItemPri) Changes the priority of an item.
* [SetNodePri](SetNodePri) Changes the priority of a list node.
* [UniversalInsertNode](UniversalInsertNode) Inserts a node into a list.
* [UnlockItem](UnlockItem) Unlocks a locked item.
* [UnlockSemaphore](UnlockSemaphore) Unlocks a semaphore.
* [WaitIO](WaitIO) Waits for an I/O request to complete.
* [WaitPort](WaitPort) Waits for a message to arrive.
* [WaitSignal](WaitSignal) Waits until a signal is received.
* [Yield](Yield) Give up the CPU to a task of equal priority.