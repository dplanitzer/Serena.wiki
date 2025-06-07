Welcome to the Serena wiki!

Serena OS is what you get when modern operating system design and implementation meets vintage hardware. Serena OS is built around a pervasive preemptive and multi-user kernel. The kernel is object-oriented and designed to be cross-platform and future proof. It currently runs on Amiga systems with a 68020 or better CPU installed.

Serena OS is built around dispatch queues rather than threads. Dispatch queues are very convenient to use by applications because an application does not need to create and manage threads. Instead the application just schedules a callback with the queue that the queue invokes as needed. The queue itself then manages the acquisition and release of virtual processors as needed.

The kernel features a strong object-oriented design in terms of it's implementation but also in terms of it's user space interface. This means that processes, filesystem and driver instances are represented as objects in catalogs. A catalog looks and behaves like a directory of files from the viewpoint of applications. The driver catalog can be found at the /dev path, the process catalog at /proc and the filesystem catalog at /fs. An application may open a driver, process or filesystem entry to acquire information about the object.

The Serena OS API is very much inspired by the POSIX API. Inspired - because it is not a design goal of Serena OS to be an exact POSIX implementation. It will adopt POSIX concepts and APIs wherever it makes sense for Serena OS to simplify porting of existing software and as long as they do not conflict with Serena OS design goals.

Serena comes with the SerenaFS filesystem which supports POSIX style permissions and user and group ownership information.