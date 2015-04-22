What does a creative society excel at?

An ambitious society creates lots of golems and can handle more behaviors.


Disadvantages of creative society:
-Less golems.
-Higher mana cost.

What do higher quality golems contribute, that make them worthwhile over masses of golems?

Creative societies should encourage higher-tier golems, like Pearlclay, Earthenware, etc.
Creative societies should be diverse.

Creative societies should have golems learn traits, and pass those traits down to new golems.



porcelain golems
-very high mana
-very low clay
-no clay loss for completing tasks or movement.

crystalclay golems
-very high mana
-immune to heat


(Crystalclay, Pearlclay)
Malleable
-Low clay causes increased mana loss, but no threat of death.
-When this golem is saturated, it also recovers half as much as clay.


Focused Saturation
-Each level of Focused Saturation increases the mana distributed when using an obelisk.

Heat Diversion
-Each level of Heat Diversion decreases the heat caused by finishing behaviors.

Core Golem
-Decreases the mana depth lost from buildings.


The Mana Pool - Depth and Mana

House costs cumulative 1.0 mana.
Ladders cost .1 mana and cumulative .1 depth.
Deephomes cost cumulative 4.0 mana.

Cities have two resources in terms of how fast and how often you can build. These are Mana, and Depth.

Mana is the resource you use to construct buildings. It refills over time, and refills quicker if it's depleted.

Depth represents the maximum mana you can have in a city. The starting depth for a city is 10.

cumulative cost -> this cost increases for every instance of the given building that exists in the city.
for instance, House costs cumulative 1.0 mana.
The first house (0 instances) is free.
The second house (1 instances) is 1.0 mana.
The third house (2 instances) is 2.0 mana.

So, after building three houses, a city starting at 10 mana will have 7. This will naturally replenish.

Ladders have a cumulative depth cost of .1, so if you build five ladders:

.1 + .2 + .3 + .4 + .5 = 1.5 depth lost, so the maximum mana for the city would be 8.5.

When Mana > Depth, mana will decrease until it equals the depth. Mana can still be spent while this decline happens.

LORE:
Mana exists in 



to an extent, this cycle can also be terraformed; siphoning mana from the ground to artificially inflate the mana pool, or pump mana back into the ground 
so buildings






















What does the GBP behavior assignment thread touch?

-> the model.


1) Assign behavior weights.
-> Check if there was a model update during each assignment. Restart on a map changed update.

2) Assign behaviors.

3) Re-add failed behaviors to behavior queue, if applicable.

-> Could it be a heap? We'd only ever need 







(50, GA, A)
(30, GB, A)
(20, GC, A)

(80, GA, B)
(50, GB, B)
(60, GC, B)

(10, GA, C)
(20, GB, C)
(100, GC, C)

- first iteration
(50, GA, A)

- second iteration
(80, GA, B)

- third iteration
(80, GA, B)
(100, GC, C)

GA and GC are removed from active golem pool.

-new loop:

- first iteration
(50, GB, B)



Golem -> Point (behavior weight, behavior index);
Behavior -> List<Point> (inactive golem index, weight);
(same issue as before, holding onto 1000's of points for no reason)



10 * 10 = 100 weight checks, 100 stored values,

100 weight checks, 10 stored values (at maximum), no sorting

100 * 100 = 10000 weight checks, 10000 stored behaviors


Golem Thought: Conserve Saturated Mana
-> Earthenware Golems *always* take priority when considering tasks that use saturated clay.


Stoneware Golems
-> Immune to heat damage.

Warrens Golems
-> Can only do harvest tasks.
-> Higher weight on harvest tasks.

Earthenware Golems
-> 






A small creature,

-> with no outlandish beliefs.

-> devoted to the Great Body.
-> with a strong sense of piety.
-> that's ambitious in its desire to create new golems.

-> easily inspired by architecture.
-> with a knack for efficiency.
-> that takes pride in its ingenuity.

creative
-> obsessed with its own individuality
-> with dreams of grandeur.
-> that revels in its creativity

It is/has

Ambitious

INGENIOUS, TYPE A
driven by curiosity.

INGENIOUS, TYPE B
often distracted with thoughts of improvement.

INGENIOUS, TYPE C
hard-working, and adapts quickly to new ideas.

INGENIOUS, TYPE D
interested in teaching its methods to other golems.







Feldspar
- A compound created when patches of oversaturated clay are exposed to heat. Used for advanced ceramics and as a flux.


Unlike artificially saturated clay, naturally saturated clay does not release its mana when over-heated. Instead, its branches melt into a liquid state, and after rapid cooling, crystallize into small pockets of highly concentrated mana. New branches eventually grow, and if the process of melting them is repeated enough, feldspar is formed. 

jagged crystals

Naturally saturated clay is an anomaly of golem society.




Behaviors that get "bumped out" get re-queued for calculation.
