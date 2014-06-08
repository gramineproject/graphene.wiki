## What is Graphene Host ABI

Graphene Host ABI is the interface used by Graphene library OS to interact with its hosts. It is translated into the hosts' native ABI (e.g. system calls for UNIX), by a layer called PAL (platform adaption layer). A PAL not only exports a set of APIs (PAL APIs) that can be called by the library OS, but also act as the loader that bootstraps the library OS. The design of Graphene Host ABI strictly follows three primary principles, to guarantee functionality, security, and platform compatibility:  

* The host ABI must be stateless.
* The host ABI must be a narrowed interface to reduce the attack surface.
* The host ABI must be generic and independent from the native ABI on the hosts.

Most of Graphene Host ABI are adapted from _Drawbridge_ library OS.

## PAL as Loader

Regardless of the actual implementation, we require PAL to be able to load ELF-format binaries as executables or dynamic libraries, and perform the necessary dynamic relocation. PAL will need to look up all unresolved symbols in loaded binaries, and resolve the ones matching the name of PAL APIs (_Important!!!_). PAL does not and will not resolve other unresolved symbols, so the loaded libraries and executables must resolve them afterward. 

After loading the binaries, PAL needs to load and interpret the manifest files. The manifest syntax will be described in [[Graphene Manifest Syntax]].

After PAL fully initialized the process, it will jump to the entry points of libraries and/or executables to start the execution. When jumping to the entry points, the arguments, environment variables and auxiliary vectors must be pushed to the stack as the UNIX calling convention.
 
## Data Types and Variables

## PAL APIs



