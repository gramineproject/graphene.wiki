## What is Graphene Host ABI

Graphene Host ABI is the interface used by Graphene library OS to interact with its hosts. It is translated into the hosts' native ABI (e.g. system calls for UNIX), by a layer called PAL (platform adaption layer). A PAL not only exports a set of APIs (PAL APIs) that can be called by the library OS, but also act as the loader that bootstraps the library OS. The design of Graphene Host ABI strictly follows three primary principles, to guarantee functionality, security, and platform compatibility:  

* The host ABI must be stateless.
* The host ABI must be a narrowed interface to reduce the attack surface.
* The host ABI must be generic and independent from the native ABI on the hosts.

Most of Graphene Host ABI are adapted from _Drawbridge_ library OS.

## PAL as Loader

Regardless of the actual implementation, we require PAL to be able to load ELF-format binaries as executables or dynamic libraries, and perform the necessary dynamic relocation. PAL will need to look up all unresolved symbols in loaded binaries, and resolve the ones matching the name of PAL APIs (_Important!!!_). PAL does not and will not resolve other unresolved symbols, so the loaded libraries and executables must resolve them afterward. 

After loading the binaries, PAL needs to load and interpret the manifest files. The manifest syntax will be described in [[Graphene Manifest Syntax]].

After PAL fully initialized the process, it will jump to the entry points of libraries and/or executables to start the execution. When jumping to the entry points, arguments, environment variables and auxiliary vectors must be pushed to the stack as the UNIX calling convention.
 
## Data Types and Variables

### Data Types

#### PAL handles

The PAL handles are identifiers that are returned by PAL when opening or creating resources. The basic data structure of a PAL handle is defined as follows:

    typedef union pal_handle {
        struct {
            PAL_IDX type;
            PAL_REF ref;
            PAL_FLG flags;
        } __in;
        (Other resource-specific definitions)
    } PAL_HANDLE;

As shown above, a PAL handle is usually defined as a _union_ data type that contain different subtypes that represent each resources such as files, directories, pipes or sockets. The actual memory allocated for the PAL handles may be variable-sized. 

#### Numbers and Flags

_PAL_NUM_ and _PAL_FLG_ represent the integers used for numbers and flags. On x86_64, they are defined as follows:

    typedef unsigned long PAL_NUM;
    typedef unsigned int  PAL_FLG;
  
#### Pointers, Buffers and Strings

_PAL_PTR_, _PAL_BUF_ and _PAL_STR_ represent the pointers that point to memory, buffers and strings.  On x86_64, they are defined as follows:

    typedef const char *  PAL_STR;
    typedef const void *  PAL_PTR;
    typedef void *        PAL_BUF;

#### Boolean Values

_PAL_BOL_ represents the boolean values that will solely contain either _True_ or _False_. This data type is commonly used as the return values of many PAL APIs to determine whether the call has succeeded. The value of _PAL_BOL_ could be either _PAL_TRUE_ or _PAL_FALSE_. On x86_64, they are defined as follows:

    typedef bool          PAL_BOL;
 
### Graphene Control Block

The control block in Graphene is a structure that provides static information of the current process and its host. It is also a dynamic symbol that will be linked by library OSes and resolved at runtime. Sometimes, for the flexibility or the convenience of dynamic resolution, the address of the control block may be resolved by a function (_pal_control_addr()_).

The members of Graphene control block are defined as follows:

    typedef struct {
        PAL_HANDLE manifest_handle;    /* program manifest */
        PAL_STR executable;            /* string for executable name */
        /* address where executable is loaded */
        PAL_BUF executable_begin;
        PAL_BUF executable_end;
        /* address where PAL is loaded */
        PAL_BUF library_begin;
        PAL_BUF library_end;
        PAL_NUM pagesize;/* host page size */
        PAL_NUM alloc_align;           /* host allocation alignment */
        PAL_HANDLE parent_process;     /* handle of parent process */
        PAL_HANDLE first_thread;       /* handle of first thread */
        PAL_HANDLE debug_stream;       /* debug stream */
        PAL_HANDLE broadcast_stream;   /* broadcast RPC stream */
    } PAL_CONTROL;

## PAL APIs



