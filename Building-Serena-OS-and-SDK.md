This page describes how to build the Serena OS build tools, the ROM and the boot disk. Note that you should build the Serena OS built tools first because they are needed to build the ROM and OS boot disk.

## Development Environment Setup

First you need to set up a development environment that is suitable for building the Serena OS specific build tools, making the ROM and boot disk image files. The instructions below are for Windows but they should work pretty much the same on Linux and macOS.

You should install an Amiga computer emulator emulator first. A good choice for Windows is WinUAE which you can download from [https://www.winuae.net/download](https://www.winuae.net/download). Download the WinUAE installer and run it. This will place the emulator inside the 'Program Files' directory on your boot drive.

Next download and install the VBCC compiler and assembler tool set needed to build the operating system. You can find the VBCC project homepage at [http://www.compilers.de/vbcc.html](http://www.compilers.de/vbcc.html). The download page for the tool set can be found at [http://sun.hasenbraten.de/vbcc](http://sun.hasenbraten.de/vbcc). The version that I'm using for my development and that I know works correctly on Windows 11 is 0.9h.

Add an environment variable with the name `VBCC` to your Windows user account. This environment variable should point to the VBCC folder on your disk. Also update the `PATH` variable such that it includes a reference to the `bin` folder that you can find inside the VBCC directory.

Note that you need to have Microsoft Visual Studio and command line tools installed because the Microsoft C compiler is needed to build the Serena OS build tools on Windows.

Finally install GNU make for Windows and make sure that it is also in your `PATH` environment variable. A straight-forward way to do this is by executing the following winget command in a shell window: `winget install GnuWin32.Make`.


## Building the Build Tools

You only need to execute this step once. The purpose of this step is to build a couple of tools that are needed to build the kernel and user space libraries. You can find documentation for these tools [here](https://github.com/dplanitzer/Serena/blob/main/tools/README.md).

First open a Developer Command Prompt in Windows Terminal and then cd into the `Serena/tools` folder. Type `make` and hit return. This will build all required tools and place them inside a `Serena/build/tools` folder. The tools will be retained in this location even if you do a full clean of the OS project.

## Building the Operating System

Open the Serena workspace in Visual Studio Code and select `Build All` from the `Run Build Task...` menu. This will build the kernel, user space libraries and tools. The output of the build script is a `Serena.rom` file which contains the kernel plus a `boot_disk.adf` file which is a disk image file of the OS boot disk. Both files are placed inside the `Serena/product/` folder.

The build script creates a `build` folder inside the Serena project folder. All object files are placed inside the build folder. You can delete this folder and it will be automatically re-created the next time you re-build the project.

## Building the SDK

The SDK is used to develop software for Serena OS. The SDK comes with all the necessary C header files, libraries and tools to create an ADF disk image, static libraries and keymaps. The SDK is set up for cross-platform development. This means that you write Serena apps on a host system like e.g. Windows and you then use the VBCC compiler tool chain and the Serena SDK to create a ADF disk image with an executable suitable for mounting and running under Serena OS on the Amiga hardware or an emulator.

You can find the documentation for the SDK tools [here](https://github.com/dplanitzer/Serena/tree/main/tools). The documentation for the VBCC compiler is available [here](http://phoenix.owl.de/vbcc/docs/vbcc.pdf), for the assembler [here](http://phoenix.owl.de/vbcc/docs/vasm.pdf) and finally for the linker [here](http://phoenix.owl.de/vbcc/docs/vlink.pdf).

To build the SDK open the Serena workspace in Visual Studio Code and then select `Build SDK` from the `Run Build Task...` menu. This will place a `serena-sdk` folder inside the `build/product` folder which is set up for cross platform development from your host system to Serena OS. You can clean just the SDK project by selecting the `Clean SDK` option from the `Run Build Task...` menu.

## The Serena Visual Studio Code Workspace

The Serena project comes with a pre-configured workspace for the Serena OS project. The workspace includes the kernel, all user space libraries and development tool sub-projects. You open the workspace by double clicking the `Serena.code-workspace` file.

Use the Visual Studio Code command palette to trigger a build and to either clean all or some specific sub-projects. Press Command-Shift-B on macOS or Control-Shift-B on Windows or Linux to open the command palette. Then type `Build` to trigger a build of all sub-projects. Type `Clean` to clean all sub-projects, `Clean ROM` to clean just the kernel related parts, `Clean Libc` to clean everything related to the libc library and finally `Clean Libm` to clean all libm related parts.

You would usually just clean the library you are working on and then trigger a rebuild of the project by selecting `Build` from the command palette. The build action takes care of building, linking and creating the necessary ROM and disk image files. You can then find these files in the `build/product` folder inside the Serena project folder.


## Next Steps

[This article](https://github.com/dplanitzer/Serena/wiki/Running-Serena-OS) describes how to run the OS in an Amiga emulator or on real hardware. And [this article](https://github.com/dplanitzer/Serena/wiki/Using-the-SDK-to-Develop-Apps-for-Serena-OS) gives an overview of the SDK and how you can use it to build your own apps for Serena OS and run them.