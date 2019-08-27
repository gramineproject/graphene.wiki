The following quick start instruction does not include the step of running Graphene with sandboxing (EXPERIMENTAL).

### 1. Clone the Graphene repository

    git clone https://github.com/oscarlab/graphene.git

### 2. build Graphene

    cd graphene
    make

### 4. Run the Hellow World program

    cd LibOS/shim/test/native
    make
    ./pal_loader helloworld

### 5. Test with an application (example: LMBench)

    cd ..
    git submodule update --init apps
    cd apps/lmbench
    make
    cd lmbench-2.5/bin/linux
    ./pal_loader lat_syscall null
    ./pal_loader lat_syscall open
    ./pal_loader lat_syscall read
    ./pal_loader lat_proc fork