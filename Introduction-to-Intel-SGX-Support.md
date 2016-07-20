## What is Intel SGX?

SGX (Software Guard Extenstion) is a new feature of the latest Intel CPUs. According to <https://github.com/ayeks/SGX-hardware>, SGX is available in CPUs that are launched after October 1st, 2015.

Intel SGX is designed to protection critical applications against potentially malicious system stack, from the operating systems to hardware (CPU itself excluded). SGX creates a hardware encrypted memory region (so-called **enclaves**) from the protected applications, that neither compromised operating systems, nor hardware attack such as **cold-boot attack** can retrieve the application secrets.

## Why use Graphene Library OS for Intel SGX?

Porting applications to Intel SGX platform can be cumbersome. To secure an application with SGX, developers must recompile the application executable with the Intel SDK (Linux SDK: <https://github.com/01org/linux-sgx>). Moreover, the secured applications have _no_ access to any OS features, such as opening a file, creating a network connection, or cloning a thread. For any interaction with the host, developers must define untrusted interfaces that the secure applications can call to leave the enclaves.

Graphene Library OS provides the OS features needed by the applications, right inside the SGX enclaves. To secure any applications, developers can directly load native, unmodified binaries into enclaves, with minimal porting efforts. Graphene Library OS provides signing tool to sign all binaries that are loaded into the enclaves, just like the Intel SGX SDK.

## How to build Graphene Library OS with Intel SGX Support?

### Prerequisite

### On Developers' Side

To build Graphene Library OS with Intel SGX support, simply run `make SGX=1` instead of `make`. `DEBUG=1` can be used to build with debug symbols. Using `make SGX=1` in the test or regression directory will automatically generate the enclave
signatures (in .sig files).

A 3072-bit RSA private key (PEM format) is required for signing the enclaves. The default enclave key is supposed to be placed in `host/Linux-SGX/signer/enclave-key.pem`, or can be specified through environment variable `SGX_ENCLAVE_KEY when building Graphene with Intel SGX support. If you don't have a private key, create it with the following command:

    openssl genrsa -3 -out enclave-key.pem 3072

After signing the enclaves, users may ship the application files with the built Graphene Library OS, along with a SGX-specific manifest (`.manifest.sgx` files) and the signatures, to the Intel SGX-enanled hosts. The Intel SGX Linux SDK is required for running Graphene Library OS. Download and install the SDK from the official Intel github repositories: <https://github.com/01org/linux-sgx> and <https://github.com/01org/linux-sgx-driver>

A Linux driver must be installed before runing Graphene Library OS in enclaves. Simply run the following command to build the driver:

    cd Pal/src/host/Linux-SGX/sgx-driver
    make
    (The console will be prompted to ask for the path of Intel SGX driver code)
    sudo ./load.sh

### On Untrusted Hosts' Side

Finally generating the runtime enclave tokens by running "make SGX_RUN=1".