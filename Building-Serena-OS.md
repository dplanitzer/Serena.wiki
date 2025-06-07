This page describes how to build the Serena OS build tools, the ROM and the boot disk. Note that you should build the Serena OS built tools first because they are needed to build the ROM and OS boot disk.

## Building the Build Tools

You only need to execute this step once. The purpose of this step is to build a couple of tools that are needed to build the kernel and user space libraries. You can find documentation for these tools [here](https://github.com/dplanitzer/Serena/tree/main/Tools/README.md).

First open a Developer Command Prompt in Windows Terminal and then cd into the `Serena/Tools` folder. Type `make` and hit return. This will build all required tools and place them inside a `Serena/build/tools` folder. The tools will be retained in this location even if you do a full clean of the OS project.

## Building the Operating System

Open the Serena project folder in Visual Studio Code and select `Build All` from the `Run Build Task...` menu. This will build the kernel, user space libraries and tools. The output of the build script is a `Serena.rom` file which contains the kernel plus a `boot_disk.adf` file which is a disk image file of the OS boot disk. Both files are placed inside the `Serena/product/Kernel/` folder.

The build script creates a `build` folder inside the Serena project folder. All object files are placed inside the build folder. You can delete this folder and it will be automatically re-created the next time you re-build the project.