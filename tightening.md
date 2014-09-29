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