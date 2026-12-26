This page explains which processes Serena OS starts to log a user in, what each of them does and who owns the terminal while this is happening.

## The Processes

The following diagram shows the processes that are involved. An arrow points from a parent process to its child process. Processes with a thick border are session leaders.

```mermaid
flowchart TD
    kerneld["<b>kerneld</b><br/>the kernel"]
    systemd["<b>systemd</b><br/>manages the system"]
    consoled["<b>consoled</b><br/>console"]

    subgraph session["Login session"]
        login["<b>login</b><br/>logs the user in"]
        user_systemd["<b>systemd --user</b><br/>manages the user session"]
        shell["<b>shell</b><br/>login shell"]
    end

    kerneld --> systemd
    systemd --> consoled
    systemd --> login
    login -. "turns into" .-> user_systemd
    user_systemd --> shell

    classDef leader stroke-width:4px
    class kerneld,systemd,consoled,login,user_systemd leader
```

The dashed arrow is special: `login` does not create a child process. It replaces itself with `systemd --user`. Both are the same process with the same process id, and only one of them exists at any given time.

| Process | Runs as | Session leader | Purpose |
| --- | --- | --- | --- |
| `kerneld` | system | yes | The kernel process. It starts `systemd` once the kernel is up and running |
| `systemd` | system | yes | Manages the system. It creates the terminal, starts `consoled` and `login` and restarts them when they terminate |
| `consoled` | system | yes | The console. It draws the output of the terminal on the display and sends key presses to the terminal |
| `login` | system, then user | yes | Logs the user in. It prepares the terminal and the environment for the user and then turns into `systemd --user` |
| `systemd --user` | user | yes, same session as `login` | Manages the session of the user. It starts the shell and ends the session when the shell exits |
| `shell` | user | no | The login shell. It is a member of the login session and the leader of its own process group |

See [Processes](https://github.com/dplanitzer/Serena/wiki/Processes) to learn more about sessions and process groups.

## Logging In

1. The kernel starts `systemd`
2. `systemd` creates the terminal, e.g. `/tty/0`, and starts `consoled` and `login`
3. `login` resets the terminal to a well-defined state, makes the user the owner of the terminal and then switches its own identity from the system to the user. It can not switch back
4. `login` replaces itself with `systemd --user=<uid>`, where `<uid>` is the id of the user
5. `systemd --user` starts the shell

Note that `login` currently does not ask for a name and password. It always logs in the user `admin`.

## Logging Out

The session lasts for as long as the login shell is running. This is what happens when you leave the shell, e.g. with the `exit` command:

1. `systemd --user` notices that the shell is gone and exits. The kernel terminates all processes that the user has left running in the session
2. `systemd` takes the terminal back
3. `systemd` starts `login` again, which begins a new session

`consoled` is not part of the login session. It keeps running while users log in and out.

## Who Owns the Terminal?

The terminal is represented by an entry in the `/tty` directory, e.g. `/tty/0`. The owner of this entry changes when a user logs in or out:

| State | Owner of the terminal |
| --- | --- |
| No one is logged in | system |
| A user is logged in | the user |

The terminal belongs to the system by default. By default only its owner and the system are allowed to open it. This means that a user can not access the terminal while no one is logged in, and that a user can not access the terminal of another user.

`systemd` also resets the permissions of the terminal when it takes the terminal back, because the user may have changed them.
