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

In addition to the free memory pools for tasks, there is a system-wide free memory pool that contains the unused memory that the kernel owns. The next section explains how memory is transferred from the system-wide free memory pool to the free memory pools for specific tasks.

## How Memory Allocation Works
The following sections take you step-by-step through the process of memory allocation and illustrates what happens to memory pools, lists, and blocks at each step.

### The Beginning: The System-Wide Free Memory Pool
In the beginning, after the system is started and before any user tasks are launched, there is a system-wide free memory pool with `DRAM` and `VRAM`. Figure 1 shows this memory pool.

![image](https://github.com/XProger/3do-docs/assets/796763/8e5e9a39-b2f6-41f5-9cc2-50515343a189)

**Figure 1:** _System-wide free memory pool on bootup._

Figure 1 illustrates that the system software allocates a number of pages for itself (currently 19 pages of `DRAM` and 1 page of `VRAM` for a system with 2 MB `DRAM` and 1 MB `VRAM`). On current 3DO systems with 2 MB of `DRAM` and 1 MB of `VRAM`, this leaves at least 1440 KB of DRAM and 1008 KB of `VRAM` for applications. In certain cases, the operating system can free additional memory for applications.

### A Task Gets a Free Memory Pool
Next, the first user task is launched. The kernel creates a `free memory pool` for each new task. The pool consists of two `free memory lists`: one for `DRAM` and one for `VRAM`. The kernel then gives the task the memory it needs to get started (the amount needed for the task's code, global variables, and stack) by transferring the necessary pages of `DRAM` and `VRAM` from the system-wide free memory pool to the task's pool, thereby making the task the owner of the memory. Figure 2 shows the result.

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
The two tasks keep allocating memory blocks from their free memory pools, and the kernel continues to replenish the task pools from the system-wide free memory pool when necessary. Finally, the system-wide free memory pool gets low on memory, as shown in Figure 8.

![image](https://github.com/XProger/3do-docs/assets/796763/8488221d-17a4-4a0e-a5c9-270c5018d29d)

**Figure 8:** _The system wide free memory pool runs low on memory._

### Tasks Reclaim Memory and Return It to the Kernel
When the tasks try to allocate more memory, the system calls [ScavengeMem()](ScavengeMem) on the tasks behalf, as shown Figure 9.

[ScavengeMem()](ScavengeMem()) returns any completely unused pages of memory in a task's free memory pool to the system-wide `free memory pool`, thereby making the pages available to other tasks.

![image](https://github.com/XProger/3do-docs/assets/796763/69dac8c9-8911-48cf-8d55-1d901fdcb552)

Figure 9: Tasks scavenge memory in response to the kernel's signal.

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