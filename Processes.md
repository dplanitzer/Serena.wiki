A process is an application or command line tool which a user runs to get some work or job done. A process which is started at one point and then continuously runs in the background to offer a service to other processes is known as a daemon or service process.

## Process Resource Management

Every process manages a set of resources:
* a set of [virtual processors](https://github.com/dplanitzer/Serena/wiki/Virtual-Processors-(vcpus)) (also known as vcpus)
* an address space which manages all memory allocated to the process
* a current working directory that is used to resolve relative paths
* a root directory that is used to resolve absolute paths
* a table of (file) descriptors representing things like open files, directories and connections to device drivers
* a user and group id which specify the identity of the user who owns the process
* a umask which is used to mask the permissions when creating a new file or directory
* the process command line which is an array of all the arguments that were passed to the process when it was created
* statistics that track how and how much of the CPU the process is using

Processes automatically track their resources: all memory and virtual processors that have been allocated to a process and all open descriptors are automatically closed and freed when a process is terminated.

## Process Hierarchy

Processes are organized in a tree and form a hierarchy. The global root of the process hierarchy is the kernel process known as 'kerneld'. This process has a single child process known as 'systemd'. 'systemd' in turn creates a new process for each login session which acts as a session leader. The session leader then creates the login shell and manages the session itself.

Each process has a globally unique id that is assigned by the kernel when the process is created. A process in turn belongs to a particular session and group or may be the leader of a session or group. Sessions and groups together with specific permissions control what a process is allowed to do, to which other processes it may send signals and from which other processes it may receive signals.

## Sessions

Every process belongs to a session and every session has a session leader. The session leader is a process that was created with the information that it should be a session leader. Every time a user logs in, a new session is created to manage the login. A session is identified by the id of the process that is the session leader.

The system uses sessions to control the propagation of signals. A process that belongs to a session A can not send a signal to a process that belongs to session B. Also, while it is possible to broadcast a signal to every member of the session to which the sending process belongs, it is not possible to broadcast a signal to every process in the system. Signal send and receive operations are always scoped to the session to which a process belongs.

## Process Groups

Each process belongs to a process group and every process group has a group leader. The group leader is the first process that was created for a group and the group is identified by the id of the process group leader. This remains true even if the process group leader terminates while the other members of the group continue to execute.

A process group can be used as the target of a signal. Thus a process group is a convenient way to manage related processes and treat them as a unit for purposes of signaling.

## Spawning a Process

You use the `proc_spawn()` function to create a new process and set it running. The following code block shows an example of how to create a new child process that executes the file 'foo' in the current directory:

```
proc_spawnattr_t attr;
proc_spawnres_t res;
int r;

proc_spawnattr_init(&attr);
r = proc_spawn("foo", argv, NULL, &attr, NULL, &res);
proc_spawnattr_destroy(&attr);
```

This code is sufficient to create a child process that inherits the current directory, root directory, stdin, stdout and stderr file descriptors, umask, uid and gid of the parent process.

Note that contrary to POSIX systems, a child process in Serena OS does _not_ inherit open file descriptors by default. Instead, a child process only inherits file descriptors that are explicitly passed to it with the help of spawn actions. The `proc_spawn()` function provides a convenience behavior where it automatically arranges for the propagation of the stdin, stdout and stderr descriptors if you pass a `NULL` spawn action to `proc_spawn()`, like you can see in the example above.

The following example shows how to spawn a process group leader and how to use a spawn action to pass an open file descriptor 'fd' to the child process:

```
proc_spawnattr_t attr;
proc_spawn_actions_t actions;
proc_spawnres_t res;
int r;

proc_spawnattr_init(&attr);
proc_spawnattr_settype(&attr, SPAWN_GROUP_LEADER);

proc_spawn_actions_init(&actions);
proc_spawn_actions_share_stdio(&actions);
proc_spawn_actions_share_fd(&actions, fd, 3);

r = proc_spawn("foo", argv, NULL, &attr, &actions, &res);

proc_spawn_actions_destroy(&actions);
proc_spawnattr_destroy(&attr);
```

The `proc_spawn_actions_share_stdio()` function is used to share stdin, stdout and stderr with the child process and the `proc_spawn_actions_share_fd()` function is used to pass the open descriptor whose id is stored in 'fd' to the child process and to keep it open in the parent process. The 3rd argument to this function is used to specify the descriptor number under which the child process will be able to access the descriptor. It has the same effect as if the child process had executed a `fd_dup_to()` call before executing the executable file.

There is also a `proc_spawn_actions_pass_fd()` call available which allows you to hand off an open descriptor to a child process and automatically close it in your process.

## Executing an Executable Image

A process always starts by executing an executable image - aka an executable file. However, a process may replace its executable image at any time by calling the `proc_exec()` function. The following code sequence shows an example of replacing the current executable image with the content of the executable "foo" from the current working directory:

```
const char* argv[3];

argv[0] = "foo";
argv[1] = "--test";
argv[2] = NULL;

const int r = proc_exec(argv[0], argv, NULL);
```

The `proc_exec()` call takes the path to the executable file, an argument vector and optionally an environment vector. Pass NULL as the environment vector if the current environment should be carried forward to the new executable image.

The current executable image is replaced in the sense that all vcpus except the calling one are relinquished, the existing address space is replaced, all open descriptors that are not marked with the `O_PERSISTEXEC` flag are closed, all existing signal routes are destroyed except the routes that point to the vcpu that is executing the `proc_exec()` call and finally the new executable file is loaded and starts executing on the calling vcpu.

## Process Termination

A process voluntarily terminates by calling `exit()` with a suitable status code. Any process may be forcibly terminated by calling the `proc_terminate()` function and passing the id of the process to terminate or by sending the `SIG_FORCE_QUIT` signal to the process with the help of the `sig_send()` function.

Note that the `SIG_FORCE_QUIT` signal is one of the signals that can not be rerouted and thus a process can not ignore this signal or do anything besides terminating.

A process will also terminate if one of its vcpus encounters a CPU exception and it or the process itself does not handle this exception. The kernel automatically terminates the process in this case.

Note that contrary to POSIX systems, the child processes of a terminating process are automatically terminated by the Serena kernel. Child processes are not re-parented.

A parent process can use the `proc_wait()` function to wait for the termination of a specific child process, of any child process or of a child process that belongs to a particular process group. The `proc_wait()` call returns information about the reason for the termination and additional details pertinent to the termination.