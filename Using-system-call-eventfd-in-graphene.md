# Two categories for Eventfd Usages listed below:
1. For Inter-process communication, between processes or threads within a process, similar to pipes.
2. Eventfd can also be used by linux kernel to signal user-space applications.
Refer to man-page for eventfd for more details.

# Details on Implementation:
At LibOS level, new fs/eventfd added, to support fs calls on eventfd.
At PAL level, added db_eventfd.c, to route eventfd calls to host kernel
using ocalls. Polling on group of eventfds, works fine.

# TODOs for eventfd:
1. Support for flag->EFD_SEMAPHORE needs to be tested.
2. Fork. After a fork, child process not able to use eventfd. Under investigation.

# Test code for eventfd in graphene:
Test application->eventfd_test.c under LibOS/shim/test/regression
The above test code has examples, for simple usages such as IPC using eventfd.

# Description on how to support second usage in Graphene.
In order to support the second usage(where linux kernel can signal an user-space application that is waiting (E.g polling) on eventfd), user needs to patch LibOS (to intercept custom IOCTLs), more details below.
The LibOS patch is not generic, and not expected to be merged in graphene baseline.

_Note: To support similar usage, outside of graphene, when app creates new eventfd, it receives host system's eventfd, app can then use custom IOCTL to send host eventfd to a kernel driver, which can then signal the host eventfd.([stack-overflow Link](https://stackoverflow.com/a/13615599))_

This WIKI page is primarily written to explain how this second usage can be supported, using sample
user-space application, sample kernel driver and custom changes in Graphene's LibOS to intercept custom IOCTL sent by user-space app.
* User-space application(test-ioctl.c), creates new eventfd. In this step, LibOS invokes PAL, and PAL does OCALL to create host-eventfd. Host-eventfd is stored in PAL's handle.
* LibOS returns virtual eventfd to app.
* User-app polls on this virtual-eventfd.
* In order for kernel to signal eventfd, app needs to send the host-eventfd to kernel module.
* In graphene design, app only gets virtual eventfd (similar to other file descriptors for other system calls).
* In this case we have a sample kernel module(main.c under ioctl_dummy_driver directory), which
* can process IOCTL that is used by app to send eventfd.
* In our case, app only has virtual-eventfd(returned by LibOS).
* In order to support this usage, when app sends this virtual-eventfd using IOCTL to kernel module, LibOS can be patched with support to intercept this IOCTL, and replace the virtual eventfd, with the host-eventfd.
* So finally when kernel module receives the IOCTL, it will have the host-eventfd.
* Kernel module will signal host eventfd, which unblocks user-app that is polling on the eventfd.

All above sample changes, have been uploaded under this branch->https://github.com/sudharkrish/graphene/tree/sudharkrish/ioctl-passthrough-eventfd

# Steps on how to test the changes in the branch above(sudharkrish/ioctl-passthrough-eventfd):

## 1. Build graphene, with the changes in the branch->sudharkrish/ioctl-passthrough-eventfd.
Under main graphene folder:  
make -j 8 SGX=1 DEBUG=1  

## 2. Build the test ioctl driver
cd LibOS/shim/test/native/ioctl-dummy-driver/  
make  
sudo insmod dummy.ko  

## 3. Build test app under LibOS/shim/test/native folder
#Build all apps  
sudo make -j 8 SGX=1 sgx-tokens  
#Run test-ioctl app by passing hello as a test string.  
sudo SGX=1 ./pal_loader test-ioctl hello  
  
### In the test-ioctl app's log:
wrote hello to kernel  
Sending pid=1, efd=4 to driver  
Received pid=1, efd=20 to driver  
efd = 4, count: 1100, errno=0  
  
### In kernel dmesg log:
#dummy print is a just a test string sent by app to kernel, sanity test, nothing to do with eventfd.  
#For eventfd, in dmesg log, look for string->Incremented eventfd's counter.  
[  282.573421] dummy print: hello  
[  282.573596] dummy_efd pid=1, efd=20:  
[  282.573598] Incremented eventfd's counter  