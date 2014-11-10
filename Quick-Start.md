## Quick Start without Reference Monitor

If you simply want to run Graphene without rebuilding the host kernel, try the following steps:

Please make sure your platform is Ubuntu 12.04 (x86_64), and your kernel version is not newer than 3.5.

### 1. build PAL

    cd Pal/src
    make

### 2. build and install Bulk Copy kernel module

    cd Pal/ipc/linux
    make
    sudo ./load.sh

### 3. build the library OS

    cd LibOS
    make

### 4. Run a helloworld program

    cd LibOS/shim/test/native
    make
    ./libpal.so helloworld

