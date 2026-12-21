A virtual processor represents an independent thread of execution. Virtual processors are similar to threads in traditional operating systems in the sense that they maintain CPU registers and a stack and that they allow for the parallel execution of code. However, they are different from threads in traditional operating systems in the sense that virtual processors have a much looser connection to the process to which they are assigned at any given time.

Note that virtual processors are also known as vcpus.

An application does not create a virtual processor explicitly. Instead it acquires one from the kernel when needed and it relinquishes it back to the kernel when it no longer needs it. The relationship between a process and a virtual processor is a transient one - an application does not indefinitely hold on to a virtual processor like applications have traditionally done with threads. Instead it acquires a virtual processor when needed, does its work and then relinquishes the virtual processor back to the kernel when not needed. A process does not hold on to a virtual processor indefinitely or let it sit there, wasting system resources while waiting and being blocked.

The kernel manages a global pool of virtual processors. This allows the kernel to quickly provide a virtual processor to an application when needed. The kernel itself creates and destroys virtual processors as it sees fit based on the global state of the system.

## Scheduling and Context Switching

Virtual processors are the basic unit of concurrency with which the scheduler and context switcher work. Each virtual processor saves the current state of the CPU while it is not running and it maintains a user and kernel stack. The user stack is exclusively used by user space code while the kernel stack is exclusively used by the kernel itself. The kernel stack is usually much smaller than the user stack since kernel code is generally not allowed to use recursion.

Every virtual processor is assigned to a quality of service class. The quality of service class controls the fundamental scheduling decisions. Additionally every virtual processor is assigned a priority. The priority is per quality of service class and it controls the relative importance of a virtual processor versus the other virtual processors in the same quality of service class. Quality of service classes are organized by level of importance. From highest to lowest importance the classes are:

* Realtime
* Urgent
* Interactive
* Utility
* Background

So for example, virtual processors in the realtime class receive much more preferential treatment compared to virtual processors in the background class. Preferential treatment here means, among other things, that realtime virtual processors are able to interrupt background virtual processors when they become runnable.

You can find more information about scheduling and context switching on the [Concurrency page](https://github.com/dplanitzer/Serena/wiki/Concurrency).

## Working with Virtual Processors

An application uses the `vcpu` functions in the C library to acquire, work with and relinquish virtual processors. However working with virtual processors this way is generally discouraged because it means that an application has to take care of a lot of low-level details by itself.

Instead, applications should use the `libdispatch` APIs whenever possible. Dispatch queues take care of a lot of the details of virtual processor management and, most importantly, they automatically and transparently acquire and relinquish virtual processors as needed. This enables application developers to focus on the high-level details of concurrency and scheduling work.

## Virtual Processor Groups

Every virtual processor belongs to a virtual processor group and each group is identified by a unique id. This id is unique with respect to the process that hosts the virtual processor group.

The first virtual processor that is acquired by a process is known as the "main" vcpu and it is assigned to the "main vcpu group". The ID of this group is defined by the `VCPUID_MAIN_GROUP` constant defined in the `vcpu.h` header file. Newly acquired vcpus are by default assigned to the `VCPUID_DEFAULT_GROUP` group if no explicit vcpu group id is specified at acquisition time.

A virtual processor group can be used as the target of a signal and you can send or broadcast a signal to a virtual processor group. Sending a signal to a virtual processor group means that the kernel will intelligently select a single vcpu in the group to deliver the signal to. Broadcasting, on the other hand, means that the kernel will send a copy of the signal to each member of the group.

## Acquiring and Relinquishing a Virtual Processor

You use the `vcpu_acquire()` function to acquire a vcpu. The following code snippet shows how to do this:

```
vcpu_attr_t attr;

vcpu_attr_init(&attr);
vcpu_attr_setqos(&attr, VCPU_QOS_INTERACTIVE, VCPU_PRI_NORMAL);

vcpu_t vcpu = vcpu_acquire((vcpu_func_t)my_func, my_arg, &attr);

vcpu_attr_destroy(&attr);
```

First, an attribute object is initialized that controls various aspects of how the vcpu will be acquired. The quality-of-service of a vcpu is by default configured to be Utility. The code above uses the `vcpu_attr_setqos()` function to select Interactive QoS mode. The newly acquired vcpu will be assigned to the default vcpu group. If this is not desired and the vcpu should be assigned to a different group instead, then the `vcpu_attr_setgroupid()` function can be used to specify the id of the desired group.

Right after acquisition the new vcpu will start executing the function `my_func` and it will pass the argument `my_arg` to this function. Once the function is done with its work and it no longer needs the vcpu it can relinquish it by either simply returning or by calling the `vcpu_relinquish_self()` function.

Acquiring and relinquishing vcpus by hand should be the exception and not the norm. Use the functions of the dispatch queue library `libdispatch` whenever possible to efficiently manage vcpu groups.
