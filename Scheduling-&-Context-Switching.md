The scheduler and context switcher is at the very heart of the Serena OS kernel. The scheduler decides which virtual processor should run at any given moment and that context switcher is responsible for executing the transition from one virtual processor to the next. It saves the integer and floating point state of the currently running the virtual processor on the virtual processor kernel stack and it then restores the state of the virtual processor that was chosen by the scheduler to run next.

Every virtual processor belongs to a "Quality of Service" class. Each class defines the base priority at which the virtual processor should run, it defines by how much this priority can be dynamically adjusted by the scheduler over time and how exactly the scheduler should prioritize actions like wake ups.

The scheduler is free to reduce the priority of a virtual processor if it detects that the virtual processor is trying to monopolize the CPU. The virtual processor priority is reduced in this case to ensure that all scheduled virtual processors get a fair chance at running.

A priority level translates into a "quantum length". The length of a quantum determines for how long a virtual processor is allowed to run without the scheduler selecting another same-priority or lower-priority virtual processor to run. Note however that the scheduler is always free to interrupt the current quantum of a virtual processor to run another virtual processor of a higher priority in the same quality of service class, and especially of a higher quality of service class.

The following table gives an overview of the supported quality of service classes and how the scheduler treats a virtual processor that belongs to one of those classes. Classes are listed from highest to lowest quality level:

* SCHED_QOS_REALTIME:
  - fixed priority
  - smallest quantum
  - minimized latency on wakeup
  - eg used for animations, video  & audio playback

* SCHED_QOS_URGENT:
  - dynamic priority
  - longer quantum compared to realtime QoS
  - short latency on wakeup
  - eg used for I/O drivers

* SCHED_QOS_INTERACTIVE:
  - dynamic priority
  - longer quantum compared to urgent QoS
  - short latency on wakeup
  - eg used for apps the user is interacting with

* SCHED_QOS_UTILITY:
  - dynamic priority
  - longer quantum compared to interactive QoS
  - higher latency on wakeup
  - eg used for background cpu-bound jobs inside an interactive app

* SCHED_QOS_BACKGROUND:
  - dynamic priority
  - longest quantum of all QoS
  - higher latency on wakeup
  - eg used for system wide or user specific cpu-bound jobs that should run on the background

* SCHED_QOS_IDLE:
  - fixed priority
  - shortest quantum of all QoS
  - may put CPU temporarily to sleep
  - used by the scheduler to consume unused CPU cycles
