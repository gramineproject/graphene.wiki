## Running LMBench in Graphene

The LMBench source and scripts are stored in directory `LibOS/shim/test/apps/lmbench` inside the source tree. Many convenient commands are written in the Makefile inside the directory. The following steps will compile and run LMBench in native environment and Graphene Library OS.

    cd LibOS/shim/test/apps/lmbench
    make        # compile source of lmbench and set up manifests as target of graphene tests

    make config-native       # set up config file for native test
    make config-graphene     # set up config file for graphene test, it will be the same setting as the native test

    make test-native         # run the whole package in native environment
    make test-graphene       # run the whole package in graphene library OS

The result of native runs can be found in `lmbench-2.5/results/linux`. The result of graphene runs can be found in `lmbench-2.5/results/graphene`. The file with the largest number as suffix will be the latest output. Sometimes, for debugging purpose, you may want to test each LMBench test individually. For doing that, you may run the following commands:

    cd LibOS/shim/test/apps/lmbench
    cd lmbench-2.5/bin/linux/
    ./lat_syscall null        # run the specific test, for example, lat_syscall
    cd ../graphene
    ./lat_syscall null        # the lat_syscall file in lmbench-2.5/bin/graphene directory is actually a manifest file with shebang

To run the tcp and udp latency tests:

     lat_udp -s         # starts a server
     lat_udp 127.0.0.1  # starts a client
     lat_udp -127.0.0.1 # kills the server

## Running GCC in Graphene

In graphene we prepare several C/C++ source file to test the performance of file IO. Usually the native GCC and LD (linker) is used to compile the source code. The scripts and tested source files can be found in `LibOS/shim/test/apps/gcc`. The source files includes:

* `helloworld.c`: an extremely small source file
* `gzip.c`: an larger real-world application
* `oggenc.m.c`: even larger, linked with libm.so
* `single-gcc.c`: merge all gcc codes into a extremely huge source file. used as stress test.

To test compiling those source file, first prepare gcc manifest to compile the program:

    cd LibOS/shim/test/apps/gcc
    make

To run all the tests, including native runs and graphene runs, use the following commands:

    make test

This should be sufficient - there is not a very good reason to build your own gcc, unless you are in the mood for some real character building. The instructions below are not very complete, so anyone brave/foolish should feel free to update them.

In the case that you want to test a locally built gcc than the native gcc in the system, run the following command and replace the manifests:

    make gcc-local
    mv gcc-local.manifest gcc.manifest
    mv g++-local.manifest g++.manifest

Building gcc requires a few libraries:

* `gmp`: GNU Multiple Precision Arithmetic Library
* `mpfr`: GNU Multiple-precision floating-point rounding library
* `mpc`: the GNU Multiple-precision C library

## Running Lighttpd in Graphene

Lighttpd can be used to test tcp latency and throughput of Graphene Library OS, in either single-threaded or multi-threaded environment. The scripts and source codes for Lighttpd can be found in `LibOS/shim/test/apps/lighttpd`. To compile the code base of Lighttpd that can be potentially used, run the following command:

    cd LibOS/shim/test/apps/lighttpd
    make

The building command will not only compile the source code, but build up manifests for Graphene, config file for Lighttpd, and test html files. We prepare the following test html files so far:

* html/oscar-web: a snapshot of [OSCAR website](http://www.oscar.cs.stonybrook.edu) with php support
* html/oscar-web-static: a snapshot of [OSCAR website](http://www.oscar.cs.stonybrook.edu) without php support
* html/random/*.html: random file (non-html) created into different sizes

The server should be started manually, and tested by running apache bench from a remote client. To start the http server either in native runs or graphene runs, run the following commands:

`make start-native-server` or `make start-graphene-server`.

To start the server in multi-threaded environment, run the following commands:

`make start-multithreaded-native-serve` and `make start-multithreaded-graphene-server`.


To actually test, you should use _ApacheBench_. _ApacheBench(ab)_ is an http client which can sit/run from any machine. When we benchmark lighttpd on Graphene, provided web server on Graphene is visible outside the host, one must be able to use ab from any of the lab machines. ab provides multiple options like the number of http requests, number of concurrent requests, silent mode, time delay between requests. The Ubuntu/Debian package is `apache2-utils`.

To test Lighttpd server with _ApacheBench_, first we need to start to Lighttpd server as above. There is a script run-apachebench.sh that takes two arguments: ip and port. It runs 10,000 requests (-n 10000) with 1, 2, 3, 4, and 5 maximum outstanding requests (-n 1...5). The results are saved into the same directory, and all previous output files are overwritten.

    make start-graphene-server
    ./run-apachebench.sh <ip> <port>
    # which internally calls:
    #   ab -k -n 100000 -c [25:200] -t 10 http://ip:port/random/100.1.html

## Running Apache in Graphene

Apache is a commercial-class web server that can be used to test tcp latency and throughput of Graphene Library OS. The scripts and source codes for Lighttpd can be found in `LibOS/shim/test/apps/apache`. To compile the code base of Apache and PHP module that can be potentially used, run the following command:

    cd LibOS/shim/test/apps/apache
    make

The building command will not only compile the source code, but build up manifests for Graphene, config file for Apache, and test html files (as described in the [[lighttpd section|Run applications in Graphene#Running Lighttpd in Graphene]]).

The server could be started manually by using the following commands:

`make start-native-server` or `make start-graphene-server`.

By default, the Apache web server is configured to run with 4 preforked worker processes, and has PHP support enabled.

To test Apache server with _ApacheBench_, first we need to start to Apache server as above. Run the same script to test with ApacheBench:

    make start-graphene-server
    ./run-apachebench.sh <ip> <port>
    # which internally calls:
    #   ab -k -n 100000 -c [25:200] -t 10 http://ip:port/random/100.1.html

## Running Busybox in Graphene

Busybox is a standalone shell including general-purpose system utilities. Running Busybox is a lot easier than running real shells such as Bash, beacuse: first, Busybox can use vfork instead of fork to create new processes. second, Busybox can call itselves as any of the utilities it includes, no need for calling some othe binaries. The scripts and source code for Busybox is store in `LibOS/shim/apps/busybox`. To build the source code with proper manifest, simple run the following commands:

    cd Shim/shim/test/apps/busybox
    make

To run busybox, either to run a shell or a utility, you may directly run busybox.manifest built in the directory as a script. For example:

    ./busybox.manifest sh (to run a shell)

or

    ./busybox.manfest ls -l (to list local directory)

## Running Bash in Graphene


## Running GNU Make in Graphene