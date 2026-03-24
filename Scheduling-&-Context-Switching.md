The scheduler and context switcher is at the very heart of the Serena OS kernel. The scheduler decides which virtual processor should run at any given moment and the context switcher is responsible for executing the transition from one virtual processor to the next. It saves the integer and floating point state of the currently running virtual processor on the virtual processor's kernel stack and it then restores the state of the virtual processor that was chosen by the scheduler to run next.

## Quality of Service Classes

Every virtual processor belongs to a "Quality of Service" class. Each class defines the base priority at which the virtual processor should run, it defines by how much this priority can be dynamically adjusted by the scheduler in response to certain events and how exactly the scheduler should prioritize actions like wake ups.

Quality of service classes are organized in a hierarchy with the Realtime class at the top and the Background class at the bottom. A major goal of the Realtime class is to minimize latency from the time an event happens to the time when the vcpu is woken up. Additionally the priorities of vcpus in this class are fixed. In return a Realtime class vcpu is expected to block quickly and relatively frequently to free up CPU cycles for other vcpus. The goal of the Background class is to maximize available compute time. Members of this class receive the largest quantum and may use their quantum to the full extend to do computational work. In return members of this class will be interrupted whenever a member of a higher QoS class requests computational time.

Quality of service classes define a "quantum length". This is the time that a vcpu receives to do computational work and where it will not get interrupted except when another vcpu of a higher priority or higher quality of service class becomes runnable. Once a vcpu has consumed its quanta, another vcpu of the same or higher priority will be selected for execution. A quantum breaks down into "quantum ticks". The duration of a quantum tick is 16.67ms.

The following table gives an overview of the supported quality of service classes and how the scheduler treats a virtual processor that belongs to one of those classes. Classes are listed from highest to lowest quality level:

* SCHED_QOS_REALTIME:
  - fixed priority
  - no priority penalty applied
  - no priority boost applied
  - quantum length is 1 tick
  - quantum is restored on wakeup
  - minimized latency on wakeup
  - eg used for animations, video  & audio playback

* SCHED_QOS_URGENT:
  - dynamic priority
  - quantum length is 2 ticks
  - short latency on wakeup
  - eg used for I/O drivers

* SCHED_QOS_INTERACTIVE:
  - dynamic priority
  - quantum length is 4 ticks
  - short latency on wakeup
  - eg used for apps the user is interacting with

* SCHED_QOS_UTILITY:
  - dynamic priority
  - quantum length is 8 ticks
  - higher latency on wakeup
  - eg used for background cpu-bound jobs inside an interactive app

* SCHED_QOS_BACKGROUND:
  - dynamic priority
  - quantum length is 12 ticks
  - higher latency on wakeup
  - eg used for system wide or user specific cpu-bound jobs that should run on the background

* SCHED_QOS_IDLE:
  - fixed priority
  - shortest quantum of all QoS
  - may put CPU temporarily to sleep
  - used by the scheduler to consume unused CPU cycles

## Scheduling Rules

The scheduler implements a number of rules that control how a vcpu is selected to run next and how the priority of a vcpu is change over time in response to certain events. The following table lists these rules:
* A vcpu with dynamic priority receives a priority penalty and loses its quantum boost whenever it consumes a quantum without blocking or yielding to another vcpu
* The priority penalty of a vcpu is cleared if it blocks by calling a waiting function
* The priority penalty of a vcpu is halved if it yields by calling `vcpu_yield()`
* A non-realtime vcpu that is woken up may receive a priority boost. The boost decays by 1 point on each finished quantum
* The priority boost assigned to a vcpu is internally limited such that it can not cause the vcpu to move to a higher QoS class
* Both priority boost and penalty are removed from a vcpu when it is relinquished
* A vcpu that is preempted by another vcpu moves to the front of the ready queue that corresponds to its priority
* A vcpu that is woken up is moved to the end of the ready queue that corresponds to its priority

## Yielding to Another VCPU

You yield to another vcpu by calling the `vcpu_yield()`. Note that this simply yields the remainder of the current quantum tick to another higher or lower priority vcpu.
