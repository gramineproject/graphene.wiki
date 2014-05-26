The following is a list of system calls that are currently implemented. We will update the list when there is a major release.

#### System calls that are fully implemented

#### System calls that are partially implemented

* ioctl
* fcntl
   + Supported: Duplicate FDs (F_DUPFD/F_DUPFD_CLOEXEC), Set FD flags (F_GETFD/F_SETFD), Set file flags (F_GETFL/F_SETFL)
   + Unsupported: File locking (F_SETLK/F_SETLKW/F_GETLK)
* clone

#### System calls that may be implemented soon 