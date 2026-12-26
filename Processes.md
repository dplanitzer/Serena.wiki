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

Processes are organized in a tree and form a hierarchy. The global root of the process hierarchy is the kernel process known as 'kerneld'. This process has a single child process known as 'systemd'. This is the system 'systemd'. It runs for as long as the machine is up and it starts and monitors the programs that do not belong to a particular user: 'consoled', which implements the console, and 'login'.

A user session is set up like this (see [Login Flow](https://github.com/dplanitzer/Serena/wiki/Login-Flow) for the details):

1. The system 'systemd' starts 'login' as the leader of a new session
2. 'login' logs the user in. It makes the user the owner of the terminal and changes its own identity from the system to the user
3. 'login' replaces itself with a second instance of 'systemd' by executing `systemd --user=<uid>`. This is the user 'systemd'. It keeps the process id of 'login' and is thus the leader of the session
4. The user 'systemd' starts the login shell

The process hierarchy looks like this while a user is logged in:

```
kerneld
└── systemd
    ├── consoled
    └── systemd --user=1000
        └── shell
```

The session ends when the login shell exits, e.g. because the user has entered the `exit` command. The user 'systemd' exits in this case and all processes that are still running in the session are terminated. The system 'systemd' then takes the terminal back and starts 'login' again.

Each process has a globally unique id that is assigned by the kernel when the process is created. A process in turn belongs to a particular session and group or may be the leader of a session or group. Sessions and groups together with specific permissions control what a process is allowed to do, to which other processes it may send signals and from which other processes it may receive signals.

## Sessions

Every process belongs to a session and every session has a session leader. The session leader is a process that was created with the information that it should be a session leader. Every time a user logs in, a new session is created to manage the login. A session is identified by the id of the process that is the session leader. The leader of a login session is the user 'systemd'.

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
r = proc_spawn(NULL, "foo", argv, NULL, &attr, NULL, &res);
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

r = proc_spawn(NULL, "foo", argv, NULL, &attr, &actions, &res);

proc_spawn_actions_destroy(&actions);
proc_spawnattr_destroy(&attr);
```

The `proc_spawn_actions_share_stdio()` function is used to share stdin, stdout and stderr with the child process and the `proc_spawn_actions_share_fd()` function is used to pass the open descriptor whose id is stored in 'fd' to the child process and to keep it open in the parent process. The 3rd argument to this function is used to specify the descriptor number under which the child process will be able to access the descriptor. It has the same effect as if the child process had executed a `fd_dup_to()` call before executing the executable file.

There is also a `proc_spawn_actions_pass_fd()` call available which allows you to hand off an open descriptor to a child process and automatically close it in your process.

### Spawning Relative to a Directory

The first argument of `proc_spawn()` is an optional working directory override. Pass `NULL` to look up a relative executable path in the current working directory of the child process. Pass an open directory to look it up in that directory instead:

```
dir_t dir = fs_open_directory(NULL, "/Users/admin");

r = proc_spawn(dir, "foo", argv, NULL, &attr, NULL, &res);

dir_close(dir);
```

The directory has to be open in the parent process. It only determines where the executable file is looked up: it does not change the current working directory of the child process and it has no effect on the paths of the spawn actions. Use the `proc_spawn_actions_setcwd()` function to start the child process with a different current working directory.

## Executing an Executable Image

A process always starts by executing an executable image - aka an executable file. However, a process may replace its executable image at any time by calling the `proc_exec()` function. The following code sequence shows an example of replacing the current executable image with the content of the executable "foo" from the current working directory:

```
const char* argv[3];

argv[0] = "foo";
argv[1] = "--test";
argv[2] = NULL;

const int r = proc_exec(NULL, argv[0], argv, NULL);
```

The `proc_exec()` call takes an optional working directory override, the path to the executable file, an argument vector and optionally an environment vector. Pass NULL as the environment vector if the current environment should be carried forward to the new executable image.

The working directory override works the same way as for `proc_spawn()`: a relative path is looked up in the given open directory or in the current working directory of the process if you pass `NULL`. The current working directory itself does not change.

The current executable image is replaced in the sense that all vcpus except the calling one are relinquished, the existing address space is replaced, all open descriptors that are not marked with the `O_PERSISTEXEC` flag are closed, all existing signal routes are destroyed except the routes that point to the vcpu that is executing the `proc_exec()` call and finally the new executable file is loaded and starts executing on the calling vcpu.

## Process Termination

A process voluntarily terminates by calling `exit()` with a suitable status code. Any process may be forcibly terminated by calling the `proc_terminate()` function and passing the id of the process to terminate or by sending the `SIG_FORCE_QUIT` signal to the process with the help of the `sig_send()` function.

Note that the `SIG_FORCE_QUIT` signal is one of the signals that can not be rerouted and thus a process can not ignore this signal or do anything besides terminating.

A process will also terminate if one of its vcpus encounters a CPU exception and it or the process itself does not handle this exception. The kernel automatically terminates the process in this case.

Note that contrary to POSIX systems, the child processes of a terminating process are automatically terminated by the Serena kernel. Child processes are not re-parented.

A parent process can use the `proc_wait()` function to wait for the termination of a specific child process, of any child process or of a child process that belongs to a particular process group. The `proc_wait()` call returns information about the reason for the termination and additional details pertinent to the termination.

Note that a blocking `proc_wait()` call relies on the `SIG_CHILD` signal to learn that the state of a child process has changed. This signal is ignored by default. You have to route it to the virtual processor that calls `proc_wait()` before you spawn the child process. Otherwise `proc_wait()` may block forever:

```
const vcpuid_t vid = vcpu_id(vcpu_self());
proc_waitres_t ps;

sig_route(SIG_ROUTE_ADD, SIG_CHILD, SIG_TARGET_VCPU, vid);

if (proc_spawn(NULL, "foo", argv, NULL, &attr, NULL, &res) == 0) {
    proc_wait(WAIT_FOR_TERMINATED, WAIT_PID, res.pid, 0, &ps);
}

sig_route(SIG_ROUTE_DEL, SIG_CHILD, SIG_TARGET_VCPU, vid);
```
