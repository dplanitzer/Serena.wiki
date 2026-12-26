You use the `disk` command in the Serena shell to format, mount and unmount disks and to find out more about a disk. This page shows how to do this with a floppy disk in the second floppy drive.

## Disk Drives and Directories

Every disk drive has a name in the `/dev` directory. The floppy drives are called `/dev/fd0`, `/dev/fd1`, `/dev/fd2` and `/dev/fd3`. Only the drives that are connected to your computer show up there. Serena usually starts from the disk in `/dev/fd0`, so `/dev/fd1` is the first drive that you can use for your own disks.

You can not access the files on a disk through the name of the drive. You first have to *mount* the disk on a directory. The files on the disk then show up inside this directory. The boot disk comes with the directory `/Volumes/FD1`, which is meant for the disk in `/dev/fd1`.

These are the commands that you will use most often:

| Command | What it does |
|---|---|
| `disk format /dev/fd1` | Erases the disk and prepares it for use with Serena |
| `disk mount --at /Volumes/FD1 /dev/fd1` | Makes the files on the disk available in `/Volumes/FD1` |
| `disk unmount /Volumes/FD1` | Saves all changes to the disk and disconnects it from `/Volumes/FD1` |
| `disk info /Volumes/FD1` | Shows how big and how full the disk is |
| `disk geometry /Volumes/FD1` | Shows how the disk is organized physically |

## Formatting a Disk

A disk has to be formatted with the Serena filesystem (SerenaFS, or `sefs` for short) before you can store files on it.

**Formatting erases everything on the disk.** There is no confirmation prompt, so check the name of the drive and that the right disk is in it.

Insert the disk into the second floppy drive and enter this command:

```
disk format --type sefs --label "Games" /dev/fd1
```

The label is the name of the disk. You can leave it out. You can also leave out `--type sefs` because this is currently the only supported filesystem.

Formatting a floppy disk takes a while. The command shows its progress and prints `Done` at the end:

```
Formatting track: 160 of 160
Initializing filesystem...
Done
```

Add the `--quick` option if the disk has been formatted before and you just want to empty it. This only creates a new, empty filesystem and is much faster:

```
disk format --quick --label "Games" /dev/fd1
```

You can not format a disk while it is mounted. Unmount it first.

## Mounting a Disk

This command mounts the disk in the second floppy drive on the directory `/Volumes/FD1`:

```
disk mount --at /Volumes/FD1 /dev/fd1
```

You can now work with the disk like with any other directory. For example, this lists the files on the disk and then copies a file to it:

```
list /Volumes/FD1
copy helloworld.sh /Volumes/FD1
```

You can mount a disk on any other directory too, as long as the directory exists and no other disk is mounted on it. For example, this uses the third floppy drive:

```
makedir /Volumes/FD2
disk mount /dev/fd2 --at /Volumes/FD2
```

A write-protected disk can be mounted as well, but you can not change anything on it.

## Unmounting a Disk

Always unmount a disk before you take it out of the drive:

```
disk unmount /Volumes/FD1
```

Note that you specify the directory here and not the drive.

Serena does not write every change to the disk right away. It keeps the data in memory for a while because this is a lot faster. Unmounting automatically writes everything that has not been saved yet to the disk. So wait until the shell prompt is back and the drive light is off before you remove the disk.

**You may lose data if you remove a disk that is still mounted.** Inserting the disk again does not help. You have to unmount it and mount it again before you can access its files.

Serena does not unmount a disk that is still in use. It prints `Resource is busy` instead. Close all programs that use files on the disk and make sure that the current directory of the shell is not on the disk. For example, enter `cd /` and then try again.

## Showing How Full a Disk Is

The `disk info` command shows the size of a disk, how much of it is in use and its name:

```
disk info /Volumes/FD1
```

This is what it prints for an Amiga HD floppy disk that is 63% full:

```
Disk      ID  Size   Used   Free  Full  Status      Type  Name
/dev/fd1   5  1760K  1109K  651K   63%  Read/Write  sefs  Games
```

| Column | Description |
|---|---|
| Disk | The drive that the disk is in |
| ID | A number that identifies the mounted filesystem. It changes every time you mount the disk |
| Size | The storage capacity of the disk |
| Used | How much of the disk is in use |
| Free | How much space is left |
| Full | How much of the disk is in use, in percent |
| Status | `Read/Write`, or `Read Only` if the disk is write-protected |
| Type | The type of the filesystem |
| Name | The label that you gave the disk when you formatted it |

The sizes are shown in kilobytes (K), megabytes (M) or gigabytes (G) and are rounded up to the next full unit.

You can specify any file or directory on the disk. The command shows information about the disk that your current directory is on if you do not specify a path:

```
disk info
```

The disk has to be mounted. Specify the directory and not the name of the drive: `disk info /dev/fd1` does not show information about the disk in the drive.

## Showing the Geometry of a Disk

The `disk geometry` command shows how a disk is organized physically:

```
disk geometry /Volumes/FD1
```

This is the output for an Amiga HD floppy disk:

```
Disk      Cylinders  Heads  Sectors/Track  Sectors/Disk  Sector Size
/dev/fd1         80      2             22          3520          512
```

| Column | Description |
|---|---|
| Disk | The drive that the disk is in |
| Cylinders | The number of positions that the drive head can move to |
| Heads | The number of sides of the disk that are in use |
| Sectors/Track | The number of sectors in a single track. This is 22 for an HD and 11 for a DD floppy disk |
| Sectors/Disk | The number of sectors on the whole disk |
| Sector Size | The number of bytes in a sector |

Multiply the last two numbers to get the capacity of the disk: 3520 sectors with 512 bytes each are 1760K.

Which disk you see depends on the path:

| Command | Shows |
|---|---|
| `disk geometry` | The disk that your current directory is on |
| `disk geometry /Volumes/FD1` | The disk that is mounted on this directory |
| `disk geometry /dev/fd1` | The disk in this drive. The disk must not be mounted, but it does not have to be formatted with SerenaFS |

The last command also tells you if the drive is empty:

```
Disk      Status
/dev/fd1  no disk in drive
```

## Error Messages

| Message | What to do |
|---|---|
| `Resource is busy` | The disk is mounted already or still in use. See [Unmounting a Disk](#unmounting-a-disk) |
| `No medium found` | There is no disk in the drive |
| `Unknown filesystem` | The disk is not formatted with SerenaFS. See [Formatting a Disk](#formatting-a-disk) |
| `I/O error` | The disk can not be read or written. It is either damaged or has never been formatted. Try to format it without the `--quick` option |
| `Disk changed` | The disk was removed while it was mounted. Unmount it and mount it again |
| `Read-only file system` | The disk is write-protected. Unmount it, close the write-protect hole of the disk and mount it again |
| `No such file or directory` | Check the name of the drive and that the directory exists |

See the [shell command reference](https://github.com/dplanitzer/Serena/blob/main/user/cmd/shell/docs/Commands.md#disk-format) for a description of all options.
