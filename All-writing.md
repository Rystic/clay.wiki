What happens to a behavior? test



Behavior cycling:

Behaviors are fed in via a queue. Behaviors throttled at two assignments per loop. This can be increased with buildings. Unassigned behaviors go to the end 

of the behavior queue, unless they are high priority, in which case they go to a separate queue.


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
-> Higher priority is given to conversion tasks and harvest tasks on conversion buildings. Multiple cores of this type reinforce this priority, but can 

lead to task-starvation (tasks never getting done because another task is always given priority).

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







-------------------

Obession with Fish

Clean Freak

Religious Fanatic (worships a part of the ship)

Historian (obsessed with the Ship, wants to turn it into a museum)

Blueophile

Wants to record a show.


Server Starts
-> Create map, create links.
--> Create starting positions.

Client Starts
-> Request the next player ID from the server (Atomic Number).
-> Use the returned ID to create a PlayerEntity, broadcast it to the server.

Server gets PlayerEntity
-> Assign a position to the player.




Hunger
Health
Energy
Morale





Client starts.
Client gets the next unique ID from the server.
Server creates a Player character in the model for the client.


registerClient();
-> Server sends back:
--> Client ID number
--> Snapshot of the model.

The Plague of Desolation is an under-researched and poorly understood disease. It seemingly produces symptoms at random, getting worse if left untreated.
Medication does exist to treat the Plague, but does not cure it. Instead, it can heal the symptoms the host experiences.

Plague of Desolation:
Produces 1 minor symptom if the host has less than 3 other symptoms.
Produces 1 medium symptom if the host has between 3 and 5 symptoms.
Produces 1 major symptom if the host has over 5 other symptoms.

Everyone on the ship receives a cut of the loot when something is sold.
Merchants are the only ones who can buy/sell items.













----------------



spend a worker -> get a tile's nectar and food.

end of round
+2 food for every worker


queen, worker, 3 food -> create colony

temperature

1: naturally temperate tiles become warm
2: naturally chilled tiles become temperate
3: naturally warm tiles become hot
4: naturally cold tiles become chilled
5: naturally cold tiles become temperate, naturally chilled tiles become warm

liquid gel

Crystal-leg

*During weather augmentation, only pay the nectar cost.
*Cold colonies generate an extra VP at the end of the round.
*Non-cold colonies generate an extra conquest point.







------------


A golem is created -> Homescreen queues the golem into the GBP's inactive golem list.



A golem completes a behavior in any way -> the behavior is reported as complete to the GBP. It then assesses if the behavior failed or succeeded. If it 

succeeded, the behavior is removed from the active behavior list. If it failed, and if the behavior was a city behavior, it is pushed into its proper 

failure list. The golem is marked as invalid on the behavior, if necessary.

Behaviors need a way to be variable if different types of golems do them. For instance, ingenious golems should be able to create a pearlclay golem with 

one pearlclay and 16 saturated clay. Ambitious golems should be able to convert higher amounts of saturated clay into bricks all at once.

Behavior teaching: 
	There is a small chance, based on golem personality/psychology type, that a golem might do a task different than they normally do. As long as their 

personality isn't recessive (ambitious when the city is creative, and vice versa), it increases the chance for other golems of the same personality to do 

the behavior that way. After a certain number of times, the behavior can start being done by the adjacent personality type (ambitious <-> ingenious <-> 

creative). If a single golem of that type does the behavior, it is considered learned for that personality, and moves onto the next personality (if 

applicable). If every personality learns the behavior, it becomes the new norm, and all future behaviors will be done that way. Likewise, if there are no 

golems of the other personality types, or just creative/ambitious and ingenious, only one/two personalities need to learn a behavior to ingrain it.

The number of learned behaviors is limited to the number of Centres of Understanding in a base. The golem keeps the way he learned with it, so even if they 

are transfered to another city, they continue using the learned way.

Behaviors need:
	Weight
	Personality Weight Modifier
	Pyschology Weight Modifier
	Obsolete Condition
	Obsolete Cleanup
	Require Condition
	Require Items
	Is Teachable


Behavior Assignment Thread walkthrough:

What if a golem is killed after claiming items, and its claiming obsoleted a harvest task?

Check pending behaviors ->
	Remove behaviors that are obsolete.
	Do proper cleanup, if necessary (to handle above question about killed golems claiming items)

Check pending inactive golems, and add them to the inactive list.

BAT has inactive golems ->
	Check if the golems require any necessary behaviors.
	Check if there are pending behaviors. ->
		Calculate behavior weights.
		Determine best behaviors.
		Do not claim items, only check inventory.
		Check if a map update caused stale data. Otherwise, begin assigning behaviors.



----------



Mana Pipes would increase the output of our Crucibles.
EFFECT: Golems will upgrade Crucibles using x4 Mana Pipe.



House -> Deephome (Creative)
Ladder -> Inert Ladder (Ingenious)

Core Thought:
(Ambitious) Crucible -> Vessel
(Ingenious) Foundries -> Piped Foundry
(Creative) House -> Deephome



--------------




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

Ambitious, TYPE D
It works tirelessly to bolster the population.

INGENIOUS, TYPE A
driven by curiosity.

INGENIOUS, TYPE B
often distracted with thoughts of improvement.

INGENIOUS, TYPE C
hard-working, and adapts quickly to new ideas.

INGENIOUS, TYPE D
interested in teaching its methods to other golems.





All behavior cleanup is done in the behavior assignment thread.






Behaviors that get "bumped out" get re-queued for calculation.





-------------


idiot - always picks a random move.
coward - always picks the move with the fewest possible 'behind' moves.
aggressive - values moves to crash into other players, or get close to other players.
greedy - always picks the move that can move it the farthest.
home sick - values moves with a high chance of landing on its own color
speedster - always rolls a d8.
beancounter - values smaller rolls if it is ahead in score.

Calculating a move's risk.

%chance to land on a tile that belongs to you
%chance to land on a tile that opposes you
%chance to land on a tile neutral to you

ai calculates all the possible positions it can land.
for each tile, the score is the number of spaces away from the player that tile is.
tiles behind the player have a negative score.
all scores are added to determine the final weight of the move.

scores are modified by personality:

aggressive:
	if a tile is the same tile as another player, and the tile is the AI's color, x8
	if a tile is the same tile as another player, x4
	if a tile is within two spaces of another player, and the tile is the AI's color x4
	if a tile is within two spaces of another player, x2

coward:
	all negative scored tiles, x2

greedy:
	ignores rules, picks move if it has a single tile with the highest score

home sick:
	if a tile is the same as the AI's color, x4



----------------


Engi -> More events that repair your hull.

Engi with a hacking device being controlled by a ship.
> Counter hacking (gain engi and hull repair)
> 

Philantrophist Slug

Mantis and his Mate
He was bought as a slave
>Side with the Male.
>Side with the Female.
> (Mantis Crew) Kill the Male, mate with the Female.
> (Zoltan Crew) Negiotiate
> (Mantis Pheramones)

Mantis and his Mate
Mantis Nest
Mantis doesn't know how to fly the ship.

Crew of Immortal Rockmen

Zoltan 3rd, 4th, and 6th Tribunal
(Zoltan Crew) Warn the 9th Tribunal

"HELLO."
> Ignore it.
> Hello?

>"IS THERE A HUMAN?"
> No.
-> "GOODBYE."
-> "THEN DIE. I WILL MAKE YOU FOOD FOR MY PET."
-> In the distance, a rock ship uncloaks. Its weapons are charging up...
> (Human Crew) Yes.
-> "HELLO HUMAN. WILL YOU BE MY PET?"
--> No.
---> At first, no new messages appear. Then, across all screens,
---> "I'M SORRY HUMAN."
---> ... And just like that, everything goes dark. Whoever, or whatever, was trying to contact you seems to have given up. There are no signs of nearby 

ships, so the source of the message is lost.
--> Yes.
---> "DON'T WORRY HUMAN. I WILL FEED YOU."
The screens go dark, and a rockman teleports onto your ship. Upon seeing your human crew, he rushes faster than any rockman you've ever seen to hug them. 

"I WON'T CRUSH YOU. I KNOW YOU ARE SOFT", he says, and he's true to his word. He smiles and professes his love for all of humanity.

A few hours later, your crew has finished interrogating him. The rockman had been living in the wreckage of a human ship for nearly a century, with only 

some old holo-vids on the history of humanity to keep him entertained. After decades of watching these videos, he developed a fascination with the human 

race, and was determined to have a human of his own. In truth, the rockman's desire for a 'pet' was more of a desire for a human friend, which he thought 

would love him back if he 'fed' it.

Strange, but harmless, he can barely contain himself when you tell him you're part of the Federation. He declares his loyalty to you and all humanity.

> (Zoltan Crew) Why?
-> "I WANT A PET HUMAN."
--> "Humans can't be pets. If you try to trap them, they'll end up hating you."
---> "BUT I LOVE HUMANS. I WILL FEED THEM."
---> We also love humans. We fight for the Federation, which protects humans.
----> Suddenly, the word "FEDERATION" splashes across all monitors. Just then, a rockman teleports onto your ship. He professes his loyalty to you. "I KNOW 

THE FEDERATION. THERE ARE NO HUMANS HERE, BUT I WILL FIGHT FOR HUMANITY", he proclaims loudly. He seems slow, but after a few hours of interrogation, he 

seems to know more about the Federation than you do...
----> Get a rockman.
--> "We have no humans here, but there are some chasing us."
---> "GOOD. I WILL FIND A PET."
---> (Fleet delayed one jump.)
--> "I think making a human your pet would make it unhappy."
---> "NO! I WILL LOVE IT. I WILL FEED IT. YOU WON'T STOP ME."
---> Ship battle.



--------------------------------



Pressing 'SPACE' will cycle through the main menus. You can also cycle through the menus by clicking on the arrows in the top right corner.

The Building Menu is for placing buildings, and reading building information.

The Resource Management Menu shows you what resources your golems have in stock, and let you manipulate what you want.

The Golem Roster Menu shows you how many golems you have, and what they're up to.

---

On the Building Menu, clicking on a category will pull up the list of related buildings.

Clicking an icon for a building will select that building for you to place.

Press 'TAB' to see the general information for a selected building.

---

Select the building you wish to build from the building menu. The four base buildings to get society running are: Crucible, House, Obelisk, and Sculptors' 

Studio. These are all listed under the 'Basic Needs' category.

Left-click on an empty space connected to the ground to create a Clay Block. You can do this regardless of what building you have selected.

Left-click on a Clay Block to build a structure out of it. Some buildings have multiple tiles (like Obelisk), and thus need multiple Clay Blocks.

Press 'TAB' while the Building Menu is selected to see the general information for a selected building.

The pattern of Clay Blocks a building needs will be in the general information. This is called the 'Building Pattern'.

The highlighted block in the building pattern is where golems will build the structure from. They must be able to reach this tile.

Some buildings need resources moved to their tile before they can be constructed. The total resource cost will be in the general information.

Most buildings can have other buildings built on top of them. Buildings that can't will be marked as 'non-support' in the general information.

Right-click on a building will select that building type on the Building Menu (eyedropper tool).

Shift-Left-click on a building will mark it for deletion. Golems will be instructed to remove the building. This *cannot* be undone.

Advanced buildings might have buildings other than Clay Blocks in their building patterns.

---

Saturated Clay is the most basic resource in the game. All resources are derived from it.

Saturated Clay is produced periodically at a Crucible.

If there is a path from a Crucible to a Storage, golems will automatically harvest Saturated Clay and put it away.

If a golem uses a piece of Saturated Clay at an Obelisk, it becomes a piece of Inert Clay.

Resources are grouped into two families: clay, and mana.

The lowest tier resource for the mana family is Saturated Clay; the lowest for the clay family is Inert Clay.

Higher-tier resources are typically created out of lower-tier resources in the same family.

Conversion buildings are a subset of buildings that do the conversions from low-tier to high-tier resources.

---

Right-clicking a resource icon will tell you the buildings used to create that resource, and what the input to create that resource is.

Current stock is how much of a resource you currently have. Desired stock is how much you want to have.

If current < desired, golems will attempt to use every available conversion building to create more of that resource.

Desired stock can be adjusted with the '+' and '-' buttons next to a resource. You can set what percentage of a family should be that resource.

---

Golems have two necessities: clay, and mana.

Both necessities naturally deplete as a golem goes about its business.

Low clay is referred to as 'brittleness'. Low mana is referred to as 'de-saturation'.

Golems need Saturated Clay to maintain themselves.

Saturated Clay is produced periodically at a Crucible.

If a golem is brittle, it will automatically use a piece of Saturated Clay at a House to repair itself.

If a golem is de-saturated, it will automatically use a piece of Saturated Clay at an Obelisk to re-saturate itself.

Using an Obelisk to restore mana also slightly increases the mana for all golems in the city.

Prolonged brittleness risks the golem breaking into pieces (death).

Prolonged de-saturation has a lower risk of death, but slows the golem, and causes the golem to generate extra traffic.

Eventually, a de-saturated golem will slow to a still, and die.

---

Golems use Sculptors' Studios to create more golems.

A piece of Inert Clay and two pieces of Saturated Clay go into creating a new golem.

The number of allowed golems is equal to the number of Houses or house-derived structures (eg, structures with Houses in their building pattern).

If golem count <= house count, no new golems will be made.

This restriction only applies to Clay Golems (the default). Other golems use different housing.

Right-clicking on a golem's icon in the Golem Roster menu will give you general information about that type of golem.

General Navigation
--
Building Menu
Creating Buildings
--
Golem Roster Menu
Golem Needs
Creating New Golems
--
Resource Families
Resource Management Menu








Sealant + Inert Clay = Ceramic Gears



Ceramic Golems
--------------
Low mana.
Average clay.
Poor climbing speed.
Can scale clay blocks like a ladder.

Sealed Golems
-------------



Sealant + 3 Inert Clay = 6 Ceramic Gears + 1 Casing

Ceramics ->
Ceramic Gears can be installed into any building from the Architecture category.
Tile needs a nearby power source to be queued for a ceramic upgrade.
Half-power reduces cost of traffic.
Full-power speeds up golems moving through the tile.
Ceramics reduce the maximum that a Mana Battery can charge.







--------------------



Active
-Create a spore cloud that lasts 3/4/5/6 seconds.
-Does 10/20/30/40 damage per second, and applies one Spore stack per second.
-Units in the cloud slowed equal to the number of spore stacks they have.
-Units that die burst into smaller clouds that do reduced damage (5/10/15/20) but also apply Spore stacks.
-Bonus regen standing in main cloud 2/4/6/8.
-Bonus regen standing in small cloud 1/2/3/4.

Passive
-Increases base HP regen by 1/2/3/4.
-Add 3/4/5/6 Spore stacks when attacking.
-Add 1/2/3/4 Spore stacks when being attacked.
-Increase duration of Spore stacks by 1/2/3/4.

Passive
-Aura with radius 200/300/400/500 adds Spore debuff every 4/3/2/1 seconds.
-Timer on Spore debuff does not tick down for units in this radius.

Ultimate
-Units have Spore stacks purged.
-Magic damage equal to 40/50/60 for each stack purged this way.
-Heal for an equal amount.


Spore Debuff
-4 second duration.
-Myconid deals bonus damage to units equal to Spore stacks they have.
-Reduce incoming damage (to Myconid) from units equal to Spore stacks they have.

-------------------







Ambitious/Type D
It strives to build more golems for the Great Body.

Ingenious/Type A

It quickly comes up with clever solutions.
It is extraordinarily inventive.

Ingenious/Type D
It shows interest in other golems
It cares deeply for other 




------------------


http://www.reddit.com/r/worldnews/comments/21v90u/british_sniper_in_afghanistan_kills_six_taliban/cgh76qm



To the Moon

Secondhand Lions.


Maj'Eyal


--------------------



Bedderbudder Affinity
* Start with an extra life.
(2nd tribe)

Appleseed Affinity
* Whenever you roll doubles, whatever tile you land on grows an apple tree. Players who would normally pass through this tile are stopped, and the tree is 

removed.
(6th tribe)

Marigold Affinity
* If you win the game in any way, you may choose a living player of the opposite gender to win the game, as well. The victory changes from whatever it was 

to a co-op victory.
(7th tribe)

Mesanon Affinity
* Cannot attack Lunanon players.
* If a Lunanon player wins the game, you win the game, as well. The victory changes from whatever it was to a co-op victory.
(8th tribe)

Lunanon Affinity
* Cannot attack Mesanon players.
* If a Mesanon player wins the game, you win the game, as well. The victory changes from whatever it was to a co-op victory.
(9th tribe)

Puddlemouth Affinity
* Immune to poison damage.
* If another player kills you, they lose a life. This effect only happens if they are the ones initiating combat.
(14th tribe)

Mizzle Affinity
* 





----------------






1001441704



Properly update the XML to use child nodes.

Remove volatile from list in Golem Behavior Process.

Get tiny bit of logic out of Architecture Effect.

Make sure the building pattern can't spill out of the building pattern box.

Properly name tasks and behaviors.

Move as much logic as possible into the properties file.

Remove as many string constants as possible (maybe make a properties file for blocks?).

>repair.properties

pearlclay.population.building=mana-battery:1 (how many pearlclay golems each mana battery supports).
pearlclay.population.shared= (what other species of golem have a shared population with this type, ie Earthen and Stoneware)
pearlclay.repair.input=saturated-clay
pearlclay.repair.output=inert-clay
pearlclay.repair.building=mana-battery
pearlclay.repair.tick=80
pearlclay.repair.clay=50
pearlclay.repair.mana=25

converstion.tick=
conversion.input=
conversion.output=
conversion.heat=

>build-golem.properties

pearlclay.studio=pearlclay-studio
pearlclay.parent.golem.personality=any:ingenious
pearlclay.parent.golem.golemanity=0:paragon,2,elitist,1,laborer,3,influential,0
pearlclay.input=pearlclay,2:pearlclay,1,saturated-clay:20
pearlclay.output=none:inert-clay,16
pearlclay.tick=250:500

elitists search the list for their personality, instead of just stepping through the list.

stoneware.parent.golem.personality=none:ambitious
stoneware.parent.golem.golemanity=3:0

behaviors may need to specify which attempt failed.

How can I test when a conversion building fails to close its task?

-> Building just Foundries could force the issue.
-> Integer count wants one extra item of each type before it will create a conversion task? RMP line 86
-> Are conversions all targeting the same building?! RMP line 99, not creating a new array of params each time, and params include active building.
-> Put in a log for remove active behavior, to check if the behavior is actually in the list of active behaviors.



Some golems are born broken. No one knows why. Some say they have been forgotten. Was it worth it to extinguish what little life they had? Golems don't 

speak out for the weak. When their time comes, who will speak for them?



Knowledge branch. Opposed to other branches, these techs automatically become available to research after you've completed a number of other techs.

Thirst for Knowledge (three tiers) - each tier counts as two slots for technologies. Increases the chances of creating Paragon golems.
"We think, therefore, we are." -The Builder Golem

Urban Architecture (two tiers) - Reduces House cumulative cost by .75 DEN per tier.
"A house is not a simple structure. Like us, it is part of a network, and to build a new house is to reconstruct that network."

Check how many comparisons the quicksort is doing.


Ambitious/Type D
It strives to build more golems for the Great Body.

Ingenious/Type A

It quickly comes up with clever solutions.
It is extraordinarily inventive.

Ingenious/Type D
It shows interest in other golems
It cares deeply for other 



-------------------





A major threat to infrastructure is heat. Heat causes buildings to become brittle in the same vain golems do by going about their lives. However, repairing 

a brittle building is tricky. Unlike golems, buildings can't just take a piece of saturated clay and melt it into their bodies. Instead, <r>Sealant</r> 

must be applied. Sealant is a semi-liquid that's just slightly more malleable and much more substantial than satured clay. Golems can pump sealant into 

cracks and other hard to reach parts of buildings to repair them. Note, sealant doesn't prevent future heat damage, it just fixes some of the damage heat 

has already done.


"We take an entire pile of saturated clay, hook them into the 

The result is a tiny lump of saturated clay, with all the surface impurities melted off. We have named it Pearlclay."


"See what it makes, crush it, see what that makes, crush it again, and see how long we can keep that going."




When you start, there will be only two catagories you need: Architecture, and Basic Needs.

Your golem needs a few things to survive!

A Crucible (icon), for producing saturated clay. Golems use saturated clay to keep themselves alive.

A Storage (icon), so the golem has somewhere to put the saturated clay from the Crucible.

A House (icon), which lets the golem repair itself with saturated clay.

An Obelisk (icon), which lets the golem replenish its mana (its fuel). Note, an Obelisk needs four pieces of saturated clay to be built. Make sure to have 

a small stockpile in storage before constructing this!

Once you have these four buildings, your golem can maintain itself. Filling that storage will take some time, so while your golem does that, you can 

experiment with other things.


---

By now, your golem is lonely. It's time to fix that by building a Sculptor's Studio (icon). This building requires inert clay to be constructed. You'll get 

a piece of inert every time an Obelisk is used, so it shouldn't take long to muster up the resources. Next, build a few more houses. The number of golems 

that can be produced is equal to the number of houses that exist. After the studio is up, and multiple houses have been placed, eventually your golem will 

realize how lonely it is and go make a friend.



-------------









Besides Saturated Clay, all resources are derived from other resources. Without guidance, golems would have no idea when to stop producing a resource when 

given the industry to create it. The resource menu gives you a means to manage this, with little micro.

Resources are divided into two families: clay, and mana. Both have a head resource (inert clay and saturated clay, respectively). Most





Basics
-> The Resource Management Menu

All resources, except for two, are produced by processing other resources. without guidance, golems would have no idea when to stop producing a resource 

given the industry to create it. The resource management menu lets you throttle their behavior, setting points to cut off production, that scale with the 

total number of resources you have in stock.

-> Resource Families

Resources are divided into two general families: mana, and clay. Both have a head resource (saturated clay and inert clay, respectively) that play a large 

role in creating other resources. Typically, Higher tier resources produce from lower tier resources in the same family.

Head resources are unique in that they produce naturally: saturated clay comes directly from Crucibles, and inert clay is created whenever a mana-dependent 

reaction occurs (like powering an obelisk).


-> Current Stock

Current Stock represents how much of a resource you currently have in storage.

-> Desired Stock

Desired Stock is how much of a resource you want to have in storage. If Current Stock < Desired Stock, golems will keep trying to produce that resource.

-> Percentage of Family



->Tips

Clicking on a resource icon shows you what it takes to produce that resource, what building(s) can do it, and gives a general description of the resource.

Inert clay is a byproduct of using saturated clay, and will naturally accumulate as you build more mana-based industry.

Some resources consume items from the other family. For instance, Stoneware Brick uses mana pipe in its creation.

Under-quota items will continue to be consumed if another under-quota item needs it for creation.

You can't increase or decrease the percentage for the head of a family (saturated clay for mana, inert clay for clay). Instead, when you increase the 

percentage of an item, the family head's percentage decreases, and when you decrease the percentage on an item, the family head's increases.

You can't increase the percentage of an item if the family head's percentage is 0%.

The family head being under-quota will cease all production in the family. If you want to avoid this, set the family head down to 0%.



-------------------




Awoi'erer
Poirwa

Poirna
Piorna
