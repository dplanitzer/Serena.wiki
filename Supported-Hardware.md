This page lists the hardware that Serena OS supports and explains how to configure an emulator so that it behaves like the real hardware.

## Computers

The following computers are supported:

* Amiga 1200 with an external 3.5" HD floppy drive connected
* Amiga 2000 with a 68030 or 68040 accelerator card installed and an external 3.5" HD floppy drive connected
* Amiga 3000
* Amiga 4000
* Amiga 4000T

## CPU and FPU

The Motorola 68020, 68030, 68040 and 68060 CPUs are supported. The 68040 is the recommended CPU.

An FPU is optional. Serena recognizes the Motorola 68881 and 68882 FPUs and the FPUs that are built into the 68040 and 68060.

## Chipset

The original chipset (OCS), the enhanced chipset (ECS) and the AGA chipset are supported.

## Memory

Serena requires at least 1MB of RAM. Up to 2MB of Chip RAM are supported.

Serena detects Zorro II and Zorro III RAM expansion boards automatically and uses their memory.

## Floppy Disk Drives

The boot floppy disk drive has to be a 3.5" HD drive. The boot disk itself is a 3.5" HD (1760KB) disk. 3.5" DD and 5.25" floppy disk drives are supported as additional drives, but Serena can not boot from them.

## Running Serena in an Emulator

You can run Serena in an Amiga emulator if you do not have a real Amiga. [WinUAE](https://www.winuae.net/) is a good choice for Windows. Configure it for one of the computers listed above and then check the settings below. See [Running Serena OS](https://github.com/dplanitzer/Serena/wiki/Running-Serena-OS) for how to set up the ROM and the boot disk.

### CPU and FPU Settings

By default, WinUAE may emulate instructions that the real CPU does not implement. Software that uses such an instruction then works in the emulator, but fails on a real Amiga. Turn this off on the "CPU and FPU" page:

| CPU | Uncheck these options |
|---|---|
| 68040 | "Unimplemented FPU emu" |
| 68060 | "Unimplemented CPU emu" and "Unimplemented FPU emu" |

Also change the FPU emulation mode from "Host (64-bit)" to "Softfloat (80-bit)". The Motorola FPUs implement the IEEE 754 standard and calculate with 80-bit extended precision. The "Host (64-bit)" mode uses the FPU of your PC with just 64 bits instead, which means that results may be rounded differently. It also does not set the floating-point exception flags. The "Softfloat (80-bit)" mode is slower, but emulates all of this accurately.

### Floppy Disk Drive Settings

Set the type of the floppy disk drives to "3.5" HD" on the "Floppy drives" page.
