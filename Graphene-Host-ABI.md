## What is Graphene Host ABI

Graphene Host ABI is the interface used by Graphene library OS to interact with its hosts. It is translated into the hosts' native ABI (e.g. system calls for UNIX), by a layer called PAL (platform adaption layer). A PAL not only exports a set of APIs (PAL APIs) that can be called by the library OS, but also act as the loader that bootstraps the library OS. The design of Graphene Host ABI strictly follows three primary principles, to guarantee functionality, security, and platform compatibility:  

* The host ABI must be stateless.
* The host ABI must be a narrowed interface to reduce the attack surface.
* The host ABI must be generic and independent from the native ABI on the hosts.

Most of Graphene Host ABI are adapted from _Drawbridge_ library OS.

## PAL as Loader

## Data Types and Variables

## PAL APIs



