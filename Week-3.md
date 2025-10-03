Week 3
Process Management
The CPU runs a bunch of programs at once, and each running program is called a process. A process can be a user program, a system task, or background work like spooling. To function, processes require resources like CPU time, memory, files, and I/O devices. The OS manages all processes by creating and deleting them, suspending and resuming them, and handling synchronization and deadlocks. Basically, processes are the units of work in the system, and the OS ensures that resources are shared fairly and efficiently.

terms:
Spooling – a system task that manages input/output operations (like printing).
Deadlock – a situation where processes are stuck waiting for each other’s resources.
Process synchronization – coordinating processes so they run in a safe and consistent order.

Memory Management
Memory is one of the most important system resources, but it is limited compared to the growing size of modern programs. The ideal memory would be infinitely large, fast, and permanent, but since this is not possible, the operating system organizes how memory is used. The OS keeps track of free and used areas of memory and allocates space to processes using methods like partitioning, segmentation, and virtual memory. Partitioning divides memory into sections for processes, while virtual memory lets a program use more memory than physically available by swapping data to disk when needed.

terms:
Partitioning – dividing physical memory into sections to assign to processes.
Segmentation – splitting memory into logical sections (like code, data, stack).
Virtual memory – gives programs the illusion of having more memory than the computer physically has.
Paging – breaking memory and programs into equal-sized chunks for easier management.
