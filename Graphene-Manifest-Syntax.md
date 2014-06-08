### Basic Syntax

### Loader-related (required by PAL)

    loader.exec=[URI]

#### Executable (REQUIRED)
This syntax specifies the executable to be loaded into the library OS. The executable must be an ELF-format binary, with a defined entry point to start its execution.

    loader.preload=[URI][,URI]...

#### Preloaded libraries (REQUIRED)
This syntax specifies the libraries to be preloaded before loading the executable. The URI of the libraries will be separated by _commas(,)_. The libraries must be ELF-format binaries, and may or may not have a defined entry point. If the libraries have their entry points, the entry points will be executed before jumping to the entry point of the executable, in the order as they are listed.  

    loader.execname=[STRING]

#### Executable name
This syntax specifies the executable name given as the first argument to the binaries (the executable and preloaded libraries). If the executable name is not specified in the manifest, PAL will use the URI of the executable or manifest as the first argument when executing the executable. In some circumstance, the executable name has to be specified so the binaries can re-execute the executable or determine their functionalities. 

    loader.env.[ENVIRON]=[VALUE]

#### Environment variables
By default, the environment variables on the host will be passed to the binaries in the library OSes. This syntax specifies the environment variable values that are customized for the library OSes. This syntax can be used for multiple times to specify more than one environment variables, and the environment variables can be deleted by giving a empty value.  

    loader.debug_type=[none|inline]

#### Debug Type (DEFAULT:none)
This syntax specifies the debug option while executing the library OSes. If the debug type is _none_, no debug output will be printed to the screen. If the debug type is _inline_, a dmesg-like debug output will be printed inlined with standard output.

    loader.syscall_symbol=[SYMBOL NAME]

#### System redirection symbol
This syntax specifies the ELF dynamic symbol name in preloaded libraries to redirect system calls directly made by the executables. Graphene does not allow executables to make direct system calls to the host kernel because of the security concerns. By default, any direct system calls made by using inline assembly code in the executable will be rejected by _Seccomp filter_ installed in the host. However, for better compatibility, the host can also redirect the system call numbers and arguments to a given symbol inside the library OSes. 

### System-related (required by LibOS)

=== FS-related (required by LibOS and reference monitor) ===

=== Network-related (required by LibOS and reference monitor) ===