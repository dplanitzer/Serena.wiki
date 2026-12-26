This page explains what you may see on the screen when Serena OS fails to boot or crashes, what it means and what you can do about it.

| What you see | What it means |
|---|---|
| [Yellow screen](#why-is-the-screen-yellow) | The CPU is not supported |
| [Light blue screen without any text](#why-is-the-screen-light-blue) | The kernel hit a fatal error early in the boot process |
| [Floppy disk icon](#why-does-serena-show-a-floppy-disk-icon) | Serena is waiting for a bootable floppy disk |
| [Serena logo that never goes away](#why-does-serena-get-stuck-at-the-logo) | The console got stuck while starting up |
| [Text that starts with "Exception"](#what-does-the-exception-screen-mean) | The kernel crashed because of a CPU exception |
| ["Fatal Error: systemd terminated"](#what-does-systemd-terminated-mean) | The system could not start the console or log in a user |
| [Text that contains "Fatal Error", "Abort" or "assertion"](#what-do-fatal-error-abort-and-assertion-mean) | The kernel detected an internal error and stopped |

You have to reset the computer to try again in all of these cases, except when Serena shows the floppy disk icon.

## Boot Issues

### Why is the screen yellow?

Serena shows a yellow screen when the detected CPU type is not supported. Serena requires at least a 68020 CPU. Older Amigas like the A500 or A2000 come with a 68000 CPU, which is not supported.

If you use an emulator, then check that it is configured for a 68020 or better CPU. See [Supported Hardware](https://github.com/dplanitzer/Serena/wiki/Supported-Hardware) for a list of the supported computers and CPUs.

### Why is the screen light blue?

A light blue screen without any text means that the kernel hit a fatal error before the console was available. The kernel can not print an error message at this point. Typical reasons are:

* there is not enough memory. Serena requires at least 1MB of RAM
* a driver failed to initialize
* `systemd` could not be started from the boot disk, e.g. because the disk is damaged
* the kernel crashed because of a bug or faulty hardware

First check that your computer or emulator configuration meets the requirements on the [Supported Hardware](https://github.com/dplanitzer/Serena/wiki/Supported-Hardware) page. Then try a freshly created boot disk.

The error message still exists in memory, even though it is not shown on the screen. The kernel stores a pointer to it at address 0. If you are able to look at the memory of the machine, e.g. with the debugger of an emulator, then read the 32bit pointer at address 0 and look at the text that it points to.

### Why does Serena show a floppy disk icon?

Serena did not find a disk that it can boot from and is waiting for you to insert one. It checks the floppy disk drives every 3 seconds and continues to boot once it finds a bootable disk.

If the icon does not go away although the boot disk is in the drive, then check that:

* the floppy disk drive is a 3.5" HD drive. Serena can not boot from a DD drive. In WinUAE, set the drive type to "3.5" HD" on the "Floppy drives" page
* the disk is a Serena boot disk. Serena ignores disks that do not have a SerenaFS filesystem with `systemd` on it
* the disk is not damaged. Try to write the `boot_disk.adf` image to another floppy disk

Serena does not try the same disk again if it failed to boot from it. Remove the disk and insert it again, or insert another disk.

### Why does Serena get stuck at the logo?

Serena shows its logo while it loads `systemd` and `consoled`, the program that implements the console, from the boot disk. This may take a while if you boot from a real floppy disk.

If the logo is still there after the floppy disk drive has stopped, then `consoled` most likely got stuck before it was able to take over the display. Serena normally notices if `consoled` can not be started or if it terminates, and shows a [fatal error message](#what-does-systemd-terminated-mean) instead. Try a freshly created boot disk.

## Crashes

The following messages are printed to the console. They appear below the text that is already on the screen and use the regular console colors. The kernel halts the machine after it has printed the message.

The kernel only halts the machine if the kernel itself fails, if the hardware appears to be faulty or if the system `systemd` terminates. Any other program that crashes does not bring down the system. The kernel just terminates the process. See [Exceptions](https://github.com/dplanitzer/Serena/wiki/Exceptions) to learn how a program can handle exceptions.

### What does the exception screen mean?

This screen appears when the CPU triggered an exception while it was executing kernel code, or when it triggered an exception that the kernel can not recover from. It shows the state of the CPU at the time of the crash and looks like this (the values are made up):

```
Exception 2 Format b From KERN

D0 00000000 D1 00000001 D2 00000000 D3 00000000
D4 00000000 D5 00000000 D6 00000000 D7 00000000
A0 deadbeec A1 00012340 A2 00000000 A3 00000000
A4 00000000 A5 00000000 A6 00000000 A7 0001fe80
PC 00fc1234 SR 2000

KSTK 0001e000 - 00020000
EXCPT @ 0001ff80
FAULT @ deadbeec

VCPU 00014000 id=5 grp=0
PROC 00013000 id=1 name="kerneld"
DISP 00015000 name="main"
```

| Field | Description |
|---|---|
| Exception | The number of the CPU exception vector in hexadecimal. See the table below |
| Format | The format of the exception stack frame in hexadecimal. See the user manual of your CPU |
| From | `KERN` if the CPU was executing kernel code and `USR` if it was executing user space code |
| D0 - D7, A0 - A7 | The data and address registers. A7 is the stack pointer |
| PC | The program counter. This is not always the instruction that caused the exception |
| SR | The CPU status register |
| KSTK or USTK | The lowest address and the initial stack pointer of the kernel or user stack. A stack overflow is likely if A7 is below this range |
| EXCPT @ | The address of the exception stack frame |
| FAULT @ | The address that caused the exception. For a bus error this is the memory address that the CPU tried to access |
| VCPU | The virtual processor that crashed, with its id and group id |
| PROC | The process that the virtual processor belongs to, with its id and name |
| DISP | The dispatch queue that the virtual processor was working for. The address is 0 if there was none |

These are the most common exception numbers:

| Exception | Meaning |
|---|---|
| 2 | Bus error or access fault. The CPU accessed memory that does not exist |
| 3 | Address error. The CPU tried to execute an instruction at an odd address |
| 4 | Illegal instruction |
| 5 | Integer division by zero |
| 8 | Privilege violation |
| a | Unimplemented A-line instruction |
| b | Unimplemented F-line instruction. Usually an FPU instruction that the CPU or FPU does not implement |
| e | Format error. The exception stack frame is invalid |
| 30 - 36 | Floating-point exception |
| 3d | Unimplemented integer instruction (68060) |

### What do "Fatal Error", "Abort" and "assertion" mean?

The kernel detected that something is wrong and stopped to prevent further damage. The message tells you where in the kernel source code this happened:

| Message | Meaning |
|---|---|
| `Fatal Error: <error> at <function>:<line>` | An operation that must not fail has failed |
| `Abort: <function>:<line>` | The kernel reached a state that it can not handle |
| `<function>:<line>: assertion '<condition>' failed.` | A condition that should always be true was false |

Some messages also include the name of the source file. `<error>` is one of the error codes in [_errno.h](https://github.com/dplanitzer/Serena/blob/main/kern/h/kpi/_errno.h). For example, 1 is `ENOMEM` (out of memory) and 14 is `EIO` (I/O error).

### What does "systemd terminated" mean?

`systemd` is the first program that the kernel starts. It starts the console and the login program and restarts them if they fail. It gives up if this doesn't help, and the kernel then halts the machine because the system is no longer usable. The message looks like this:

```
Fatal Error: systemd terminated: exit code 8

login: /System/Commands/systemd: No such file or directory
systemd: login session failed
systemd: login sessions failed repeatedly
```

The lines below the first one are the end of the kernel log. They usually tell you what went wrong. The exit code tells you why `systemd` gave up:

| Exit code | Meaning |
|---|---|
| 1 | Unable to mount `/dev` |
| 2 | Unable to mount `/tty` |
| 3 | Unable to set up the notifications about terminated programs |
| 4 | Unable to create the terminal for the console |
| 5 | Unable to start `consoled` |
| 6 | `consoled` terminated 3 times in a row shortly after it was started |
| 7 | Unable to start the login program |
| 8 | 5 login sessions in a row failed within 10 seconds each. E.g. because the shell could not be started |
| 9 | Unable to wait for `consoled` and the login program |
| 10 | Unable to open the kernel log |

The message says `signal` or `exception` instead of `exit code` if `systemd` did not exit on its own.

Reset the computer to try again. Create a new boot disk if this happens every time.

Leaving the shell with the `exit` command is not a failure. It ends your session and Serena logs you in again.

## Issues with Input Devices

### Why do the wrong characters show up when I press a key?

You're most likely using Serena with a non-US keyboard. Current versions of Serena assume that the keyboard has a US layout. See [Keyboard Layout](https://github.com/dplanitzer/Serena/wiki/Keyboard-Layout) for which key generates which character and how to create a keymap for your keyboard.

### Why does my light pen not work when I plug it into port 2?

This is a hardware limitation of the Amiga. Your light pen should work when you plug it into port 1 and port 1 is configured for light pen mode.

## Reporting a Problem

See [Contributing](https://github.com/dplanitzer/Serena/blob/main/CONTRIBUTING.md) for how to report a bug. Please include a photo or screenshot that shows the complete message.
