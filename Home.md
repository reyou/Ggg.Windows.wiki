### How debugger works
* http://www.alexonlinux.com/how-debugger-works

**Actual debugging requires operating system kernel support and here’s why**. Think about it. We’re living in a world where **one process reading memory belonging to another process is a serious security vulnerability**. Yet, when debugging a program, we would like to access a memory that is part of debugged process’s (**debuggee**) memory space, from debugger process. It is a bit of a problem, isn’t it? We could, of course, try somehow to use same memory space for both debugger and debuggee, but then what if debuggee itself creates processes. **This really complicates things**.

**Debugger support has to be part of the operating system kernel**. Kernel **able to read and write memory** that belongs to each and every process in the system. Furthermore, as long as process is not running, kernel can see value of its registers and debugger have to be able to know values of the debuggee registers. Otherwise it won’t be able to tell you where the debuggee has stopped (when we pressed CTRL-C in gdb for instance).

Hence the debugger has to tell the kernel that it is going to debug certain process and kernel has to either **permit or deny this request**. Therefore, **we need** an ability to tell the kernel that certain process is a debugger and it is about to debug other process. Also **we need** an ability to query and set values from debuggee’s memory space. And **we need** an ability to query and set values of the debuggee’s registers, when it stops.

Linux provides single system call named **ptrace**() (defined in sys/ptrace.h), which allows to do all these operations and much more.

#### how do we stop the debuggee and let debugger do its thing?
**debuggee**: the process that is **being debugged**  

Operating system does that for us **using signals**. Actually, operating system notifies us, the debugger, about all kinds of events that occur in debuggee and it does all that with signals. This includes the “debuggee is ready to shoot” signal. In particular, if we attach to existing process it receives SIGSTOP and we receive SIGCHLD once it actually stops. If we spawn a new process and it did ptrace( PTRACE_TRACEME ) it will receive SIGTRAP signal once it attempts to exec() or execve(). We will be notified with SIGCHLD about this, of course.

**There are several ways to place breakpoints**. The most widely used is the INT 3 instruction. It is a single byte operation code instruction that once reached by CPU, tells it to call **special breakpoint interrupt handler**, provided by operating system during its initialization. Since INT 3 instruction operation code is so small, we can safely substitute any instruction with it. Once operating system’s interrupt handler called, it figures what process reached a breakpoint and notifies it and **its debugging process via signals**.

***
### System Requirements
![](https://i.imgur.com/ZOmHMe8.png)

### Hosts file location
[file:///C:/Windows/System32/drivers/etc/hosts](file:///C:/Windows/System32/drivers/etc/hosts)
***
