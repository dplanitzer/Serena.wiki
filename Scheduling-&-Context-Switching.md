The scheduler and context switcher are at the very heart of the Serena OS kernel. The scheduler decides which virtual processor should run at any given moment and the context switcher is responsible for executing the transition from one virtual processor to the next. It saves the integer and floating point state of the currently running virtual processor on the virtual processor's kernel stack and it then restores the state of the virtual processor that was chosen by the scheduler to run next.

## Quality of Service Classes

Every virtual processor belongs to a "Quality of Service" class. Each class defines the base priority at which the virtual processor should run, by how much this priority can be dynamically adjusted by the scheduler in response to certain events and how exactly the scheduler should prioritize actions like wakeups.

Quality of service classes are organized in a hierarchy with the Realtime class at the top and the Background class at the bottom. A major goal of the Realtime class is to minimize latency from the time an event happens to the time when the vcpu is woken up. Additionally the priorities of vcpus in this class are fixed. In return, a Realtime class vcpu is expected to block quickly and relatively frequently to free up CPU cycles for other vcpus. The goal of the Background class is to maximize available compute time. Members of this class receive the largest quantum and may use their quantum to the full extent to do computational work. In return, members of this class will be interrupted whenever a member of a higher QoS class requests computational time.

Quality of service classes define a "quantum length". This is the time that a vcpu receives to do computational work and during which it will not get interrupted, except when another vcpu of a higher priority or higher quality of service class becomes runnable. Once a vcpu has consumed its quantum, another vcpu of the same or higher priority will be selected for execution. A quantum breaks down into "quantum ticks". The duration of a quantum tick is 16.67ms.

The following table lists the available quality of service classes and their scheduling behaviors and limitations:

| Property            | Realtime | Urgent  | Interactive | Utility | Background |
|---------------------|----------|---------|-------------|---------|------------|
| Priority            | Fixed    | Dynamic | Dynamic     | Dynamic | Dynamic    |
| Priority Range      | 6 to -8  | 7 to -8 | 7 to -8     | 7 to -8 | 7 to -7    |
| Quantum Base Length | 1        | 2       | 4           | 8       | 12         |
| Quantum Max Length  | 2        | 3       | 6           | 10      | 14         |
| Quantum Boost?      | Yes      | Yes     | Yes         | Yes     | Yes        |
| Boost on Wakeup?    | No       | Yes     | Yes         | Yes     | Yes        |
| Scheduling Penalty? | No       | Yes     | Yes         | Yes     | Yes        |


## Boosts & Penalties

A virtual processor may receive a scheduling penalty or boost. A virtual processor which uses the CPU more than it is supposed to based on its current quality of service settings and which, because of this, starves out other virtual processors receives a scheduling penalty to force it to use the CPU less. Note that realtime vcpus do not receive this kind of penalty and thus these kinds of virtual processors are expected to play by the rules exactly and not use the CPU more than absolutely necessary. The scheduling penalty is reduced every time a virtual processor blocks.

A virtual processor may receive a priority boost when it is woken up. This boost decays over time. Another form of boost is the quantum boost. This is one of the process-level scheduling parameters that a virtual processor inherits from its process.

## Process-level Scheduling Parameters

A process defines scheduling parameters that influence the scheduling behavior and decision making for all virtual processors running inside the process. Note that realtime vcpus are typically exempt from those scheduling parameters.

The first scheduling parameter is the nice value. The nice value is an integer in the range 0 to 64 where 0 means that no nice should be applied and 64 means that the maximum possible nice should be applied. The nice value effectively reduces the priority and even the scheduling class of a process and all its vcpus. The quality of service class is reduced to the next lower class every 16 nice steps.

You would use the nice scheduling parameter to reduce the global compute impact of a process on the system.

The second scheduling parameter is the quantum boost. This scheduling parameter allows you to lengthen the quanta that every vcpu in the process receives based on its quality of service. This makes it possible to grant more compute time to a process when it e.g. runs in the foreground or is in general of more importance to the user.

## Yielding to Another VCPU

You yield to another vcpu by calling the `vcpu_yield()` function. Note that this simply yields the remainder of the current quantum tick to another higher or lower priority vcpu.
