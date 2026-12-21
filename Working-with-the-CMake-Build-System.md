This page describes what you need to know about the CMake setup if you want to add something to Serena OS, like a new command line tool or a new user space library. See [Building Serena OS and the SDK](https://github.com/dplanitzer/Serena/wiki/Building-Serena-OS-and-SDK) for how to install the tools and how to build the OS.

## Overview

* Every component (library, command, demo, test and the kernel) has its own `CMakeLists.txt` file. It declares the component with one of the `serena_add_*()` functions.
* The `CMakeLists.txt` file in the project root adds every component with an `add_subdirectory()` line. It also defines how the ROM, the boot disk and the SDK are made.
* The `serena_add_*()` functions take care of the compiler and linker options, the output folder, the `clean-<name>` target and the boot disk. They are defined in `cmake/SerenaFunctions.cmake`, which also describes all options.
* You do not need to list source files. All `.c` and `.s` files in a source folder are picked up automatically, including files that you add later. Subfolders are not searched.
* You do not need to run `cmake --preset release` again after you've changed a `CMakeLists.txt` file. The next build does this for you.

## Adding a Command Line Tool

### A Tool with a Single Source File

Put the source file in `user/cmd/bin` and add one line to `user/cmd/bin/CMakeLists.txt`. For example, this is all that is needed for a new tool `hello` that uses libclap to parse its command line:

```cmake
serena_add_command(hello FILES hello.c LINK libclap)
```

The `FILES` option is required here because every source file in this folder is a separate tool.

### A Tool with Multiple Source Files

1. Create the folder `user/cmd/hello` and put the source files in it.
2. Create the file `user/cmd/hello/CMakeLists.txt`:

   ```cmake
   # --------------------------------------------------------------------------
   # hello: the hello command
   #

   serena_add_command(hello LINK libclap)
   ```

3. Add the folder to the `CMakeLists.txt` file in the project root, next to the other commands:

   ```cmake
   add_subdirectory(user/cmd/hello)
   ```

These are the most important options of `serena_add_command()`:

| Option | Description |
|---|---|
| `LINK <library>...` | The libraries that the tool uses. This also makes the headers of the libraries available. You do not need to list libc because it is always linked |
| `PACKAGES <dir>...` | The source folders. The default is the folder of the `CMakeLists.txt` file. List it as `.` if you add subfolders, e.g. `PACKAGES . builtins` |
| `FILES <file>...` | Builds the tool from just these files |
| `INCLUDES <dir>...` | Additional header search paths |
| `NO_BOOT_DISK` | Does not copy the tool to the boot disk |

### Building the Tool

Build just the new tool, or everything including the boot disk:

```
cmake --build --preset release --target hello
cmake --build --preset release
```

The executable is stored in the folder `build/release/product/cmd`.

### Copying the Tool to the Boot Disk

There is nothing to enable. The build copies every command to `/System/Commands` on the boot disk with the `diskimage` tool. Add the `NO_BOOT_DISK` option if you do not want this:

```cmake
serena_add_command(hello LINK libclap NO_BOOT_DISK)
```

Demos and tests work the same way, but go into a different folder:

| Function | On the boot disk? | Boot disk folder |
|---|---|---|
| `serena_add_command()` | Yes, unless you add `NO_BOOT_DISK` | `/System/Commands` |
| `serena_add_demo()` | Yes, unless you add `NO_BOOT_DISK` | `/Users/admin` |
| `serena_add_test()` | Yes, unless you add `NO_BOOT_DISK` | `/Users/admin` |

Use `serena_boot_disk_push()` in the root `CMakeLists.txt` file to copy any other file, like a shell script, to the boot disk. Use `serena_boot_disk_makedir()` to create a folder:

```cmake
serena_boot_disk_makedir(/Users/admin/scripts MODE rwxr-x--- OWNER ${SERENA_BOOT_DISK_USER_ID})
serena_boot_disk_push("${SERENA_USER_DIR}/demo/hello.sh"
    DEST /Users/admin/scripts/
    MODE rwxr-x---
    OWNER ${SERENA_BOOT_DISK_USER_ID}
)
```

The `DEST` folder has to end with a `/`.

The boot disk is a 3.5" HD floppy disk (1760KB). The build stops with an error if the files do not fit. Remove a demo or test from the disk in this case.

## Adding a User Space Library

1. Create the folder `user/lib/libhello` with this layout:

   | Folder | Contents |
   |---|---|
   | `h` | Public headers |
   | `src` | Source files and private headers |
   | `test` | Test program (optional) |

2. Create the file `user/lib/libhello/CMakeLists.txt`:

   ```cmake
   # --------------------------------------------------------------------------
   # libhello: says hello
   #

   serena_add_library(libhello
       PUBLIC_INCLUDES h
       PRIVATE_INCLUDES src
       LINK libc
   )

   serena_add_package(libhello DIR src)
   ```

   `serena_add_library()` declares the library and `serena_add_package()` adds the source files of one folder to it. Add one `serena_add_package()` line per folder if the source files are spread over a number of folders. List all libraries that your library uses after `LINK`.

3. Add the folder to the `CMakeLists.txt` file in the project root, next to the other libraries:

   ```cmake
   add_subdirectory(user/lib/libhello)
   ```

4. Add the library to the `LINK` option of every program that uses it:

   ```cmake
   serena_add_command(hello LINK libhello libclap)
   ```

   This links the library, makes its public headers available and makes sure that the library is built before the program.

The build stores the library in `build/release/product/lib/libhello.a`. Use `--target libhello` to build just the library.

### The SDK

A new library is automatically part of the SDK. Everything in its `h` folder is copied to the `include` folder of the SDK, except headers with a name that starts with two underscores (`__*.h`). Those are private to the OS. Add the `NO_SDK` option to `serena_add_library()` to leave the library out of the SDK.

### Adding Tests

Put the tests in the `test` folder of the library and create the file `user/lib/libhello/test/CMakeLists.txt`:

```cmake
# --------------------------------------------------------------------------
# libhello_tests: libhello tests
#

serena_add_test(libhello_tests
    LINK libhello
)
```

Then add the folder to the `CMakeLists.txt` file in the project root, next to the other tests:

```cmake
add_subdirectory(user/lib/libhello/test)
```

The build copies the test program to the boot disk. Add the `NO_BOOT_DISK` option if you do not want this.
