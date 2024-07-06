# About Memory
This section explains the fundamentals of memory and memory usage for 3DO software.

## Types of Memory
Current 3DO systems include three types of memory: dynamic random access memory (`DRAM`), video random access memory (`VRAM`), and nonvolatile random access memory (`NVRAM`). Future systems may include additional types of memory.

### DRAM
Dynamic random access memory (DRAM) is generic memory for operations that don't involve special interactions with 3DO hardware, such as the SPORT bus transfers. Current 3DO systems include 2 MB of `DRAM`, which can be expanded to either 15 MB (in systems with 1 MB of VRAM) or 14 MB (in systems with 2 MB of VRAM). Future systems may have larger memory capacities.

### VRAM
Not all memory is created equal. `VRAM` is one kind of special purpose memory, that is, memory primarily or exclusively used with particular parts of the 3DO hardware (in this case, the `SPORT` bus). Video random access memory (`VRAM`) is RAM for video and graphics operations that involve the `SPORT` bus. (For information about the `SPORT` bus, see the [Understanding the Cel Engine and SPORT](Understanding-the-Cel-Engine-and-SPORT)) Because `VRAM` is connected to the standard memory bus as well as the `SPORT` bus, you can also use it for generic operations.

Current systems include 1 MB of VRAM, which can be expanded to 2 MB. Future systems may have larger memory capacities.

In systems with 2 MB of `VRAM`, `VRAM `is divided into two 1 MB banks. The `SPORT` bus can only transfer data between locations in the same bank, never between banks. When blocks of `VRAM` are allocated, each block must come from the same bank.

**Note:** Future 3DO systems may have other kinds of special purpose memory, including memory for direct memory access (`DMA`), for the cel engine, for audio, and for the digital signal processor (`DSP`). See [#Allocating-Memory] for information about when to specify these future memory types in current software.

### NVRAM
Every 3DO system includes at least 32 KB of nonvolatile random access memory (`NVRAM`) that can preserve information when the system is turned off or rebooted. Applications can use `NVRAM` to store small amounts of information, such as application configuration information, user preferences, and high scores for games.

Unlike other types of memory, access to `NVRAM` is through the Portfolio file system, where it is treated as a separate volume. For more information about NVRAM, see [The Filesystem and the File Folio](The-Filesystem-and-the-File-Folio).

## Organization of Memory
The following sections explain how memory is arranged (in fixed-size units known as `pages`), how it is divided up when allocated (into contiguous arrays of bytes known as `blocks`), how the kernel keeps track of memory available for allocation (in special lists known as `free memory lists`), and where allocated memory comes from (from lists of free memory lists known as `free memory pools`).

### Memory Pages
In 3DO system the hardware divides memory into `pages`. Currently, the number of `pages` in the system, also called `system pages`, is fixed (64 pages of `DRAM` and 64 pages of `VRAM`); the size of each page depends on the amount of each type of memory in the system. For example, in current systems with 2 MB of `DRAM` and 1 MB of `VRAM`, `DRAM` pages are 32 KB (2 MB divided by 64) and `VRAM` pages are 16K (1 MB divided by 64). In a loaded system with 14 MB of `DRAM`, 2 MB of `VRAM`, and cruise control, `DRAM` pages are 256 KB and `VRAM` pages are 32 KB.

Each page of memory has an owner. Although any task can read any memory location in `RAM`, only the task that owns a page (or a task that the owner designates) can write to the page. How tasks become owners of memory is explained in [#How-Memory-Allocation-Works]. How tasks can transfer ownership of memory to other tasks is explained in the section [Transferring Memory to Other Tasks](#Transferring-Memory-to-Other-Tasks).

When a task needs memory, it allocates a block of memory from the memory pages it owns. It specifies the size of the block in a call to a memory allocation function. The bytes in a memory block are always contiguous, even when the block crosses page boundaries.

### VRAM Memory Pages
As described in the previous section, `VRAM` is divided by the hardware into 64 pages. These pages are part of the memory protection scheme. `VRAM` has a secondary page size imposed by the `SPORT` hardware, and is used for graphics operations. This secondary page size is currently fixed at 2K. `SPORT` operation can only be performed in increments of 2K with blocks aligned on a 2K boundary.
For the remainder of this chapter, unless otherwise indicated, the term `pages` refers to the memory protection pages, and not to the `SPORT` hardware pages.

### Free Memory Lists
The kernel uses linked lists to keep track of memory that is available for allocation. These lists, known as free memory lists, contain entries for all currently free blocks.

Most tasks let the kernel take care of memory allocation and free memory lists. However, tasks that need additional control over memory allocation can create their own memory lists and allocate memory to themselves from those lists.

### Free Memory Pools
The kernel keeps a list of free memory lists for each owner of memory. For example, it creates a list containing two free memory lists, one for `DRAM` and one for `VRAM`, for each new task that is created. This list of memory lists-which contains all the unused memory that a task owns -is the task's free memory pool. When a task allocates memory, it must allocate it from its own free memory pool.

**Note:** Threads share the free memory lists with their parent and sibling threads. Access to these lists is controlled by a semaphore.

In addition to the free memory pools for tasks, there is a `system-wide free memory pool` that contains the unused memory that the kernel owns. The next section explains how memory is transferred from the `system-wide free memory pool` to the free memory pools for specific tasks.

## How Memory Allocation Works
The following sections take you step-by-step through the process of memory allocation and illustrates what happens to memory pools, lists, and blocks at each step.

### The Beginning: The System-Wide Free Memory Pool
In the beginning, after the system is started and before any user tasks are launched, there is a `system-wide free memory pool` with `DRAM` and `VRAM`. Figure 1 shows this memory pool.

![image](https://github.com/XProger/3do-docs/assets/796763/8e5e9a39-b2f6-41f5-9cc2-50515343a189)

**Figure 1:** _System-wide free memory pool on bootup._

Figure 1 illustrates that the system software allocates a number of pages for itself (currently 19 pages of `DRAM` and 1 page of `VRAM` for a system with 2 MB `DRAM` and 1 MB `VRAM`). On current 3DO systems with 2 MB of `DRAM` and 1 MB of `VRAM`, this leaves at least 1440 KB of DRAM and 1008 KB of `VRAM` for applications. In certain cases, the operating system can free additional memory for applications.

### A Task Gets a Free Memory Pool
Next, the first user task is launched. The kernel creates a `free memory pool` for each new task. The pool consists of two `free memory lists`: one for `DRAM` and one for `VRAM`. The kernel then gives the task the memory it needs to get started (the amount needed for the task's code, global variables, and stack) by transferring the necessary pages of `DRAM` and `VRAM` from the `system-wide free memory pool` to the task's pool, thereby making the task the owner of the memory. Figure 2 shows the result.

**Note:** A task's `VRAM` pool is usually empty when the task first starts up.

![image](https://github.com/XProger/3do-docs/assets/796763/2d117a57-7b9e-45d6-a62a-01ddbbcb25c5)

**Figure 2:** _A task receives necessary memory for its own free memory pool._

When memory moves from one `free memory pool` to another, only full pages of memory are moved. All the memory in a page belongs to the same owner, so a page is the smallest amount of memory that can be transferred from one owner to another.

### The Task Allocates Its First Memory Block
The new task allocates its first memory block, a block of `VRAM` for its frame buffer. Figure 3 shows this VRAM allocation.

![image](https://github.com/XProger/3do-docs/assets/796763/704f6bdb-d780-4d3f-914e-9fce1df679c7)

**Figure 3:** _A task allocates a block of VRAM for its frame buffer._

### The Task Allocates More Blocks
The task allocates several blocks of `DRAM`, as shown in Figure 4.

![image](https://github.com/XProger/3do-docs/assets/796763/f53ab26b-ce45-42a1-bdbe-28af543e2e68)

**Figure 4:** _A task allocates blocks of DRAM._

### The Task Frees Memory
When the task finishes with a particular block of memory, it returns the block to its `free memory pool`, as shown in Figure 5. The kernel automatically coalesces any free blocks in an adjacent `free memory list`. To make it easy to find adjacent blocks, the kernel sorts memory lists by memory address; adjacent blocks are thus next to each other in a list.

![image](https://github.com/XProger/3do-docs/assets/796763/0843647b-7265-4a1d-84bf-ae00538cfff5)

**Figure 5:** _A task frees a block of memory._

### The Task Needs More Memory
When the amount of memory a task requests in an allocation is more than the amount of contiguous `DRAM` remaining in the task's `free memory pool`, the kernel transfers pages from the system free pool to the task, thereby replenishing the task's pool.

![image](https://github.com/XProger/3do-docs/assets/796763/58cd7626-486d-4e4a-af26-a09b54592157)

**Figure 6:** _The kernel transfers pages of DRAM to satisfy a memory request._

### Another Task Gets a Free Memory Pool
A second task is now launched. Like all new tasks, it gets its own free memory pool as shown in Figure 7.

![image](https://github.com/XProger/3do-docs/assets/796763/45b763dc-65a6-45ad-a460-dd62ea4232bf)

**Figure 7:** _A second task receives its own free memory pool._

### The System-Wide Free Memory Pool Is Drained
The two tasks keep allocating memory blocks from their free memory pools, and the kernel continues to replenish the task pools from the `system-wide free memory pool` when necessary. Finally, the `system-wide free memory pool` gets low on memory, as shown in Figure 8.

![image](https://github.com/XProger/3do-docs/assets/796763/8488221d-17a4-4a0e-a5c9-270c5018d29d)

**Figure 8:** _The system wide free memory pool runs low on memory._

### Tasks Reclaim Memory and Return It to the Kernel
When the tasks try to allocate more memory, the system calls [ScavengeMem()](ScavengeMem) on the tasks behalf, as shown Figure 9.

[ScavengeMem()](ScavengeMem()) returns any completely unused pages of memory in a task's free memory pool to the `system-wide free memory pool`, thereby making the pages available to other tasks.

![image](https://github.com/XProger/3do-docs/assets/796763/69dac8c9-8911-48cf-8d55-1d901fdcb552)

**Figure 9:** _Tasks scavenge memory in response to the kernel's signal._

## Guidelines for Using Memory
Remember the following guidelines when using memory:
* For each memory allocation function, there is a corresponding function to free the memory that was allocated and return it to the `free memory list` it came from. You must use this corresponding function to free memory. Table 1 lists the corresponding functions:
**Table 1:** _Corresponding memory allocation and memory freeing calls._

Allocate Function | Corresponding Free Function
--- | ---
[AllocMem()](AllocMem) | [FreeMem()](FreeMem)
[malloc()](malloc) | [free()](free)
[AllocMemList()](AllocMemList) | [FreeMemList()](FreeMemList)
[AllocMemFromMemList()](AllocMemFromMemList) | [FreeMemToMemList()](FreeMemToMemList)
[AllocMemFromMemLists()](AllocMemFromMemLists) | [FreeMemToMemLists()](FreeMemToMemLists)
[AllocMemBlocks()](AllocMemBlocks) | [ControlMem()](ControlMem)
* Use 32-bit addressing for all memory. Future 3DO systems may have enough memory to need it.
* Don't tamper with the system structures (such as free memory lists) that control memory allocation, ownership, and write access. The ways these work are subject to change in future versions of Portfolio.
* Although tasks can write to each other's memory, tasks should normally use intertask communication to share information. Intertask communications are described in [Communicating Among Tasks](Communicating-Among-Tasks).
* Certain regions of the address space must not be accessed. Memory references must be restricted to addresses that have valid `RAM`. In addition, the lower page of `RAM` should never be accessed by applications.
* Use `memdebug` to identify problems with your memory usage. See [Debugging Memory Usage](#Debugging-Memory-Usage) for more information.

# Allocating Memory
The following sections explain the easy way to allocate memory: by asking the kernel to do it. To learn how tasks can allocate their own memory from private memory lists, see [Using Private Memory Lists](Using-Private-Memory-Lists).

## Allocating a Memory Block
The normal way to allocate memory is with the [AllocMem()](AllocMem) macro:
```c
void *AllocMem(int32 s, uint32 t)
```
The `s` argument specifies the size of the memory block to allocate, in bytes. The `t` argument contains memory allocation flags that specify the type of memory to allocate. You can include optional flags in the `t` argument that specify other characteristics of the block. The macro returns a pointer to the allocated block or `NULL` if the block couldn't be allocated.

## Memory Block Flags
In the t argument, you must include one of the following flags to specify the type of memory to allocate:
* `MEMTYPE_ANY` Allocates any memory that is available.
* `MEMTYPE_VRAM` Allocates only video random-access memory (`VRAM`).
* `MEMTYPE_DRAM` Allocates only dynamic random-access memory (`DRAM`).

If a block of VRAM must come from a specific `VRAM` bank, you must include the following flag to specify that bank:
* `MEMTYPE_BANKSELECT` Allocates VRAM from a specific VRAM bank.

You must also include one of the following two VRAM bank selection flags:
* `MEMTYPE_BANK1` Allocates only memory from VRAM bank 1.
* `MEMTYPE_BANK2` Allocates only memory from VRAM bank 2.

The following flags are for compatibility with future hardware. You can set them in addition to the preceding flags.
* `MEMTYPE_DMA` Allocates only the memory that is accessible via direct memory access (`DMA`). Currently, all memory is accessible via `DMA`, but this may not be true in future hardware. Include this flag if you know the memory must be accessible via DMA.
* `MEMTYPE_CEL` Allocates memory that is accessible only to the cel engine. Currently, all memory is accessible to the cel engine, but this may not be true in future hardware. Include this flag if you know the memory will be used for graphics.
* `MEMTYPE_AUDIO` Allocates only memory that is used only for audio data (such as digitized sound). Currently, all memory can be used for audio, but this may not be true in future hardware. Include this flag if you know the memory will be used for audio data.
* `MEMTYPE_DSP` Allocates only memory that is accessible to the digital signal processor (`DSP`). Currently, all memory is accessible to the `DSP`, but this may not be true in future hardware. Include this flag if you know the memory must be accessible to the `DSP`.

You can use the following optional flags to specify alignment (where the block is in relation to page boundaries), fill (the initial value of all memory locations in the block), and other allocation characteristics:
* `MEMTYPE_FILL` Sets every byte in the memory block to the value of the lower-8 bits of the flags. If this flag is not set, the previous contents of the memory block are not changed. Using this flag is slower than not using it, so don't set this flag if you plan to initialize memory with your own data.
* `MEMTYPE_INPAGE` Allocates a memory block that does not cross page boundaries.
* `MEMTYPE_SYSTEMPAGESIZE` Allocates a memory block that starts on a memory protection page boundary as opposed to a `SPORT` page boundary.
* `MEMTYPE_STARTPAGE` Allocates a memory block that starts on a page boundary. When allocating `VRAM`, this flag tells the system to allocate memory at the start of a `SPORT` page (2 KB boundaries) as opposed to a memory protection page. To always use the memory protection page size, you must also set the `MEMTYPE_SYSTEMPAGESIZE` flag.
* `MEMTYPE_MYPOOL` Allocates a memory block from memory that is already in your task's `free memory pool`. This means that if there is not sufficient memory in the task's pool, the kernel will not allocate additional memory from the `system-wide free memory pool`.
* `MEMTYPE_FROMTOP` Causes the allocation to come from the top of the task's free pool instead of from the bottom.

If there is insufficient memory in a task's `free memory pool` to allocate the requested memory, the kernel automatically transfers the necessary pages of additional memory from the `system-wide free memory pool` to the task's `free memory pool`. The only exceptions are when there is not enough memory in both pools together to satisfy the request, or when the `MEMTYPE_MYPOOL` memory flag-which specifies that the memory block must be allocated only from the task's current `free memory pool` is set.

## Freeing a Memory Block
To free a memory block allocated with [AllocMem()](AllocMem), use [FreeMem()](FreeMem):
```c
void FreeMem(void *p, int32 size)
```
The `p` argument points to the memory block to free. The `size` argument specifies the size of the block to free, in bytes. The size you specify must always be the same as the size specified when you allocated the block.

## Allocating Memory in Programs Ported From Other Platforms
If you're porting a program from another platform that uses the [malloc()](malloc) function from the standard C library to allocate memory, you can continue to use [malloc()](malloc):
```c
void *malloc(int32 size)
```
The `size` argument specifies the size of block to allocate, in bytes. It returns a pointer to the block that was allocated, or `NULL` if the memory couldn't be allocated.

Because [malloc()](malloc) does not accept memory allocation flags, you cannot use it to specify a particular kind of memory or any other memory characteristics. If you are writing programs specifically for 3DO systems, you should use [AllocMem()](AllocMem) in place of [malloc()](malloc).

You must only use [free()](free) to free memory that you've allocated with [malloc()](malloc). Each memory allocation function has a corresponding deallocation function; if you use a different memory allocation function, you must use its corresponding deallocation function.

## Freeing Memory in Programs Ported From Other Platforms
To free a memory block you have allocated with [malloc()](malloc), use [free()](free):
```c
void free(void *p)
```
The `p` argument points to the memory block to free. The entire block is freed automatically; unlike [FreeMem()](FreeMem), you do not need to specify the amount of memory to free.

# Getting Information About Memory
The following sections explain how to find out how much memory is available, how to find out the type of memory you have, how to get the size of a memory page, and how to find out which `VRAM` bank (if any) contains a memory location.

## Finding Out How Much Memory Is Available
You can find out how much memory is available by calling [AvailMem()](AvailMem):
```c
void AvailMem(MemInfo *minfo, uint32 memflags)
```
The `memflags` argument specifies the type of memory you want to find out about. If you want to find out how much of all types of memory is available, use `MEMTYPE_ANY` as the value of the flags argument. To find out how much `DRAM` is available, use `MEMTYPE_DRAM`; for `VRAM`, use `MEMTYPE_VRAM`. You can also use the flag `MEMTYPE_BANKSELECT` together with either `MEMTYPE_BANK1` or `MEMTYPE_BANK2` to get information about a specific `VRAM` bank. Other flags you can include are `MEMTYPE_DMA`, `MEMTYPE_CEL`, `MEMTYPE_AUDIO`, and `MEMTYPE_DSP`. For complete descriptions of these flags, see [Allocating Memory](#Allocating-Memory).

**Note:** When you call [AvailMem()](AvailMem), you can only request information about one memory type. Attempting to find out about more than one memory type can produce unexpected results.

The information about available memory is returned in a MemInfo structure pointed to by the minfo argument:
```c
typedef struct MemInfo
{ 
    uint32 minfo_SysFree;
    uint32 minfo_SysLargest;
    uint32 minfo_TaskFree;
    uint32 minfo_TaskLargest;
} MemInfo;
```
This structure contains the following information:
* `minfo_SysFree` The amount of memory, in bytes, of the specified memory type in the `system-wide free memory pool`. The pool contains only full pages of memory.
* `minfo_SysLargest` The size, in bytes, of the largest series of contiguous pages of the specified memory type in the `system-wide free memory pool`.
* `minfo_TaskFree` The amount of memory, in bytes, of the specified type in the task's `free memory pool`.
* `minfo_TaskLargest` The size, in bytes, of the largest contiguous block of the specified memory type that can be allocated from the task's `free memory pool`.

**Warning:** Do not depend on these numbers, as they may change if other tasks on the system allocate memory at the same time you are calling [AvailMem()](AvailMem).

## Getting the Memory Type of a Memory Location
You can find out the memory type of a particular memory location by calling [GetMemType()](GetMemType):
```c
uint32 GetMemType(void *p)
```
The `p` argument is a pointer to the memory location to identify. The function returns memory allocation flags (such as `MEMTYPE_VRAM`) which describe the type of memory. For descriptions of these flags, see [Allocating a Memory Block](#Allocating-a-Memory-Block).

## Getting the Size of a Memory Page
You can get the size of a memory page by calling the GetPageSize() function:
```c
int32 GetPageSize(uint32 memflags)
```
The `memflags` argument contains memory allocation flags for the page size of the memory type you specify. There are currently only three page sizes: one for `DRAM` and two for `VRAM`. You can, however, include any of the following flags: `MEMTYPE_ANY`, `MEMTYPE_VRAM`, `MEMTYPE_DRAM`, `MEMTYPE_BANKSELECT`, `MEMTYPE_BANK1`, `MEMTYPE_BANK2`, `MEMTYPE_DMA`, `MEMTYPE_CEL`, `MEMTYPE_AUDIO`, and `MEMTYPE_DSP`. (For complete descriptions of these flags, see [Allocating a Memory Block](#Allocating-a-Memory-Block)) Normally, you should include just one flag which specifies the one type of memory in which you're interested. Including more than one flag can produce an unexpected result.

The return value contains the size of the page for the specified memory type, in bytes.

## Finding Out Which VRAM Bank Contains a VRAM Location
In the current 3DO hardware, 2 MB of video random access memory (`VRAM`) is divided into two banks, each containing 1 MB of `VRAM`. Fast `VRAM` memory transfers using the `SPORT` bus can take place only between memory locations in the same bank. You can find out which bank of `VRAM` if any contains a particular memory location by calling the [GetBankBits()](GetBankBits) macro:
```c
uint32 GetBankBits(void *a)
```
The a argument is a pointer to a memory location. The macro returns a set of memory flags in which the following flags can be set:
* `MEMTYPE_BANKSELECT` Set if the memory is contained in `VRAM`.
* `MEMTYPE_BANK1` Set if the memory is in `VRAM` bank 1.
* `MEMTYPE_BANK2` Set if the memory is in `VRAM` bank 2.
If the memory is not in `VRAM`, the macro returns 0.

When a task allocates `VRAM`, the memory block contains memory from one `VRAM` bank or the other; it never contains memory from both banks. Thus, if any memory location in a block is in one `VRAM` bank, the entire block is in the same bank.

## Validating Memory Pointers
When working with memory, sometimes it is necessary to verify the validity of memory pointers. This can be extremely useful when debugging, for example, in [ASSERT()](ASSERT) macros. Portfolio validates memory pointers that are passed to it, and rejects any corrupt ones.

The [IsMemReadable()](IsMemReadable) and [IsMemWritable()](IsMemWritable) functions let your code verify the validity of pointers.

bool IsMemReadable(void *mem, int32 size);
bool IsMemWritable(void *mem, int32 size);
To both functions, you supply a pointer to a memory region and the size of that region. The functions return TRUE if the current task or thread can access the complete memory region.

# Reclaiming Memory for Other Tasks
When you free a large chunk of memory, it is good practice to return the pages to the `system-wide free memory pool` with [ScavengeMem()](ScavengeMem), so other tasks can use them:
```c
int32 ScavengeMem(void)
```
This function finds pages of memory from which no memory is allocated in the task's free memory pool and gives those pages back to the `system-wide free memory pool`. The function returns the amount of memory that was returned to the `system-wide free memory pool`, in bytes, or it returns 0 if no memory was returned.

# Allowing Other Tasks to Write to Your Memory
When a task owns memory, other tasks cannot write to that memory unless the task gives them permission. To give another task permission to write to one or more of your memory pages, or to revoke write permission that was previously granted, call [ControlMem()](ControlMem):
```c
Err ControlMem(void *p, int32 size, int32 cmd, Item task)
```
Each page of memory has a control status that specifies which task owns the memory and which tasks can write to it. Calls to [ControlMem()](ControlMem) change the control status for entire pages. The `p` argument, a pointer to a memory location, and the `size` argument, the amount of the contiguous memory, in bytes, beginning at the memory location specified by the `p` argument, specify which memory control status to change. If `p` and `size` arguments specify any part of a page, changes are made to the entire page. The `task` argument specifies which task to change the control status for. You can make multiple calls to [ControlMem()](ControlMem) to change the control status for more than one task. The `cmd` argument is a constant that specifies the change to be made to the control status. The possible values are given below:
* `MEMC_OKWRITE` Grants permission to write to the memory of the task specified by the task argument. Currently, a task argument value of 0 is not supported for this operation.
* `MEMC_NOWRITE` Revokes permission to write to the memory from the task specified by the task argument. A task argument value of 0 revokes the write permission for all tasks.
(One other possible value, `MEMC_GIVE`, is described in the next section.)

For a task to change the control status of memory pages with [ControlMem()](ControlMem), it must own that memory, with one exception: a task that has write access to memory it doesn't own can relinquish its write access using `MEMC_NOWRITE` as the value of the `cmd` argument.

A task can use [ControlMem()](ControlMem) to prevent itself from writing to memory that it owns, which is useful during debugging.

# Transferring Memory to Other Tasks
The previous section explained how to use [ControlMem()](ControlMem) to grant and revoke write access to memory pages. You can also use [ControlMem()](ControlMem) to transfer ownership of memory pages to other tasks:
```c
Err ControlMem(void *p, int32 size, int32 cmd, Item task)
```
If the value of the `cmd` argument is `MEMC_GIVE`, the call gives the memory pages to the task specified by the task argument. In this case, the `p` argument, a pointer to a memory location, and the `size` argument, the amount of the contiguous memory, in bytes, beginning at the memory location specified by the `p` argument, together specify the memory to give away. If these two arguments specify any part of a page, the entire page is given away.

You can also give memory pages back to the kernel-and thereby return them to the `system-wide free memory pool` by calling [ControlMem()](ControlMem) as described here, but with 0 as the value of the task argument. Memory pages can be returned to the kernel automatically when a task calls the [ScavengeMem()](ScavengeMem) function described in Reclaiming Memory for Other Tasks.

# Using Private Memory Lists
If you have dynamic components running and allocating memory, it may be necessary to limit the amount of memory certain threads can use. You can create a private memory for those threads, memory list. Those threads would only allocate memory from this list and since you can control the total amount of memory in the private memory list, you can control the maximum amount of memory that certain threads can allocate.

## Creating a Private Memory List
You can create a private memory list by calling the [AllocMemList()](AllocMemList) function:
```c
MemList *AllocMemList(const void *p, const char *name)
```
The `p` argument is a pointer to a memory address of the type of memory (either `DRAM` or `VRAM`) you want to store in the list. A single memory list can store either `DRAM` or `VRAM`, but not both. You use the name argument to name the memory list. The return value is a pointer to the resulting `MemList` structure, or `NULL` if an error occurred.

## Adding Memory to a Private Memory List
Initially, the memory list you create with [AllocMemList()](AllocMemList) is empty. To add memory to the list, use the [FreeMemToMemList()](FreeMemToMemList) function:
```c
void FreeMemToMemList(MemList *ml, void *p, int32 size)
```
The `ml` argument is a pointer to the memory list from which to free the memory. The `p` argument is a pointer to the memory to free. The memory block must be properly aligned in position and size for the type of memory being manipulated. The alignment granularity can be determined with [GetMemAllocAlignment()](GetMemAllocAlignment). The number returned by this function indicates the alignment needed for the pointer; the size of the memory block being freed must also be a multiple of this value. Your task must already own this memory. The type of the memory to free must be the same as the type specified in the `p` argument of [AllocMemList()](AllocMemList). The `size` argument specifies the amount of memory to move the free list, in bytes. You can move a block of any size to the free list.

## Allocating Memory From a Private Memory List
Once you've created a private memory list and put memory into it, you can allocate memory from the list with the [AllocMemFromMemList()](AllocMemFromMemList) function:
```c
void *AllocMemFromMemList(MemList *ml, int32 size, uint32 memFlags)
```
The `ml` argument is a pointer to the memory list from which to allocate the memory. The `size` argument specifies the size of the block to allocate, in bytes. The `memtype` argument contains flags that specify the type of memory to allocate, the alignment of the block with respect to the page, and so on; these flags can include `MEMTYPE_ANY`, `MEMTYPE_VRAM`, `MEMTYPE_DRAM`, `MEMTYPE_BANKSELECT`, `MEMTYPE_BANK1`, `MEMTYPE_BANK2`, `MEMTYPE_DMA`, `MEMTYPE_CEL`, `MEMTYPE_AUDIO`, `MEMTYPE_DSP`, `MEMTYPE_FILL`, `MEMTYPE_INPAGE`, `MEMTYPE_STARTPAGE`, `MEMTYPE_SYSTEMPAGESIZE`, and `MEMTYPE_MYPOOL`. Note that the flags that specify the actual memory type (such as `MEMTYPE_DRAM`) must match the type of the memory contained in the list. For complete descriptions of these flags, see [Allocating a Memory Block](#Allocating-a-Memory-Block). The function returns a pointer to the block that was allocated or `NULL` if there was not enough memory in the list to satisfy the request.

To free memory that you've allocated with [AllocMemFromMemList()](AllocMemFromMemList), you must use only [FreeMemToMemList()](FreeMemToMemList) (described in the next section). Each memory allocation function has a corresponding deallocation function; if you use another memory allocation function, you must use its corresponding deallocation function.

## Freeing Memory to a Private Memory List
To free a block of memory that you've allocated from a private memory list and return it to the list, you use the [FreeMemToMemList()](FreeMemToMemList) function:
```c
void FreeMemToMemList(MemList *ml, void *p, int32 size)
```
The `ml` argument is a pointer to the memory list from which the block was allocated. The `p` argument is a pointer to the block to free. The `size` argument specifies the size of the block to free, in bytes.

## Deallocating a Private Memory List
To deallocate a private memory list, you first empty it (using [ControlMem()](ControlMem) to return the memory pages to the kernel, as described in [Transferring Memory to Other Tasks](#Transferring-Memory-to-Other-Tasks)) and then use the [FreeMemList()](FreeMemList) function:
```c
void FreeMemList(MemList *ml)
```
The `ml` argument is a pointer to the memory list to deallocate. If the list is not empty, any memory it contains is lost.

## Sharing Private Memory Lists Among Threads
To use a single memory list from multiple independent threads, there must be extra protection so the threads don't corrupt the shared data structure. To share a memory list, you must attach a semaphore item to the `MemList` structure. This is done by creating a semaphore item and putting its Item number in the `meml_Sema4` field of the `MemList` structure.

# Using Private Memory Pools
In addition to using private memory lists, a task can also use private memory pools. Each task gets a `free memory pool` when it is created. Tasks can also create additional `free memory pool`'s, which, like the pools created by the kernel, are simply lists of `free memory list`'s. When a task creates a free memory pool containing its private memory lists, it can use a single function call to allocate or deallocate any of the types of memory in those lists. The functions for doing this are described in the following sections.

As with memory lists, tasks can only use memory pools that they own. This means that the `system-wide free memory pool` is off-limits to tasks, as are memory pools belonging to other tasks.

## Creating a Memory Pool
To create a memory pool, you must prepare a List structure using the [InitList()](InitList) function:
```c
void InitList(List *l, const char *name)
```
Once the List structure is initialized, you can then allocate some `MemList` structures using the technique described in the previous section. Every memory list you create can then be added to the memory pool by calling the [AddHead()](AddHead) function:
```c
void AddHead(List *l, Node *n)
```

## Allocating Memory From a Specific Memory Pool
To allocate memory from a specific free memory pool, you use the [AllocMemFromMemLists()](AllocMemFromMemLists) function:
```c
void *AllocMemFromMemLists(List *l, int32 size, uint32 memflags)
```
The `l` argument is the `free memory pool` from which to allocate a memory block. As noted earlier, this pool must be owned by the calling task. The `size` argument specifies the size of the block to allocate, in bytes. The `memflags` argument specifies the type of memory to allocate, the alignment of the block with respect to the page, and so on; these flags can include `MEMTYPE_ANY`, `MEMTYPE_VRAM`, `MEMTYPE_DRAM`, `MEMTYPE_BANKSELECT`, `MEMTYPE_BANK1`, `MEMTYPE_BANK2`, `MEMTYPE_DMA`, `MEMTYPE_CEL`, `MEMTYPE_AUDIO`, `MEMTYPE_DSP`, `MEMTYPE_FILL`, `MEMTYPE_INPAGE`, `MEMTYPE_SYSTEMPAGESIZE`, `MEMTYPE_STARTPAGE`, and `MEMTYPE_MYPOOL`. For complete descriptions of these flags, see [Allocating a Memory Block](#Allocating-a-Memory-Block). The function returns a pointer to the block that was allocated, or `NULL` if there was not enough memory in the list to satisfy the request.

To free memory that you've allocated with [AllocMemFromMemLists()](AllocMemFromMemLists), you can only use [FreeMemToMemLists()](FreeMemToMemLists) (described in the next section). Each memory allocation function has a corresponding deallocation function; if you use another memory allocation function, you must use its corresponding deallocation function.

## Freeing Memory to a Specific Memory Pool
To free a block of memory allocated with [AllocMemFromMemLists()](AllocMemFromMemLists), you use the [FreeMemToMemLists()](FreeMemToMemLists) function:
```c
void FreeMemToMemLists(List *l, void *p, int32 size)
```
The `l` argument is a pointer to the memory pool from which the block was allocated. The `p` argument is a pointer to the block to free. The `size` argument is the size of the block to free, in bytes.

# Getting Memory From the System-Wide Free Memory Pool
When there is insufficient memory in a task's `free memory pool` to allocate a block of memory, the kernel automatically provides additional memory pages from the `system-wide free memory pool`. Tasks can also get pages directly from the `system-wide free memory pool` by calling the [AllocMemBlocks()](AllocMemBlocks) function:
```c
void *AllocMemBlocks(int32 size, uint32 typebits)
```
The `size` argument specifies the amount of memory to transfer, in bytes. If the specified size is not a multiple of the page size for the type of memory requested, the kernel transfers enough full pages to satisfy the request.

The first 4 bytes of the allocated block contain the actual number of bytes allocated. This isn't true when `MEMTYPE_FILL` is supplied.

The `typebits` argument specifies the type of memory to transfer. This argument can contain any of the following memory allocation flags: `MEMTYPE_ANY`, `MEMTYPE_VRAM`, `MEMTYPE_DRAM`, `MEMTYPE_BANKSELECT`, `MEMTYPE_BANK1`, `MEMTYPE_BANK2`, `MEMTYPE_DMA`, `MEMTYPE_CEL`, `MEMTYPE_AUDIO`, and `MEMTYPE_DSP`. You must always set the `MEMTYPE_TASKMEM` flag when using this function.

[AllocMemBlocks()](AllocMemBlocks) returns a pointer to the memory that was transferred. When you get the memory, you must call a function to free it, such as [FreeMemToMemList()](FreeMemToMemList) to move it to a specific memory list or [FreeMemToMemLists()](FreeMemToMemLists) to move it to a specific memory pool. For either function, use the pointer returned by [AllocMemBlocks()](AllocMemBlocks) as the value of the `p` argument. Use the size value that is stored in the first 4 bytes in the memory returned by the [AllocMemBlocks()](AllocMemBlocks) for the `size` argument.

# Debugging Memory Usage
Problems can occur when your application allocates or manages memory if the memory is misused or isn't freed up after use. A memory debugging module is provided to help spot memory management problems. The module replaces the memory allocation routines in your program with a superset that checks that the memory system is used correctly. These calls are activated when you do the following:
1. Add [CreateMemDebug()](CreateMemDebug) as the first instruction in the [main()](main) routine of your program:
```c
Err CreateMemDebug(uint32 controlFlags, const TagArg *args);
```
`controlFlags` is a set of bit flags that control various options of the memory debugging code; `args` is a pointer to an array of tag arguments containing extra data for this function. See the [Kernel Folio Calls](Kernel-Folio-Calls) for a description of each flag. Currently, `args` must always be `NULL`.

2. Add [DumpMemDebug()](DumpMemDebug and [DeleteMemDebug()](DeleteMemDebug) as the last instructions in the [main()](main) routine of your program.
```c
Err DumpMemDebug(const TagArg *args);
Err DeleteMemDebug(void);
```
`args` is a pointer to an array of tag arguments containing extra data for this function. Currently `args` must always be `NULL`.

3. Recompile your entire application with MEMDEBUG defined on the ARM compiler's command line. For the ARM compiler, this is done by adding `-DMEMDEBUG` to the compile line.

4. Link your code with `memdebug.lib`
A link order is important when using `memdebug.lib`. The memdebug library should come before `clib.lib`, but after everything else. That is, the link order should be:
```
[many .lib files] memdebug.lib clib.lib
```

Other than [CreateMemDebug()](CreateMemDebug), [DumpMemDebug()](DumpMemDebug), and [DeleteMemDebug()](DeleteMemDebug), there is no difference in the way your code works. When your program allocates memory, each memory allocation is tracked and managed. In addition, the memory debugging module makes sure that illegal or dangerous memory use is detected and flagged. When your program exits, any memory left allocated is displayed, along with the line number and source file from where memory was allocated.

When all the control flags are turned on, the debugging code checks and reports the following problems:
* Memory allocations of 0.
* Memory freed with a `NULL` or bogus memory pointer.
* Memory freed of a size that does not match the size of memory that was allocated.
* NULL memory lists passed to [AllocMemFromMemLists()](AllocMemFromMemLists) or [FreeMemToMemLists()](FreeMemToMemLists).
* Cookies on either side of all memory allocations are checked so they are not altered from the time a memory allocation is made to the time the memory is released. A change in the cookies indicates that your program is writing beyond the bounds of allocated memory.

When `MEMDEBUG` is defined during compilation, all standard memory allocation calls are automatically vectored through the debugging code. This includes memory allocation calls made in previously compiled `.lib` files with which you might be linking. However, you can get better debugging information if you recompile everything in your project, including `.lib` files, with MEMDEBUG defined.

If you call [DumpMemDebug()](DumpMemDebug) at any time within your application, you can get a detailed listing of all memory currently allocated, showing the source line and source file from which the allocation occurred. This function also outputs statistics about general memory allocation patterns including: the number of memory allocation calls that have been performed, the maximum number of bytes allocated at any one time, current amount of allocated memory, and so on. All of this information is displayed on a per-thread basis, as well as globally for all threads. When using link libraries that haven't been recompiled with `MEMDEBUG` defined, the memory debugging subsystem will still can track the allocations, but will not report the source file or line number where the error occurred. It reports `<unknown source file>` instead.

An additional call, [SanityCheckMemDebug()](SanityCheckMemDebug), can find problems with memory. This call checks outstanding memory allocations and checks all cookies to see if they have been corrupted. For example, if you want to find the location of a chunk of memory is being corrupted, you could place [SanityCheckMemDebug()](SanityCheckMemDebug) calls throughout the program. Look at the return data of each call until you locate the place in the program where the cookies are corrupted.

After you finish using any of these calls, turn off memory debugging before you create the final version of your program. Enabling memory debugging incurs an overhead of 32 bytes per allocation made. If you use the `MEMDEBUGF_PAD_COOKIES` option, this overhead grows to 64 bytes per allocation.

# Example
Most memory allocation involves nothing more than calling [AllocMem()](AllocMem) to allocate memory and [FreeMem()](FreeMem) to free memory. Here is a simple example.

**Example 1:** _Allocating memory._
```c
#include "types.h"
#include "mem.h"
#include "stdio.h"

int main(int32 argc, char **argv)
{
    void *memBlock;

    memBlock = AllocMem(123, MEMTYPE_ANY);  /* allocate any type of memory */
    if (memBlock)
    {
        /* memBlock now contains the address of a block of memory 123 bytes in size */
        FreeMem(memBlock, 123); /* return the memory */
    }
    else
    {
        printf("Could not allocate memory!\n");
    }
}
```

# Function Calls
The following list contains the memory calls. See [Kernel Folio Calls](Kernel-Folio-Calls) for more information on these calls.

## Allocating Memory
* [AllocMem()](AllocMem) Allocates a specified memory block.
* [malloc()](malloc) Allocates memory.

## Freeing Memory
* [FreeMem()](FreeMem) Frees memory allocated with [AllocMem()](AllocMem).
* [free()](free) Frees memory allocated with [malloc()](malloc).

## Getting Information About Memory
* [AvailMem()](AvailMem) Gets information about available memory.
* [GetBankBits()](GetBankBits) Finds out which VRAM bank contains a memory location.
* [GetMemType()](GetMemType) Gets the type of the specified memory.
* [GetPageSize()](GetPageSize) Gets the number of bytes in a memory page.

## Reclaiming Unused Memory
* [ScavengeMem()](ScavengeMem) Returns a task's unused memory pages to the `system-wide free memory pool`.

## Changing the Control Status of Memory
* [ControlMem()](ControlMem) Grants or revokes write permission to memory, or gives memory to another task.

## Using Private Memory Lists
* [AllocMemFromMemList()](AllocMemFromMemList) Allocates memory from a private memory pool.
* [FreeMemList()](FreeMemList) Frees a memory list.
* [FreeMemToMemList()](FreeMemToMemList) Frees a private block of memory.

## Using Memory Pools
* [AllocMemBlocks()](AllocMemBlocks) Transfers pages of memory from the `system-wide free memory pool`.
* [AllocMemFromMemLists()](AllocMemFromMemLists) Allocates a memory block from a list of memory lists.
* [FreeMemToMemLists()](FreeMemToMemLists) Returns a block of memory to a `free memory pool`.

## Debugging Memory Problems
* [CreateMemDebug()](CreateMemDebug) Initializes memory debugging package
* [DeleteMemDebug()](DeleteMemDebug) Releases memory debugging resources
* [DumpMemDebug()](DumpMemDebug) Dumps memory allocation debugging information
* [SanityCheckMemDebug()](SanityCheckMemDebug) Checks all current memory allocations to make sure all of the allocation cookies are intact

















