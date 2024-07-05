# About Tags and TagArgs
A `TagArg` is a data structure that is used throughout Portfolio. The structure provides potentially long and variable lists of parameters to system function calls. `TagArg`, also referred to simply as tags, provide a very flexible and expandable mechanism that allows Portfolio to evolve with minimal impact on application code.

# Tags and TagArgs
A `TagArg` is a simple data structure that contains a command or attribute, and an argument for that command or attribute. The `TagArg` structure looks like:
```c
typedef struct TagArg
{
    uint32  ta_Tag;
    TagData ta_Arg;
} TagArg;
```
`TagArg` structures are generally used in array form. Many Portfolio function calls take an array of `TagArg` structures as a parameter. Each function call that uses `TagArg` arrays defines which commands or attributes can be used with the call.

Arrays of `TagArg` structures are scanned from start to finish by the function calls that use them. Each element in the array specifies an individual command or attribute pertinent to that function. If a given command appears more than once in a `TagArg` array, the last occurrence within the array takes precedence. If an unknown command appears in a `TagArg`, the whole function call fails and returns an appropriate error.

# Special Tag Commands
Portfolio provides three special tag commands that have universal meanings in all system calls: `TAG_END`, `TAG_NOP`, and `TAG_JUMP`. By setting the `ta_Tag` field to these commands, you can control how `TagArg` arrays are processed by the system.
* `TAG_END` command tells the system that this structure marks the end of an array of `TagArg` structures. The system stops scanning the array and goes no further.
* `TAG_NOP` command tells the system to ignore the particular `TagArg` structure. The system just skips ahead and continues processing with the next `TagArg` structure.
* `TAG_JUMP` command links arrays of `TagArg` structures together. The `ta_Arg` field for this command must point to another array of `TagArg` structures. When the system encounters such a `TagArg` structure, it stops scanning the current array, and resumes scanning at the address specified by `ta_Arg`.

# Tags and VarArgs
Although Portfolio `TagArg` calls traditionally use static arrays of `TagArg` structures to define their parameters, a much superior approach is possible by using the C VarArgs capability.

VarArgs lets C routines like [printf()](printf) accept a variable number of parameters. You can use VarArgs to construct arrays of `TagArg` structures on the fly within a function call you are making. This is generally easier to write, understand, and maintain than static arrays.

Most Portfolio functions that accept `TagArg` arrays as parameters also have VarArgs counterparts. These counterparts have the same names as the regular functions, with the addition of a `VA` suffix to identify them as `VarArgs`.

For example, the CreateItem() kernel function accepts an array of `TagArg` structures as a parameter. The [CreateItemVA()](CreateItemVA) function is identical in purpose and function, except that it uses a VarArgs list of tags instead of a pointer to an array.

To build up a tag list on the stack, you enumerate all commands and their arguments in sequence, separated by commas, and terminate them with a `TAG_END` tag command. Here are examples of using [CreateItem()](CreateItem) and [CreateItemVA()](CreateItemVA) to create a message port.

**Example 1:** Creating a message port
```c
static TagArg tags[] =
{
    {CREATEPORT_TAG_SIGNAL,   0},
    {CREATEPORT_TAG_USERDATA, 0},
    {TAG_END,                 0}
};

{
    Item mp;

    tags[0].ta_Arg = (void*)sigMask;
    tags[1].ta_Arg = (void*)userData;
    mp = CreateItem(MKNODEID(KERNELNODE, MSGPORTNODE), tags);
}

{
    Item mp;

    mp = CreateItemVA(MKNODEID(KERNELNODE, MSGPORTNODE),
                      CREATEPORT_TAG_SIGNAL,   sigMask,
                      CREATEPORT_TAG_USERDATA, userData,
                      TAG_END);
}
```
As you can see, the version using [CreateItemVA()](CreateItemVA) is easier to understand. All the definitions pertaining to the tags can be kept within the function call itself, instead of requiring a separate array.

# Parsing Tags
If you write utility routines to be shared by many programmers, it is often useful to implement functions that take `TagArg` arrays in a manner similar to the system functions.

The [NextTagArg()](NextTagArg) function lets you easily go through all the `TagArg` structures in an array. The function automatically handles all system tag commands like `TAG_NOP` and `TAG_JUMP`, and only returns `TagArg` structures that do not contain system tag commands. You give [NextTagArg()](NextTagArg) a pointer to a variable that points to the tag array to process. It returns a pointer to the first `TagArg` structure within the array. You then call the function repeatedly until it returns `NULL`. Every time you call it, it returns the next `TagArg` structure in the array.

The [FindTagArg()](FindTagArg) function takes a pointer to an array of `TagArg` structures and to a particular tag command. The function scans the supplied array looking for a `TagArg` structure that has the requested command. It returns a pointer to the `TagArg` structure, or `NULL` if no structure with that command is found.

The [GetTagArg()](GetTagArg) function works much as [FindTagArg()](FindTagArg) does, except that instead of returning a pointer to a `TagArg` structure, it returns the value stored in the `ta_Arg` field of the `TagArg` structure. You also give the function a default data value. If the desired `TagArg` can't be found, the function returns the default data value to you.

Finally, the [DumpTagList()](DumpTagList) function displays all the tag commands and arguments in a `TagArg` array to the debugging terminal. This is very useful when you need to see every tag value being passed to a function call.

# TagArg Function Calls
These functions help you parse arrays of `TagArg` structures:
* [DumpTagList](DumpTagList) Displays all of the `TagArg` structures within a `TagArg` array to the debugging terminal.
* [FindTagArg](FindTagArg) Finds a `TagArg` that contains a given command within a `TagArg` array.
* [GetTagArg](GetTagArg) Returns the argument for a `TagArg` that contains a given command within a `TagArg` array.
* [NextTagArg](NextTagArg) Iterates through all the structures in a `TagArg` array.