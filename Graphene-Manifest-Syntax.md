### Basic Syntax

A manifest file is a binary-specific configuration file that specifies the environment and resources of a Graphene library OS instance. A manifest file must be a plaintext file, with configuration entries separated by _line breaks_. Each configuration entries must be in the following format: _(Spaces/Tabs before the first key and before/after the equal mark are ignored.)_

    [Key][.Key][.Key] = [Value]

Comments can be inlined in a manifest, by preceding them with a _sharp sign (#)_. Any texts behind a _sharp sign (#)_ will be considered part of a comment and be discarded while loading the manifest file.

### Loader-related (required by PAL)

#### Executable (REQUIRED)
    loader.exec=[URI]
This syntax specifies the executable to be loaded into the library OS. The executable must be an ELF-format binary, with a defined entry point to start its execution.

#### Preloaded libraries (REQUIRED)
    loader.preload=[URI][,URI]...
This syntax specifies the libraries to be preloaded before loading the executable. The URI of the libraries will be separated by _commas(,)_. The libraries must be ELF-format binaries, and may or may not have a defined entry point. If the libraries have their entry points, the entry points will be executed before jumping to the entry point of the executable, in the order as they are listed.  

#### Executable name
    loader.execname=[STRING]
This syntax specifies the executable name given as the first argument to the binaries (the executable and preloaded libraries). If the executable name is not specified in the manifest, PAL will use the URI of the executable or manifest as the first argument when executing the executable. In some circumstance, the executable name has to be specified so the binaries can re-execute the executable or determine their functionalities. 

#### Environment variables
    loader.env.[ENVIRON]=[VALUE]
By default, the environment variables on the host will be passed to the binaries in the library OSes. This syntax specifies the environment variable values that are customized for the library OSes. This syntax can be used for multiple times to specify more than one environment variables, and the environment variables can be deleted by giving a empty value.  

#### Debug Type (DEFAULT:none)
    loader.debug_type=[none|inline]
This syntax specifies the debug option while executing the library OSes. If the debug type is _none_, no debug output will be printed to the screen. If the debug type is _inline_, a dmesg-like debug output will be printed inlined with standard output.

#### System redirection symbol
    loader.syscall_symbol=[SYMBOL NAME]
This syntax specifies the ELF dynamic symbol name in preloaded libraries to redirect system calls directly made by the executables. Graphene does not allow executables to make direct system calls to the host kernel because of the security concerns. By default, any direct system calls made by using inline assembly code in the executable will be rejected by _Seccomp filter_ installed in the host. However, for better compatibility, the host can also redirect the system call numbers and arguments to a given symbol inside the library OSes. 

### System-related (required by LibOS)

#### Stack size
    sys.stack.size=[# of bytes]
This syntax specifies the stack size of the first thread in each Graphene process. The default value of stack size is determined by the library OSes.

#### Program break size
    sys.brk.size=[# of bytes]
This syntax specifies the program break (_brk_) size in each Graphene process. The default value of program break size is determined by the library OSes.

#### Enable checkpointing at interruption
    sys.ask_for_checkpoint=1
This syntax enables the checkpointing feature, which will be triggered when interruption is sent to a Graphene instance.

### FS-related (required by LibOS and reference monitor)

#### Initial working directory
    fs.start_dir=[PATH]
This syntax specifies the initial working directory when the library OS starts.

#### Primary FS (REQUIRE if reference monitor is used)
    fs.mount.root.type=[chroot|...]
    fs.mount.root.uri=[URI]
This syntax specifies how the primary FS should be mounted in the library OSes. The available FS types are determined by the library OSes, and the URI will be interpreted according to the FS. For example, a _chroot_ FS will mount a directory or file on the host (as the URI) to a path inside the library OS ("/" for primary FS). If no primary FS is given in the manifest file, the library OS will mount the directory where the loader (_libpal.so_) starts running as the primary FS.

#### Console device
    fs.mount.tty.type=[chroot|...]
    fs.mount.tty.uri=[URI]
This syntax specifies how the console device is determined. Mostly we use _chroot_ FS to mount _dev:tty_ as the console device.

#### Other FSes (REQUIRED)
    fs.mount.other.[identifier].path=[PATH]
    fs.mount.other.[identifier].type=[chroot|...]
    fs.mount.other.[identifier].uri=[URI]
This syntax specifies how the other FSes are mounted inside the library OSes. This syntax is almost required for all binaries, because the GNU Library C must be at least mounted somewhere in the library OSes.

### Network-related (required by LibOS and reference monitor)

#### Allowed network connection
    net.rules.[identifier]=[local address]:[local port[-local port]]:[remote address]:[remote port[-remote port]]
This syntax specifies the network rules for creating connection or binding on local interfaces. Local/remote addresses may be IPv4 or IPv6 addresses, and local/remote ports can be one single port number or a port range. Any of the addresses or ports can be empty to indicate _ANY_ address or port.

#### Port rebasing on localhost
    net.rebase_on_lo=[NUM]
This syntax specifies how local port numbers are rebased. For example, if local port numbers are rebased by 8000, a _port 80_ will be rebased as _port 8080_ on the host. This option will not affect remote port numbers. 