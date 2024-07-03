# Overview
This chapter provides the background and necessary programming details to create and run tasks and threads. Tasks and threads, although similar, function differently in certain key respects. For details about the calls discussed, see [Kernel Folio Calls](Kernel-Folio-Calls), in 3DO System Programmer's Reference.

# What Is a Task?
Tasks can be viewed as independent programs, with their own unique memory space. Tasks can spawn other tasks. These spawned tasks (child tasks) quit when the spawning task (parent task) quits, unless the parent task explicitly transfers ownership of the child task to another task before it quits. Although parent and child tasks are tied together when it's time to quit, they don't share memory. They can't share common data structures, and the child task must allocate its own memory pages, which, if its memory requirements are small, can be wasteful.

Threads are a different kind of spawned or child task, which is more tightly bound to the parent task than a standard child task. A thread shares the parent task's memory. The ownership of a thread cannot be transferred to a task that is outside the parent's task family. When the parent dies, each of its threads dies with it because the threads are considered resources of the parent task.

The calls described in this chapter handle both tasks and threads. To use them, include the task.h header file in your application. This file contains the definitions for the tag arguments and data structures, plus the prototypes, for task-related functions.

# Starting and Ending Tasks
A user task on a CD can start on boot-up if it's named "LaunchMe." The operating system loads on boot-up and runs the executable code in LaunchMe, which starts a task that becomes the child of the shell-a user task. Once the user task is running, it can spawn child tasks in a manner similar to someone running a program from a terminal-the original user task uses a filesystem call to supply the filename of a file containing the executable code of a second task. The kernel launches the second task as a child of the first task.

## Creating a Task
Each task is an item in the system. Tasks are created through the [CreateItem()](CreateItem) function call, a low-level call that returns the item number of the new task. ([CreateItem()](CreateItem) is discussed in [Managing Items](Managing-Items).)

Each task has a TCB (task control block) associated with it. The TCB data structure is created and maintained by the kernel; a user task can't write to the TCB directly. The settings of the various fields in the TCB are determined by the kind of task (privileged or non-privileged), the parameters passed to the kernel when the task is started, and changes made to the task while it runs. The kernel uses the TCB to allocate and control task resources, memory usage, and so on.

While you can create a task using [CreateItem()](CreateItem), it's easier to use the following File folio calls which in turn call [CreateItem()](CreateItem):
```c
Item LoadProgram(char *path)
Item LoadProgramPrio(char *path, int32 prio)
```
[LoadProgram()](LoadProgram) launches a child task that has the same priority as the launching, or parent, task. The path argument for [LoadProgram()](LoadProgram) contains the `path` for the file containing the executable code for the task. This parameter can also include arguments for the application, if arguments are required. Specifying the `path` argument is very much like specifying a program to run, with arguments, on a UNIX system.

[LoadProgramPrio()](LoadProgramPrio) allows you to specify a priority for the task. As with [LoadProgram()](LoadProgram), you include a `path` argument that specifies your program file and any arguments that you wish to pass to the task when it begins. The second argument, `prio`, specifies a new priority for the child task so it can run at a higher or lower priority than the parent task.

Both [LoadProgram()](LoadProgram) and [LoadProgramPrio()](LoadProgramPrio) return the item number of the newly started task. Example 1 shows how to set up a text string for your program and launch it:

**Example 1:** _Setting up a text string and launching it as a task._
```c
char *cmdline = "mysrc/testprogram arg1 arg2"
Item task_id
...
{
    ...
    task_id = LoadProgram(cmdline);
    ...
}
```

## Setting Priority
If you use [LoadProgramPrio()](LoadProgramPrio), you should get the parent task's priority before setting up a new priority value for the child task. You can read the current task's priority by reading the n_Priority field of the ItemNode data structure that's embedded in the TCB of each task- CURRENTTASK->t.n_Priority as shown in Example 2:
**Example 2:** _Getting a parent task's priority._
```c
/* Determine the priority of the current task. */
Priority = CURRENTTASK->t.n_Priority;
```

## The Life of a Task
Child tasks created through [LoadProgram()](LoadProgram) or [LoadProgramPrio()](LoadProgramPrio) allocate completely separate memory areas for the parent task and its child tasks. Once a child task is launched, it remains in the system as an item until:
* The parent task naturally ends (the program completes its function and dies)
* The parent task quits (if it still owns the child task)
* The task that owns the child task explicitly deletes it using [DeleteItem()](DeleteItem)

The launching task remains the owner of the child task throughout the life of the child task unless it passes ownership to another task.

## Ending a Task
Typically, a child task ends when its parent task ends. It's good practice to end a child task, before the parent task quits, if you no longer need it to free up resources. To end a task, use [DeleteItem()](DeleteItem), passing in the task's item number. An error code (a negative number) is returned if an error occurs.
```c
Err DeleteItem(Item i)
```
Alternatively, a child task can end itself by calling [exit()](exit) or just return:
```c
void exit(int status)
```
The function [exit()](exit) never returns.
**Note**: The return or exit status can be passed on to the parent task through an exit message if the child was created with CREATETASK_TAG_MSGFROMCHILD.

Deleting the child task lets the kernel clean up all the task's allocated resources, freeing that space for other tasks.

# Controlling the State of a Task
A task can be in one of three states at any moment:
* **Running**, in which the task is the currently executing task.
* **Ready to run**, in which the task is in the ready queue, awaiting execution.
* **Waiting**, in which the task is in the wait queue, awaiting an external event to occur, so it becomes the running task, or if the priority of the current running task is greater than its own, it moves to the ready queue where it awaits execution.

Each non-privileged task has a priority that ranges from the lowest priority of 10 to the highest priority of 199. Priority determines the order of task execution for tasks that are in the ready queue. The kernel only executes the tasks in the ready queue with the highest-priority values.

The state of a task is determined partly by its own priority, and partly by the other tasks in the system and the interactions among them. A task can wait for other tasks to complete certain processing, at which point it resumes its own processing. Intertask communication is essential because it enables one task to notify another task on the waiting queue that an external event is complete.

If there are no external events, preemptive multitasking only takes place when tasks of equal priority are the highest priority tasks in the ready queue. If only one task has the highest-priority, only that task runs, and all other tasks wait until the task finishes or is replaced by another task with higher priority.

## Yielding the CPU to Another Task
A task that executes a [Yield()](Yield) call cedes its CPU time immediately to another task with the same priority. The [Yield()](Yield) call, which neither takes arguments nor returns anything, is:
```c
void Yield(void)
```
The next task in the ready queue with equal priority takes the place of the task that executes the [Yield()](Yield). If there is no other task in the ready queue with equal priority, then the task that executes the [Yield()](Yield) call immediately resumes processing.

## Going to and From the Waiting Queue
A task can place itself in the waiting queue with a wait function call, where it uses no CPU time waiting for an event to occur. A wait call defines the event or condition for which the task waits. When the condition occurs, the task moves to the ready queue and resumes running based on its priority. The basic wait call is:
```c
int32 WaitSignal(uint32 sigMask)
```
Many other functions in Portfolio can make your task wait. Internally, all of these other functions eventually end up calling [WaitSignal()](WaitSignal) to put your task to sleep.

[WaitSignal()](WaitSignal) is the basic wait call that a task uses to wait for a signal. The wait calls [WaitIO()](WaitIO) and [WaitPort()](WaitPort) are built on [WaitSignal()](WaitSignal). Each of these calls puts a task on the waiting queue to await a signal, an I/O request return, or a message. Once the signal, I/O request, or message is received, the task returns to the ready queue.

## Changing a Task's Parent
Normally, a task created by another task ends when the parent task ends. However, by passing ownership of the child task to another parent task, the child task can live on after the parent task ends. To change ownership, use this call:
```c
Err SetItemOwner(Item i, Item newOwner)
```
The [SetItemOwner()](SetItemOwner) call takes two arguments, the item number of the task whose ownership you wish to change `i`, and the item number of the task that is to become the new parent `newOwner`. This routine returns an error code if an error occurs.

A task must be the parent of a child task to change its ownership. If this call is successful, the child task's TCB is removed from the current task's resource table and placed in the parent task's resource table.

## Changing Task Priorities
When a task first runs, its priority is set based on a field defined in its TCB data structure. You can change the priority (in the range of 10 through 199) of a task after it has been created by using this call:
```c
int32 SetItemPri(Item i, uint8 newpri)
```
The call changes the priority of an existing task. The first argument, `i`, is the item number of the task whose priority you want to change. The second argument, `newpri`, is the new priority value that you want the task to have. The call returns the old or former priority of the task or an error code (a negative number) if an error occurred.

A task can change its own priority by calling:
```c
SetItemPri(CURRENTTASK->t.n_Item, newPriority);
```
Keep in mind that changing a task's priority affects its status in the ready queue. If you drop the priority below other tasks in the queue, the task can stop executing. If you raise the priority above other tasks in the queue, the task can run alone while the other tasks wait.

# Starting and Ending Threads
Threads, as you recall, differ from child tasks in that they are more tightly bound to their parent task. They share the parent task's memory and can't transfer their ownership. However, they still need to be started and ended just as tasks do. This section describes the calls used to start and end threads.

## Creating a Thread
The CreateThread() function creates a thread:
```c
Item CreateThread(const char *name, uint8 pri, void (*code) (), int32 stacksize)
```
The first argument, `name`, is the name of the thread to create. The second argument, `pri`, is the priority that the thread will have. The third argument, `code`, is a pointer to the code that the thread will execute. The last argument, `stacksize`, specifies the size in bytes of the thread's stack. If successful, the call returns the item number of the thread. If unsuccessful, it returns an error code.

Before calling [CreateThread()](CreateThread), you must determine what stack size to use for the thread. There is no default size for the `stacksize` argument; however, it's important to make the size large enough so that stack overflow errors do not occur. Stack overflow errors are characterized by random crashes that defy logical analysis, so it's a good approach to start with a large stack size and reduce it until a crash occurs, then double the stack size. In the sample code later in this chapter, the stack size is set to 10000. A good size to start with is 2048. Example 1 shows the process of creating a thread:

**Example 1:** _Starting a task._
```c
#define STACKSIZE (10000)

int Thread1Proc()
{
    /* This is the code for Thread1Proc */
}

int main(int argc, char *argv[])
{
    uint8 Priority;
    Item T1;
    ...
    Priority = CURRENTTASK->t.n_Priority;
    T1 = CreateThread("Thread1", Priority, Thread1Proc, STACKSIZE);
    ...
}
```

### Communication
Because threads share memory with the parent task, global variables can pass information among threads and tasks. In the sample code later in this chapter a number of global variables are declared at the start of the program, prior to the code for the threads and the parent task code. As global variables, they are accessible to the main routine and to the threads-an example of threads sharing the same memory as the parent task.

The code example given at the end of this chapter is a good illustration of using [CreateThread()](CreateThread) to start two threads. It shows the use of global variables that are shared by all threads, which signal among threads and the parent task. Signals for both threads are first allocated with [AllocSignal()](AllocSignal). The parent task then uses [WaitSignal()](WaitSignal) to wait for an event from either of the threads.

### Opening Folios
Whenever you make folio calls from a thread, be sure to open the appropriate folios first. It's tempting to think that because a folio has been opened by the parent task, the thread can make calls from the same folio without opening it. Not true-and potentially fatal to the thread. Each thread must open all folios it intends to use.

## Ending a Thread
Use [DeleteThread()](DeleteThread) to end a thread when a parent task finishes with it:
```c
Err DeleteThread(Item thread)
```
This function takes the item number of the thread to delete as its only argument, and returns a negative error code if an error occurs. Although all threads terminate automatically when the parent task ceases, it's good programming practice to kill a thread as soon as the parent task finishes using it. Note that when you terminate a thread, the thread's memory (which is shared with the parent task) is not freed, and remains the property of the parent task. A thread can also terminate itself by calling [exit()](exit) or just returning.

## Advanced Thread Usage
The [CreateThread()](CreateThread) and [DeleteThread()](DeleteThread) functions are convenience routines, which make it easy to create and delete threads for the most common uses. It is sometimes necessary to have better control over thread creation. This requires allocating resources yourself and creating the thread item using [CreateItem()](CreateItem) or [CreateItemVA()](CreateItemVA).

Creating a thread involves allocating memory for the stack that the thread will use, and constructing a tag argument list that describes how the thread should be created. The tags you supply are:
* **TAG_ITEM_NAME**, Provides a pointer to the name of the thread.
* **TAG_ITEM_PRI**, Provides a priority for the thread in the range 10 to 199. If this tag is not given, the thread inherits the priority of the current context.
* **CREATETASK_TAG_PC**, Provides a pointer to the code to be executed as a thread.
* **CREATETASK_TAG_SP**, Provides a pointer to the memory buffer to use as stack for the thread.
* **CREATETASK_TAG_STACKSIZE**, Specifies the size, in bytes, of the memory buffer reserved for the thread's stack.
* **CREATETASK_TAG_ARGC**, A 32-bit value that is passed as a first argument to the thread being created. If this value is omitted, the first argument is 0.
* **CREATETASK_TAG_ARGP**, A 32-bit value that is passed as a second argument to the thread being created. If this is omitted, the second argument is 0.
* **CREATETASK_TAG_MSGFROMCHILD**, Provides the item number of a message port. The kernel sends a status message to this port whenever the thread or task being created exits. The message is sent by the kernel after the task has been deleted. The `msg_Result` field of the message contains the exit status of the task. This is the value the task provided to [exit()](exit), or the value returned by the task's primary function. The `msg_DataPtr` field of the message contains the item number of the task that just terminated. If a task exited on its own, this is the item number of the task itself. It is the responsibility of the task that receives the status message to delete it when the message is no longer needed by using [DeleteMsg()](DeleteMsg).
* **CREATETASK_TAG_ALLOCDTHREADSP**, Tells the kernel that if this thread dies by itself, by either returning to the kernel or by calling [exit()](exit); the memory used for its stack must be freed automatically. When this tag is not provided, you are responsible for freeing the stack whenever the thread terminates.

# Loading and Executing Separate Code Modules
Using the [LoadProgram()](LoadProgram) and [LoadProgramPrio()](LoadProgramPrio) calls mentioned previously, you can load an executable file from external storage, and launch it as a totally independent task. This gives the code its own memory pages and resource tracking. It also means that even if the program being loaded is only 4 KB big, it will still consume an entire page of RAM, which is normally 32 KB or 16 KB. Loading such programs can waste a lot of memory if you launch many of them.

Instead of launching separate tasks, it is generally better for an application to launch separate threads. As described above, you can use [CreateThread()](CreateThread) to do this with functions that are within your program.

In many cases, it is desirable to split up a program into multiple pieces, only one of which needs to be in memory at any given time. For example, the code to control the high score table of your game doesn't need to reside in memory when playing the game. It only needs to be loaded when the time comes to display the high score table.

Portfolio supports the partitioning of a game into multiple executable files with the [LoadCode()](LoadCode) function. Using [LoadCode()](LoadCode), you can load the data for an executable file in memory, and then launch the code as a thread using [ExecuteAsThread()](ExecuteAsThread) or [ExecuteAsSubroutine()](ExecuteAsSubroutine). Once you finish with the code module, you can unload it from memory using the [UnloadCode()](UnloadCode) function.

[LoadCode()](LoadCode) is defined as:
```c
Err LoadCode(char *fileName, CodeHandle *code)
```
The `fileName` argument specifies the name of the executable file to load. This is a regular executable file as generated by the ARM linker, except that it must be linked with different startup code. If you plan on executing this file as a thread, then you must link the file with `threadstartup.o` instead of `cstartup.o`. If you plan on executing the file as a subroutine, it must be linked with `subroutinestartup.o`. The `code` argument is a pointer to a variable where a handle to the loaded code is stored.

[LoadCode()](LoadCode) reads the file and allocates memory to hold its contents. The allocated memory is within the address space of the current task. If the current task exits, the memory is automatically freed.

Once code has been loaded, it can be executed using either [ExecuteAsThread()](ExecuteAsThread) or [ExecuteAsSubroutine()](ExecuteAsSubroutine).
```c
Err ExecuteAsThread(CodeHandle code, uint32 argc, char **argv, char *threadName, int32 priority)
Err ExecuteAsSubroutine(CodeHandle code, uint32 argc, char **argv)
```
The code argument specifies the loaded code to run. This is the value stored by [LoadCode()](LoadCode) in the `CodeHandle` variable passed to it. argc and argv are two 32-bit values Portfolio does not use, and are just passed through to the code being executed. These are the values that the [main()](main) routine in the loaded code receives for its argc and argv parameters. Finally, when executing a thread, you must specify a thread name, and priority, just like when using [CreateThread()](CreateThread).

Once the code completes execution, call [UnloadCode()](UnloadCode):
```c
Err UnloadCode(CodeHandle code)
```
This removes the loaded code and frees its memory.

When you load external code and execute it using the above function, it is important to understand that the code is actually a separate executable file. This means that global variables in one code module cannot be accessed by a different code module.

When you execute loaded code as a thread, any memory this thread allocates does not get freed when the thread exits or when the code is unloaded. The thread must clean up after itself, just like a thread created using [CreateThread()](CreateThread).

If loaded code is being executed as a subroutine and calls [exit()](exit), this call causes the entire program, not just the subroutine, to exit.

# Example
Example 1 contains sample code for using threads and signals.

The [main()](main) routine launches two threads. These threads simply sit in a loop and count. After a given number of iterations through their loop, they send a signal to the parent task.

When the parent task gets a signal, it wakes up and prints the current counters of the threads to show how much they were able to count.

**Example 1:** _Using Threads (signals.c)._
```c
#include "types.h"
#include "task.h"
#include "kernel.h"
#include "stdio.h"
#include "operror.h"

/* Global variables shared by all threads. */
static int32  thread1Sig;
static int32  thread2Sig;
static Item   parentItem;
static uint32 thread1Cnt;
static uint32 thread2Cnt;

/* This routine shared by both threads */
static void DoThread(int32 signal, uint32 amount, uint32 *counter)
{
    uint32 i;

    while (TRUE)
    {
        for (i = 0; i < amount; i++)
        {
            (*counter)++;
            SendSignal(parentItem, signal);
        }
    }
}

static void Thread1Func(void)
{
    DoThread(thread1Sig, 100000, &thread1Cnt);
}

static void Thread2Func(void)
{
    DoThread(thread2Sig, 200000, &thread2Cnt);
}

int main(int32 argc, char **argv)
{
    uint8  parentPri;
    Item   thread1Item;
    Item   thread2Item;
    uint32 count;
    int32  sigs;

    /* get the priority of the parent task */
    parentPri  = CURRENTTASK->t.n_Priority;

    /* get the item number of the parent task */
    parentItem = CURRENTTASK->t.n_Item;

    /* allocate one signal bits for each thread */
    thread1Sig = AllocSignal(0);
    thread2Sig = AllocSignal(0);

    /* spawn two threads that will run in parallel */
    thread1Item = CreateThread("Thread1", parentPri, Thread1Func, 2048);
    thread2Item = CreateThread("Thread2", parentPri, Thread2Func, 2048);

    /* enter a loop until we receive 10 signals */
    count = 0;
    while (count < 10)
    {
        sigs = WaitSignal(thread1Sig | thread2Sig);

        printf("Thread 1 at %d, thread 2 at %d\n", thread1Cnt, thread2Cnt);

        if (sigs & thread1Sig)
            printf("Signal from thread 1\n");

        if (sigs & thread2Sig)
            printf("Signal from thread 2\n");

        count++;
    }

    /* nuke both threads */
    DeleteThread(thread1Item);
    DeleteThread(thread2Item);
}
```

# Function Calls
The following calls control tasks and threads. See [Kernel Folio Calls](Kernel-Folio-Calls), for more information on these calls.

## Starting Tasks
* [CreateItem()](CreateItem) Creates an item.
* [LoadProgram()](LoadProgram) Launches a program.
* [LoadProgramPrio()](LoadProgramPrio) Launches a program and gives it a priority.

## Ending Tasks
* [DeleteItem()](DeleteItem) Deletes an item.
* [exit()](exit) Exits from a task or thread.

## Loading and Unloading Code
* [LoadCode()](LoadCode) Loads a binary image into memory, and obtains a handle to it.
* [UnloadCode()](UnloadCode) Unloads a binary image previously loaded with LoadCode().

## Starting Threads
* [CreateThread()](CreateThread) Creates a thread.
* [ExecuteAsThread()](ExecuteAsThread) Executes previously loaded code as a thread.

## Ending Threads
* [DeleteThread()](DeleteThread) Deletes a thread.
* [exit()](exit) Exits from a task or thread.

## Controlling Tasks
* [SendSignal()](SendSignal) Sends one or more signals to another task.
* [SetItemOwner()](SetItemOwner) Changes the owner of an item.
* [SetItemPri()](SetItemPri) Changes the priority of an item.
* [WaitSignal()](WaitSignal) Waits until a signal is sent.
* [Yield()](Yield) Gives up the CPU to a task of equal priority.

















