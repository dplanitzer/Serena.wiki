A process is an application or command line tool which a user runs to get some work or job done. A process which is started at one point and then continuously runs in the background to offer a service to other processes is known as a daemon or service process.

Every process manages a set of resources:
* a set of virtual processors
* an address space which manages all memory allocated to the process
* a table of I/O channels representing things like files, directories and open connections to a device driver
* a user and group id which specifies the identity of the user who owns the process

Processes automatically track their resources: all memory and virtual processors that have been allocated to a process and all open I/O channels are automatically closed and freed when the process is terminated.
