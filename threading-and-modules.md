behavior module:

assigns behaviors and handles behavior completion

takes in:
map events

building state module:

takes in:
tick events
map events


TickModule
HeatModule
BehaviorModule
GuiModule

How are personal behaviors handled in this system?
Create Golem should *NOT* be a personal task. It should be created if there is room for more golems.
Repair/Saturate are still high priority.
Idle behavior is an always interruptable task when the golem is doing nothing.


MapEventObserver - sent an event every time a map event occurs.
TickObserver - sent an event every tick. (60 ticks/sec)


store building data in json


Tick Module

TickExecutionThread
-> shouldn't have any logic other than decrementing ticks
-> if ticks start to overwhelm, can decrement multiple ticks at once
ie, if the main thread outpaces the tick thread, and the tick thread is 3 ticks behind, it can just decrease all tick values by 3 to catch up.
-> unregisters objects that have completed their ticks and sents an event about it.

TickCompletionThread
-> receives events from TickExecutionThread.
-> holds logic to handle what happens after tick is complete. (maybe? logic might belong to building itself)
-> TickObserver should have onTickComplete method that handles logic.