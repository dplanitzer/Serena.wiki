This page describes how to build an app for Serena OS using the SDK, put it on an ADF disk image and run it in the Serena Shell. This tutorial assumes that you have the VBCC C compiler and linker set up on your host system, Serena OS and SDK installed and that you are going to execute the build steps described below in a Windows PowerShell or macOS Terminal window.

## SDK Overview

The SDK comes complete with all C headers, libraries and compiler configuration files that are needed to develop apps for Serena OS. The SDK is set up for cross platform development. This means that you can write your Serena OS app on a host system like Windows or macOS and that you then use the VBCC compiler tool chain and the Serena SDK to build an app that will run on Serena OS.

Apps must be stored on an ADF disk image to be usable in Serena OS. You should use the `diskimage` tool that comes with the Serena SDK to copy your app executable file(s) and supporting files to a newly created ADF disk image. You can also use the `diskimage` tool to list the contents of an ADF directories, create and delete directories and files.

## SDK Documentation

The following list points to the websites that document the relevant tools that are needed to compile and prepare an executable for use in Serena OS. It also references the header files of all currently supported C libraries that are part of the Serena SDK:

* [VBCC C compiler](http://phoenix.owl.de/vbcc/docs/vbcc.pdf)
* [VBCC 68k assembler](http://phoenix.owl.de/vbcc/docs/vasm.pdf)
* [vlink linker](http://phoenix.owl.de/vbcc/docs/vlink.pdf)
* [libtool and diskimage](https://github.com/dplanitzer/Serena/tree/main/tools) to manage static libraries and disk images
* [libc](https://github.com/dplanitzer/Serena/tree/main/user/lib/libc/h) header files
* [libm](https://github.com/dplanitzer/Serena/tree/main/user/lib/libm/h) header files
* [libclap](https://github.com/dplanitzer/Serena/tree/main/user/lib/libclap/h) header files
* [libdispatch](https://github.com/dplanitzer/Serena/blob/main/user/lib/libdispatch/h/dispatch.h) header file
* [libflowterm](https://github.com/dplanitzer/Serena/blob/main/user/lib/libflowterm/h/flowterm.h) header file
* [libreadline](https://github.com/dplanitzer/Serena/blob/main/user/lib/libreadline/h/readline.h) header file
* [libgd](https://github.com/dplanitzer/Serena/tree/main/user/lib/libgd/h/gd) header files

## Preparing the Development Environment

Please make sure that you have properly set up your development environment before using the SDK for the first time. To do this first download and install the VBCC tool chain on your Windows or macOS machine. The tool chain comes with a C compiler, 68k assembler and linker. You can find a description of how to do this [here](https://github.com/dplanitzer/Serena/wiki/Building-Serena-OS-and-SDK). Then make sure that the following two environment variables are defined and that they are accessible to the shell or Visual Studio Code instance in which you plan to use the SDK:

* `VBCC`: this environment variable should point to the root folder of your VBCC installation
* `SERENA_SDK`: this environment variable should point to the root folder of your Serena SDK installation

On Windows you can use the `set` command on a Visual Studio developer command prompt to set those variables like this:

```
set VBCC=C:\path_to_where_you_downloaded_vbcc\vbcc
set SERENA_SDK=C:\path_to_where_you_downloaded_the_sdk\serena-sdk
```
Please keep in mind that you have to use the Visual Studio developer command prompt on Windows to build Serena OS, its dev tools and your Serena apps if you are not using Visual Studio Code and the Serena Workspace to build everything.


## Building the 'hellodispatch' Sample App

The SDK comes with sample projects that you can find in the `example` folder. One of those is `hellodispatch`. This is a small sample app that shows how to set up a main dispatch queue and how to use a repeating timer to call a function that prints a message to the console.

Here is the code of this sample app:

```
#include <dispatch.h>
#include <stdio.h>
#include <stdlib.h>


static const char* gText = "Hello Dispatch!\n";
static int gIndex;

static void print_loop(void* _Nullable ignore)
{
    putc(gText[gIndex++], stdout);
    fflush(stdout);

    if (gText[gIndex] == '\0') {
        dispatch_cancel_item(dispatch_main_queue(), dispatch_current_item());
        exit(0);
    }
}


int main(int argc, char *argv[])
{
    struct timespec per_char_delay;

    timespec_from_ms(&per_char_delay, 200);
    gIndex = 0;

    dispatch_repeating(dispatch_main_queue(), 0, &TIMESPEC_ZERO, &per_char_delay, (dispatch_async_func_t)print_loop, NULL);
    dispatch_run_main_queue();
    
    /* NOT REACHED */
    return 0;
}
```

First it sets up a main dispatch queue and it then installs a repeating timer that calls the `print_loop` function once every 200ms to print the text `Hello Dispatch!` letter by letter to the console.

A main dispatch queue is a serial dispatch queue which means that all work that you schedule on the queue is executed in a serialized fashion. Meaning, each scheduled piece of work is executed independently one after the other and work will never execute in parallel. The main dispatch queue is a convenience dispatch queue which takes control and ownership of the main virtual processor in a process. This is why the code after the `/* NOT REACHED */` comment will never execute.

The sample app exits by invoking the `exit()` function once the last character of the text has been printed to the console.

## Building the App

You build the sample app simply by invoking `make` on the command line from inside the project folder. This step will create the `hellodispatch` executable in the same folder. You can clean the project and remove all intermediate build files by executing `make clean` from inside the project folder.

## Creating an ADF Disk Image

The next step is to create an ADF disk image with the executable file on it. Do this by executing `make adf` from inside the project folder on the command line.

The following excerpt from the make file shows how to create a new ADF disk image file, format it with Serena FS and how to copy an executable file from your host system to the ADF disk image with the help of the `diskimage` tool:

```
$(DISKIMAGE) create adf-dd hello_disk.adf 
$(DISKIMAGE) format sefs --label "Hello FD" hello_disk.adf 

$(DISKIMAGE) push -m=rwxr-xr-x -o=1000:1000 ./hello / hello_disk.adf
```

Use the `list` command to list the contents of the disk image and to verify that the app is indeed now properly stored on the disk image:

```
$(DISKIMAGE) list / hello_disk.adf
```

## Loading and Running the App

Finally it's time to fire up the Amiga emulator. Open your Serena OS Amiga Emulator profile and activate the FD1 floppy disk. Configure FD1 such that it points to the `hello_disk.adf` disk image file that we created in the previous step. Then start the emulator and let Serena OS finish booting.

Once Serena OS has finished booting and the shell prompt has appeared, type in the following command and hit enter:

```
disk mount --at /Volumes/FD1 /dev/fd1
```

This step mounts the disk in floppy drive FD1 at the directory `/Volumes/FD1'. You should now be able to list the contents of the disk by typing this command at the shell prompt and by hitting enter:

```
list /Volumes/FD1
```

Finally the moment of truth! Enter the following command and hit enter to run the app:

```
/Volumes/FD1/hellodispatch
```
