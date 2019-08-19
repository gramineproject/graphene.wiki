## What is Graphene library OS?

**Graphene library OS** is a project to provide lightweight guest OSes with support for Linux multi-process applications. Comparable to virtual machines, Graphene runs applications in an isolated environment, with virtualization benefits such as guest customization, platform independence and migration. The work is published in the proceeding of [Eurosys 2014](https://oscarlab.github.io/papers/tsai14graphene.pdf).

Graphene Library OS can support running Linux applications with the latest **Intel SGX (Software Guard Extension)** technologies. With Intel SGX, applications are secured in hardware-encrypted memory regions (so called **enclaves**), and no malicious software stack or hardware attack such as cold-boot attack can retrieve the application secret. Graphene Library OS can support native application to run in enclaves, without the porting efforts that developers usually have to pay. For more information, see [[Introduction to Intel SGX Support]].

## What is the prerequisite of running my applications in Graphene?

Graphene Library OS currently only works on x86_64 architecture. Graphene Library OS is tested to be compiling and running on Ubuntu 14.04/16.04 (both server and desktop version), along with Linux kernel 3.5/3.14/4.4. We recommend to build and install Graphene with the same host platform. Other distributions of 64-bit Linux can potentially, but the result is not guaranteed. If you find Graphene not working on other distributions, please contact us with a detailed bug report.

To install the prerequisites of Graphene on Ubuntu, run the following command:

    sudo apt-get install -y build-essential autoconf gawk bison

For building Graphene for SGX, run the following command in addition:

    sudo apt-get install -y python-protobuf

To run unit tests locally, you also need the python3-pytest package:

    sudo apt-get install -y python3-pytest

## How to build and run Graphene library OS?

Here is a [[Quick Start]] instruction for how to build and run Graphene with minimal commands.

### Obtaining source code

Graphene can be obtained on _github_. Use the following command to check out the code:

`git clone https://github.com/oscarlab/graphene.git`

### Building Graphene

To build the system, simply run the following commands in the root of the source tree:

    git submodule update --init -- Pal/src/host/Linux-SGX/sgx-driver/
    make

Each part of Graphene can be built separately in the subdirectories.

To build Graphene library OS with debug symbols, run ``make DEBUG=1`` instead of ``make``. You may have to run ``make clean`` first if you have previously compiled the source code. To specify custom mirrors for downloading the GLIBC source, use ``GLIBC_MIRRORS=...`` when running ``make``.

To build with ``-Werror``, run ``make WERROR=1``.


Currently, Graphene has implemented close to [[half of the Linux system calls|Implemented System Calls]]. Before running any application, you must confirm if every system call required by the application executables and libraries is supported, or at least does not affect the functionality of the application if the system call is returned with error code **ENOSYS**.

### What are the other hosts that Graphene can run on top of?

Graphene Library OS can run Linux applications on top of any hosts that Graphene Library OS has been ported to. Porting Graphene Library OS to a new host requires implementing the [[PAL Host ABI]] using the host ABI. Currently, we have ported Graphene Library OS to **64-bit FreeBSD** and **64-bit Linux with Intel SGX**. More supported hosts are expected in the future. 




### Run an application in the Graphene Library OS

Graphene library OS uses PAL as a loader to bootstrap an application in the library OS. To start Graphene, PAL will have to be run as an executable, with the name of the program, and a "manifest file" given from the command line. Graphene provides three options for specifying the programs and manifest files:

    option 1: (automatic manifest)
    [PATH_TO_Runtime]/pal_loader [PROGRAM] [ARGUMENTS]...
    (Manifest file: "[PROGRAM].manifest" or "manifest")

    option 2: (given manifest)
    [PATH_TO_Runtime]/pal_loader [MANIFEST] [ARGUMENTS]...

    option 3: (manifest as a script)
    [PATH_TO_MANIFEST]/[MANIFEST] [ARGUMENTS]...
    (Manifest must have "#![PATH_TO_PAL]/libpal.so" as the first line)

Although manifest files are optional for Graphene, running an application usually requires some minimal configuration in its manifest file. A sensible manifest file will include paths to the library OS and GNU library C, environment variables such as `LD_LIBRARY_PATH`, file systems to be mounted, and isolation rules to be enforced in the reference monitor.

Here is an example of manifest files:

    loader.preload = file:LibOS/shim/src/libsysdb.so
    loader.env.LDL_LIBRAY_PATH = /lib

    fs.mount.libc.type = chroot
    fs.mount.libc.path = /lib
    fs.mount.libc.uri = file:LibOS/build

More examples can be found in the test directories (`LibOS/shim/test`). We have also tested several commercial applications such as GCC, Bash and Apache, and the manifest files that bootstrap them in Graphene are provided in the individual directories.

For the full documentation of the Graphene manifest syntax, please see this page: [[Manifest Syntax]].

More details of running tested/benchmarked applications in Graphene, please see this page: [[Run Applications in Graphene]].

## How do I contribute to the project? 

Some documentation that might be helpful:

* [[PAL Host ABI]]
* [[Port Graphene PAL to Other hosts]]

## How to contact the maintainers?

For any questions or bug reports, please send an email to support@graphene-project.io
or post an issue on our github repository: https://github.com/oscarlab/graphene/issues

