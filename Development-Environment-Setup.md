This page describes the steps that are necessary to set up a development environment that is suitable to build the Serena OS specific build tools, ROM and boot disk. The instructions below are for Windows but they should work pretty much the same on Linux and macOS.

You should install an Amiga computer emulator emulator first. A good choice for Windows is WinUAE which you can download from [https://www.winuae.net/download](https://www.winuae.net/download). Download the WinUAE installer and run it. This will place the emulator inside the 'Program Files' directory on your boot drive.

Next download and install the VBCC compiler and assembler needed to build the operating system. You can find the project homepage at [http://www.compilers.de/vbcc.html](http://www.compilers.de/vbcc.html) and the download page for the tools at [http://sun.hasenbraten.de/vbcc](http://sun.hasenbraten.de/vbcc). The version that I'm using for my development and that I know works correctly on Windows 11 is 0.9h.

Add an environment variable with the name `VBCC` to your Windows user account. This environment variable should point to the VBCC folder on your disk. Also update the `PATH` variable such that it includes a reference to the `bin` folder inside the VBCC directory.

Note that you need to have Microsoft Visual Studio and command line tools installed because the Microsoft C compiler is needed to build the Serena OS build tools on Windows.

Finally install GNU make for Windows and make sure that it is also in your `PATH` environment variable. A straight-forward way to do this is by executing the following winget command in a shell window: `winget install GnuWin32.Make`.
