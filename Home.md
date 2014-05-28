### What is Graphene library OS?

**Graphene library OS** is a project to provide lightweight guest OSes with support for Linux multi-process applications. Comparable to virtual machines, Graphene runs applications in an isolated environment, with virtualization benefits such as guest customization, platform independence and migration. The work is published in the proceeding of [Eurosys 2014](http://www.oscar.cs.stonybrook.edu/papers/files/tsai14graphene.pdf).

### What is the prerequisite of running my applications in Graphene?

Graphene is currently run on top of AMD64 Linux. We've tested it on 64-bit Ubuntu Linux 12.04 (both Server and Desktop versions). Other distributions of 64-bit Linux may potentially work, but the result is not guaranteed. If you have any problem building/running Graphene on top of other Linux hosts, please contact us. 

To compile Graphene library OS, the following packages are required:
* Build-essential
* Autoconf
* Gawk

Graphene has implemented about one third of Linux system calls. Before running any applications, you must confirm if every system call used by the executables and libraries linked is supported, or at least not affecting the functionality of the application if the system call is returned with error code **ENOSYS**. Here is a list of all [[Implemented System Calls]].

### How to build and run Graphene library OS?

#### Obtaining source code

#### Building Graphene

#### Start an application in the Graphene Library OS

### How do I contribute to the project? 


