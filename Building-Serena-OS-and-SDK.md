This page describes how to build the Serena OS build tools, the ROM and the boot disk. Note that you should build the Serena OS build tools first because they are needed to build the ROM and OS boot disk.

## Development Environment Setup

First you need to set up a development environment that is suitable for building the Serena OS specific build tools and for making the ROM and boot disk image files. The instructions below are for Windows but they should work pretty much the same on Linux and macOS.

You should install an Amiga computer emulator first. A good choice for Windows is WinUAE which you can download from [https://www.winuae.net/download](https://www.winuae.net/download). Download the WinUAE installer and run it. This will place the emulator inside the 'Program Files' directory on your boot drive.

Next download and install the VBCC compiler and assembler tool set which is needed to build the operating system. You can find the VBCC project homepage at [http://www.compilers.de/vbcc.html](http://www.compilers.de/vbcc.html). The download page for the tool set can be found at [http://sun.hasenbraten.de/vbcc](http://sun.hasenbraten.de/vbcc). The version that I'm using for my development and that I know works correctly on Windows 11 is 0.9h, together with version 1.9 of the vasm assembler and version 0.17 of the vlink linker. Note that older versions may not work. E.g. vasm 1.8c does not support the `-depfile` option which the build system needs.

Add an environment variable with the name `VBCC` to your Windows user account. This environment variable should point to the VBCC folder on your disk. Also update the `PATH` variable such that it includes a reference to the `bin` folder that you can find inside the VBCC directory.

Note that you need to have Microsoft Visual Studio and the command line tools installed because the Microsoft C compiler is needed to build the Serena OS build tools on Windows.

Finally install [CMake](https://cmake.org) (version 3.21 or newer) and [Ninja](https://ninja-build.org) and make sure that both are in your `PATH` environment variable. A straightforward way to do this on Windows is by executing the following winget commands in a shell window:

```
winget install Kitware.CMake
winget install Ninja-build.Ninja
```

On macOS you can install them with Homebrew: `brew install cmake ninja`. On Linux use the package manager of your distribution.


## Building the Build Tools

You only need to execute this step once. The purpose of this step is to build a couple of tools that are needed to build the kernel and user space libraries. You can find documentation for these tools [here](https://github.com/dplanitzer/Serena/blob/main/tools/README.md).

First open a Developer Command Prompt in Windows Terminal (a regular terminal window on macOS and Linux) and then cd into the `Serena/tools` folder. Execute these two commands:

```
cmake --preset release
cmake --build --preset release
```

This will build all required tools and place them inside a `Serena/build/tools` folder. The tools will be retained in this location even if you do a full clean of the OS project.

## Building the Operating System

Open a terminal window and cd into the `Serena` project folder. Configure the build by executing this command:

```
cmake --preset release
```

You only need to do this once, or again after you have deleted the `build/release` folder. Then build the OS:

```
cmake --build --preset release
```

This will build the kernel, user space libraries, commands and demos. The output of the build is a `Serena.rom` file which contains the kernel plus a `boot_disk.adf` file which is a disk image file of the OS boot disk. Both files are placed inside the `Serena/build/release/product` folder. All object files are placed inside the `Serena/build/release/objs` folder.

Once the build has been configured you can also build the OS from inside Visual Studio Code: open the Serena workspace and select `Build` from the `Run Build Task...` menu.

You can delete the `build/release` folder at any time. Just remember to configure the build again before you re-build the project. Note, however, that you will have to re-build the build tools too if you delete the whole `build` folder.

### Debug Builds

Use the `debug` preset instead of the `release` preset to build the OS without optimizations and with debug information. The output is placed inside the `Serena/build/debug` folder, which means that you can keep a release and a debug build around at the same time:

```
cmake --preset debug
cmake --build --preset debug
```

### Building and Cleaning Individual Components

Use the `--target` option to build or clean just a part of the OS. For example, this builds just the kernel and then cleans everything related to libc:

```
cmake --build --preset release --target kernel
cmake --build --preset release --target clean-libc
```

These are the most important targets:

| Target | Description |
|---|---|
| `all` | Builds the ROM and the boot disk with everything on it. This is the default |
| `build-rom` | Builds the kernel and the ROM image |
| `build-boot-dmg` | Builds the boot disk image |
| `build-all-libs` | Builds all user space libraries |
| `build-all-cmds` | Builds all commands, including the shell |
| `build-all-demos` | Builds all demo and test programs |
| `build-sdk` | Builds the SDK |
| `kernel`, `libc`, `libm`, `shell`, `snake`, ... | Builds a single component |
| `clean` | Removes everything that was built, including the SDK |
| `clean-rom`, `clean-boot-disk`, `clean-sdk` | Removes the ROM and kernel, the boot disk or the SDK |
| `clean-kernel`, `clean-libc`, `clean-shell`, ... | Removes everything that belongs to a single component |

## Building the SDK

The SDK is used to develop software for Serena OS. The SDK comes with all the necessary C header files, libraries and tools to create an ADF disk image, static libraries and keymaps. The SDK is set up for cross-platform development. This means that you write Serena apps on a host system like e.g. Windows and you then use the VBCC compiler tool chain and the Serena SDK to create an ADF disk image with an executable suitable for mounting and running under Serena OS on the Amiga hardware or an emulator.

You can find the documentation for the SDK tools [here](https://github.com/dplanitzer/Serena/tree/main/tools). The documentation for the VBCC compiler is available [here](http://phoenix.owl.de/vbcc/docs/vbcc.pdf), for the assembler [here](http://phoenix.owl.de/vbcc/docs/vasm.pdf) and finally for the linker [here](http://phoenix.owl.de/vbcc/docs/vlink.pdf).

The SDK is not part of a regular OS build. To build it, configure the OS build as described above and then execute this command inside the `Serena` project folder:

```
cmake --build --preset release --target build-sdk
```

This will place a `serena-sdk` folder inside the `build/release/product` folder which is set up for cross-platform development from your host system to Serena OS. Use the `clean-sdk` target to remove just the SDK. You can also select `Build SDK` and `Clean SDK` from the `Run Build Task...` menu in Visual Studio Code.

Note that the `serena-sdk` folder is deleted and re-created every time you build the SDK. Copy it to a different location before you start to work on your own projects inside of it.

## The Serena Visual Studio Code Workspace

The Serena project comes with a pre-configured workspace for the Serena OS project. The workspace includes the kernel, all user space libraries and development tool sub-projects. You open the workspace by double-clicking the `Serena.code-workspace` file.

The tasks in the workspace run the CMake commands described above with the `release` preset. You have to build the build tools and configure the OS build once in a terminal window before you can use them.

Press Command-Shift-B on macOS or Control-Shift-B on Windows or Linux to open the list of build tasks. Select `Build` to trigger a build of all sub-projects. Select `Clean All` to clean all sub-projects, `Clean ROM` to clean just the kernel related parts, `Clean libc` to clean everything related to the libc library and finally `Clean libm` to clean all libm related parts.

You would usually just change the code that you are working on and then trigger a build of the project by selecting `Build`. There is no need to clean first since the build system keeps track of which source files include which header files. The build action takes care of building, linking and creating the necessary ROM and disk image files. You can then find these files in the `build/release/product` folder inside the Serena project folder.


## Next Steps

[This article](https://github.com/dplanitzer/Serena/wiki/Running-Serena-OS) describes how to run the OS in an Amiga emulator or on real hardware. And [this article](https://github.com/dplanitzer/Serena/wiki/Using-the-SDK-to-Develop-Apps-for-Serena-OS) gives an overview of the SDK and how you can use it to build your own apps for Serena OS and run them.