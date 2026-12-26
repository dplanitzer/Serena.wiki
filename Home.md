Welcome to the Serena wiki!

Serena OS is what you get when modern operating system design and implementation meets vintage hardware. Serena OS is built around a pervasive preemptive multi-tasking and multi-user kernel. The kernel features an object-oriented design and implementation to enable easy cross-platform support and to make it future-proof. It currently runs on Amiga systems with a 68020 or better CPU installed.

Serena OS is built around virtual processors and dispatch queues rather than threads. Dispatch queues are much easier to work with for application developers because you do not need to manually create, manage and destroy threads. Instead you simply focus on writing the function that should be executed concurrently. You then submit it to the dispatch queue and the queue takes care of all the details of making the concurrency happen. It automatically acquires and relinquishes virtual processors as needed and it provides powerful timing capabilities to execute a function at a certain time or after a delay. Dispatch queues also directly integrate with Serena's signal system which means that you can specify that a function should be executed on the dispatch queue in response to the arrival of a specific signal.

Serena OS supports signals similar to classic Amiga OS and somewhat similar to POSIX. A fundamental difference between Serena and POSIX signals is that signals in Serena OS do not interrupt system calls arbitrarily. You can send a signal to a process, a virtual processor or a virtual process group and the signal will be picked up by a `sig_wait()` call. Signals that are sent to a process are processed based on a disposition rule: either invoke default processing, terminate the process or route the signal to the virtual processor or virtual processor group. Another important difference between Serena and POSIX signals is that signals in Serena OS are a pure IPC mechanism - they are not used to represent CPU-level exceptions (e.g. memory access violations). CPU-level exceptions are handled by a separate exception mechanism in Serena OS.

The kernel features a dynamic object runtime system which is used to define and implement a large number of classes. The kernel is truly object-oriented and much more so than other kernels that have adopted C++ to implement their driver model. Objects in the Serena kernel are used to implement drivers, filesystems, filesystem containers and inodes. They are also used to implement handlers, which are the interface between the kernel user space API (KPI) and the in-kernel object that does the actual work.

The Serena OS kernel API is inspired by the POSIX API. "Inspired" because it is not a design goal of Serena OS to be a compliant POSIX implementation. Instead it adopts POSIX concepts and APIs wherever it makes sense for Serena OS to simplify porting of existing software and as long as they do not conflict with Serena OS' core design goals.

Serena comes with the SerenaFS filesystem which supports POSIX-style permissions and user and group ownership information.

Here is a list of quick links to topics that may be of interest to you to get going with the OS, SDK and how to write and build your own apps for Serena OS:

* The [hardware](https://github.com/dplanitzer/Serena/wiki/Supported-Hardware) that Serena OS supports and how to configure an emulator
* [Building](https://github.com/dplanitzer/Serena/wiki/Building-Serena-OS-and-SDK) the OS and SDK
* Adding a command line tool or library to the OS with the [CMake build system](https://github.com/dplanitzer/Serena/wiki/Working-with-the-CMake-Build-System)
* [Running](https://github.com/dplanitzer/Serena/wiki/Running-Serena-OS) the OS
* [Troubleshooting](https://github.com/dplanitzer/Serena/wiki/Troubleshooting) boot issues and crashes
* What happens when a user [logs in](https://github.com/dplanitzer/Serena/wiki/Login-Flow) and out
* Working with the [Serena Shell](https://github.com/dplanitzer/Serena/wiki/The-Serena-Shell)
* Using the [SDK](https://github.com/dplanitzer/Serena/wiki/Using-the-SDK-to-Develop-Apps-for-Serena-OS) to build an app for Serena OS
* Which C and POSIX functions [libc](https://github.com/dplanitzer/Serena/wiki/Libc-Standards-Conformance) and [libm](https://github.com/dplanitzer/Serena/wiki/Libm-Standards-Conformance) support
