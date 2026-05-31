Signals are the lowest level inter-process communication API offered by the Serena kernel. They can not carry any payload and there is only a limited set of them available. Currently 32 distinct signals are supported by the kernel.

Note that signals in Serena OS are quite different from other systems like Linux, FreeBSD, etc and they are much closer in their behavior to how signals work in systems like AmigaDOS and TRIPOS.

First, contrary to POSIX, Serena OS makes a clear distinction between signals as an IPC mechanism and CPU exceptions. The later are managed by a separate API. POSIX lumps those two things together into a single solution which makes working with signals harder than necessary and negatively impacts their performance.

Secondly, signals in Serena OS do not interrupt system calls and system calls remain undisturbed by the arrival of a signal. You wait for signals with the `sig_wait()` function or the higher-level dispatch queue signal monitor API `dispatch_item_on_signal()`.

Finally, Serena OS gives you explicit and precise control over how signals that are sent to your process are routed to a particular virtual processor or even virtual processor group.

## Signal Targets

The `sig_send()` API which is used to send a signal somewhere expects that you pass it a "signal target" in addition to the number of the signal to send. The signal target is used to identify the kind of entity that should receive a signal. Currently the following signal targets are supported:

* Virtual processor group
* Virtual process group ASAM
* Virtual processor
* Process
* Process children
* Parent of a process
* Process group
* Process session

The difference between the plain virtual processor group and the ASAM version is that the former represents all members of the virtual processor group while the later represents a single member of it that is intelligently selected by the kernel. Thus the former signal target allows you to efficiently broadcast a signal to all members of a vcpu group, while the later signal target allows you to efficiently send a signal to a single member in the group. The kernel selects a group member based on the goal to minimize context switching overhead and signal distribution latency.

The parent process signal target allows you to send a signal to your parent process without having to know the process id of the parent. This makes sending a signal to a parent process more convenient and efficient.

The process group and session targets allow you to broadcast a signal to those process collections easily.

## Routing Signals

There are fundamentally two different kinds of signalling operations: A process X signalling a process Y and a virtual processor A (or the kernel) signalling a virtual processor B. The first kind of signalling is also known as "external signalling" whereas the second kind of signalling is known as "internal signalling".

In the scenario where a signal is sent 'internally' between two different virtual processors living inside the same process or between the kernel and a virtual processor, things are simple and straight forward because the signal is from the start targeting a specific virtual processor or virtual processor group. Because of that signal delivery is very efficient and no security rules need to be enforced.

In the other case though, where a signal is generate by process X and sent to process Y, the question arises to which virtual processor or virtual processor group inside of process Y the signal should be delivered for consumption.

The answer to that question in Serena OS is that you explicitly specify the route for such a signal: you tell the system to which virtual processor or virtual processor group a signal should be routed that targets your process. You do this with the help of the `sig_route()` function. This way your application has explicit control over how process-level signals should be distributed inside your application. This also makes it easy to route a process-level signal to a serial or concurrent dispatch queue which will then automatically invoke a signal monitor when a signal is sent to the application.

Every signal is associated with a default route that the signal takes if no specific route is set up. The following table lists the supported signals and their default routes:

| Signal         | Routable | Default Action      | Description                           |
|----------------|----------|---------------------|---------------------------------------|
| SIG_FORCE_QUIT | No       | Terminate process   | Force terminates a process            |
| SIG_URGENT     | No       | Internal            | Used for internal purposes            |
| SIG_FORCE_STOP | No       | Stop process        | Force-suspends a process              |
| SIG_STOP       | Yes      | Stop process        | TTY: stop process                     |
| SIG_CONTINUE   | No       | Continue process    | TTY: continue process                 |
| SIG_CPU_LIMIT  | Yes      | Terminate process   | Process exceeded its CPU time limit   |
| SIG_LOGOUT     | Yes      | TBD                 | TBD                                   |
| SIG_QUIT       | Yes      | Terminate process   | TTY: terminate process                |
| SIG_INTERRUPT  | Yes      | None                | TTY: interrupt process                |
| SIG_CHILD      | Yes      | None                | Child process state change            |
| SIG_WIN_CHANGE | Yes      | None                | TTY: terminal screen size changed     |
| SIG_BKG_READ   | Yes      | Stop process        | TTY: background process tried to read from stdin |
| SIG_BKG_WRITE  | Yes      | Stop process        | TTY: background process tried to write to stdout |

All other signals are user signals that may be used for any purpose. User signals do not have any default action associated with them.

## Sending Signals

You send a signal to a specific virtual processor or virtual processor group inside your process or another process, process group or session with the `sig_send()` function.

## Receiving Signals

You receive a signal by invoking the `sig_wait()` function. This function takes a set of the signals that you want to wait for and it blocks until a signal has arrived or a timeout has occurred. It immediately returns if one of the desired signals is already pending when it is invoked.

`sig_wait()` returns at most one signal at a time. If more than one signal is pending then it picks the highest priority signal and returns it. You invoke the function again to receive the next lower priority signal.

Use the `sig_pending()` function to find out which signals are currently pending on a virtual processor. It returns a set of all pending signals. Note that this function does not clear the pending signals. Use the signal `sig_wait()` to actually clear/consume a pending signal.