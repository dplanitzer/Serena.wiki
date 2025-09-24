This page describes how to build an app for Serena OS, put it on a ADF disk and run it from the Serena Shell. This tutorial assumes that you have the Serena OS development environment set up on your host system and that you are going to execute the build steps in a Windows PowerShell.

Note that the process of building an app is currently a bit rough around the edges because Serena OS does not yet come with a proper SDK. Such a SDK is planned for a future release.

## Preparations

First you need to set up a few environment variables to make it easier to build the app. Open a Windows PowerShell window and enter the following commands to define the needed environment variables. The `VBCC` environment variable should point to the VBCC folder on your disk. The `SERENA` enviornment variable should point to the Serena project folder.

```
$Env:VBCC="C:\Program Files\vbcc_bin_win64\"

$Env:SERENA="C:\Users\you\Developer\Serena\"

$Env:SERENA_TOOLS="$Env:SERENA/build/tools"

$Env:SERENA_LIBS="$Env:SERENA/build/objs/Library"

$Env:VC_CONFIG="$Env:SERENA/Tools/vc_windows_host.config"
// for Linux/macOS systems: $Env:VC_CONFIG="$Env:SERENA/Tools/vc_posix_host.config"

```

Next create a folder on your disk for this little app project and place the following code in a file called `hello.c` inside the project folder.

```
#include <stdio.h>
#include <dispatch.h>
#include <sys/timespec.h>

static void OnRepeating(void* _Nullable ign)
{
   printf("Hello World!\n");
}

int main(int argc, char* argv[])
{
   struct timespec time_delay;
   timespec_from_sec(&time_delay, 1);
   
   dispatch_repeating(dispatch_main_queue(), 0, &TIMESPEC_ZERO, &time_delay, (dispatch_async_func_t)OnRepeating, NULL);
   dispatch_run_main_queue();
   
   /* NOT REACHED */
   return 0;
}
```

This little application sets up a main dispatch queue and installs a repeating timer that will print the text `Hello World!` once per second to the console. A main dispatch queue is a serial dispatch queue which means that all work that you schedule on the queue is executed in a serialized fashion. Meaning, each scheduled piece of work is executed one after the other and work will never execute in parallel. The main dispatch queue is a convenience dispatch queue which takes control and ownership of the main virtual processor in a process. This is why the code after the `not reached` comment will never execute.

## Build the App

Run the next two command lines to compiler hello.c and to link it with the Serena OS standard C library. The result is a Serena OS executable called `hello`.

```
& $Env:VBCC/bin/vc +$Env:VC_CONFIG -c -c99 -cpp-comments -cpu=68020 -O3 -size -D__SERENA__ -I"$Env:SERENA/Library/libc/Headers" -I"$Env:SERENA/Library/libdispatch/Headers" hello.c

& $Env:VBCC/bin/vlink -bataritos -T "$Env:SERENA/Tools/user_linker.script" -s -L"$Env:SERENA_LIBS/libc/" -L"$Env:SERENA_LIBS/libdispatch/" -lc -ldispatch -o hello "$Env:SERENA_LIBS/libc/_cstart.o" hello.o
```

## Create a ADF Disk Image

The next step is to create an ADF disk image and to copy the app to the disk image. We'll use the `diskimage` tool that is part of the Serena OS build tools to execute these steps.

```
& $Env:SERENA_TOOLS/diskimage create adf-dd hello_disk.adf 
& $Env:SERENA_TOOLS/diskimage format sefs --label "Hello FD" hello_disk.adf 

& $Env:SERENA_TOOLS/diskimage push -m=rwxr-xr-x -o=1000:1000 ./hello / hello_disk.adf
```

Use the `list` command to list the contents of the disk image and to verify that the app is indeed now properly stored on the disk image:

```
& $Env:SERENA_TOOLS/diskimage list / hello_disk.adf
```

## Loading and Running the App

Finally it's time to fire up the Amiga emulator. Open your Serena OS Amiga Emulator profile and activate the FD1 floppy disk. Configure FD1 such that it points to the `hello_disk.adf` disk image file that we created in the previous step. Then start the emulator and let Serena OS finish booting.

Once Serena OS has finished booting and the shell prompt has appeared, type in the following command and hit enter:

```
disk mount --at /Volumes/FD1 /dev/hw/fd-bus/fd1
```

This step mounts the disk in floppy drive FD1 at the directory `/Volumes/FD1'. You should now be able to list the contents of the disk by typing this command at the shell prompt and by hitting enter:

```
list /Volumes/FD1
```

Finally the moment of truth! Enter the following command and hit enter to run the app:

```
/Volumes/FD1/hello
```
