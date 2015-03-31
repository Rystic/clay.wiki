What happens to a behavior?



Behavior cycling:

Behaviors are fed in via a queue. Behaviors throttled at two assignments per loop. This can be increased with buildings. Unassigned behaviors go to the end of the behavior queue, unless they are high priority, in which case they go to a separate queue.


Where are behaviors created?

-> From another behavior (harvest)
-> From a building being placed (constrution buildings)
-> From the RMP (conversion)
-> From buildings themselves (deconstruction, repair heat)
-> From the GBP (repair self, saturate self, store items, build golems)

What if all behaviors were created by one process?


BehaviorCreationProcess


Do buildings need an active behavior list?
-> building in use can be set if
--> the building is holding an item when it needs to be empty to be functional.
--> the building has been claimed.


Conversion handling

Necessary Behavior

Behavior assignment



Behavioral Normalizer

Golem Cores are the mental backbone of golem society. 



Golem Core: Optimization (default)
-> More tasks are considered at once, leading to more optimal decisions for task-assignment.

Golem Core: Conversion
-> Higher priority is given to conversion tasks and harvest tasks on conversion buildings. Multiple cores of this type reinforce this priority, but can lead to task-starvation (tasks never getting done because another task is always given priority).

Golem Core: Heat Avoidance

Golem Core: Understanding
-> Unlike Centres of Understanding, which allow research, Golem Core: Understanding let's that research carry over to other cities. 


Golem Cores help stabilize group-thought, allowing them to collectively consider more tasks.


Golem Cores could be eventually tied to city policies, such as throttling how many golems can be made, or allowing multiple golems to be built at once.


-> Check Obsolete condition.
-> Check required condition.



Item

claimed flag?

Level
int height


--------------------------------------


1) Get list of available buildings of the type the golem is seeking.



Level

























