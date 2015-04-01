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







Update model so that when it creates a new golem, that golem is added to the inactive queue on GBP

Update harvest and build behaviors so they go to the new queue.


Create queue for inactive behaviors.

Add 




Map of building -> behavior, if a behavior claims a building.

When a behavior that claims a building completes, remove it from the map.

if (behavior.getClaimedBuilding != null)
	buildingBehaviorMap.remove(

Need to phase out active behaviors list.

HashSet of claimed buildings?




behavior

failed:
	release items
	release 



should behaviors claim items, instead of buildings?

Could multiple golems possibly work on the same task?

How would they? Behavior structure needs to be changed.

Instead of buildings claiming items, 


WarrensGolemBehavior


Items marked as 'need to be harvested'?


BehaviorGeneratorUtil
-> Takes in items and creates harvest behaviors.
-> Takes in buildings and creates heat repair tasks.
-> Takes in buildings and creates construction tasks.

needsHarvesting && !isClaimed

behaviors should mark themselves as failed, so the GBP will automatically clean them out.


a building is demolished:
-> non-base : tell the base tile to handle it
-> base tile : fail all behaviors, release items,



No path


If a behavior is in the ToBeAssigned queue when it obsoletes, it might still get assigned but fail on "no path found".





Possible updates from the GUI:

A golem is now available -> 
New materials are available ->
The map updated (new structure) -> GBP now working with stale data. Dump calculated behaviors and restart.


















