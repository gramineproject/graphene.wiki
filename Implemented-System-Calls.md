The following is a list of system calls that are currently implemented. We will update the list when there is a major release.

#### System calls that are fully implemented

#### System calls that are partially implemented

* ioctl

   Currently only FIONREAD is supported for the ioctl system call.

* fcntl
   + Supported: Duplicate FDs (F_DUPFD/F_DUPFD_CLOEXEC), Set FD flags (F_GETFD/F_SETFD), Set file flags (F_GETFL/F_SETFL)
   + Unsupported: File locking (F_SETLK/F_SETLKW/F_GETLK)
* clone

   The Linux clone system call is ubiquitously used for creation of processes and threads. However, in Graphene, we only use the clone system call for thread creation. Process creation are implemented as the fork system call. In practice, it is quite rare for applications to use methods that are not forking to create processes.

   The namespace options for the clone system calls (CLONE_FS, CLONE_NEWIPC, CLONE_NEWNET, etc) are currently not supported.