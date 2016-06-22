#wip considerations for branches

##bugs

* causing a planet to be temporarily hostile to you by provoking its government which is currently friendly causes bribes-to-land to be accepted but you're unable to land

* game does not gracefully handle non-existent systems and especially planets during player load, segfaults when querying a non-existent planet's government, map screen can segfault with wrong system or map info, ships can get lost, invalid systems/planets typically come about from mods, some day a change in game files or mod toggling might cause this to be a larger issue so it should be addressed  
most reasonably the game could default missing info to the sources determined in StartConditions.cpp

* npc dagger can't seem to repair player, check if escort dagger can  
I think this is because refueling and repairing are the same action or check  
^ related to https://github.com/endless-sky/endless-sky/issues/1230 ?  
Ship::Board reveals that repair can happen without refueling, so ships are capable, likely an issue with checking for repairs using CanRefuel instead of checking if a ship needs repairs more than fuel  
my korath chaser was able to repair my bactrian before docking to it, given that, you're likely looking for differences in between escort and individuals.  
I've also seen korath chasers repair npc korath raiders, what is the difference between dagger and chaser?

* if you map a maximum distance route: when you're currently jumping to hyperspace you've just paid your fuel cost but you're not in the next system yet, if you hit 'm' during this period the route on the map will claim you're able to make one less jump than you actually can, almost certainly because it's checking against your now diminished fuel ammount vs the system you're technically still in. once jump completes this fixes itself but is odd and potentially confusing to people. should probably go ahead and set your current system to the next one when fuel is paid

* recently saw route displaying my first jump as green and the rest as yellow but the only ship with so little fuel for one jump was disabled so technically couldn't make any jumps and was many systems away  
^ https://gist.github.com/MarcelineVQ/2feb06b48182ecc61a76a91327cc793e

* in the shipyard/oufitter mechanics tooltips can show up when you hover over the buy/sell/leave buttons if your fleet is large enough that the fleet/ship-info section can be scrolled.  
^ possible fix example https://github.com/endless-sky/endless-sky/pull/850/files

##mechanics

* escorts are currently aware of wormhole and system connections the player isn't

* dead ships shouldn't cause yellow course plotting, they're dead not 'unable to jump'

* outfitter should check if you have a slot free to equip as weapon/turret before saying you can't buy it or don't have space for it

* enemy ships should try to capture you when you're disabled, otherwise why have a capture defense stat for the player

* when you request fuel from an escort and it can supply enough for your jump but won't have enough for itself after, it should still provide you with it

* when you have deploy-fighters toggled off, fighters you have just captured try to dock but when in combat they  don't trigger their parent to stay still so they can dock quickly, typically causing them to get disabled/destroyed due to their low hp

* having just a single ship causes yellow course plotting on map

* you can scroll the outfits/ships farther with arrow keys than mousewheel in shopscreen


##enhancements

* when in space and you select a ship from your fleet on the info screen, there should be a button to exit info screen with that ship targeted

* no-room-for-cargo-on-liftoff dialogue was done by author, good addition but when ask occurs it just says cargo which is vague, reasonable to tell you it's dumping outfits if it is since it may be hard to get them again

* allow dump-all-cargo on info screen to dump outfits if there's no regular cargo  

* outfitter screen available on any planet, limited to what's on your ships and in cargo if no Outfitter present, possibly mass limits to keep planets with real outfitters more relevant?

* add brake key to halt flagship, consider braking using hold fleet button?

* prioritize boarding by ship value in some reasonable way, alt b?

* allow planets to move very slowly and also time to pass while sitting in a system

* selecting multiple ships in shipyard should display total value somewhere, possibly also in outfitter  
a reasonable solution to avoid UI squish is to just display the total during selling confirmation  
NOTE: determine what happens to the confirmation dialogue if you sell a massive number of ships at once

* 'total:' row in bank tab might as well be a 'totals:' row and display total principals as well as payments

* outfitter panel of map screen should have tick boxes for outfits to filter locations, enhancement of very low priority

##question

* since it has demarcations, check to see if some unreasonable fuel total breaks the fuel indicator in the main ui

* game uses a concerning amount of fixed numbers in ui drawing, determine if they're just convenient and are actually scaled and if not consider options for scaleable UI

* ship turning can be quite jittery when performing a boarding dock, possibly occurs with faster turn speeds, look for solutions to this

* Fighters you capture seem to need to land on a planet before they'll recharge/repair in your bays, I guess 'ownership' doesn't happen until you land, like swizzle color change, is this intended?  
Check if bay regen is based off parent's shield and hull regen 

* escorts repair escorts but not the player, intentional in case you want to avoid attracting attention until the battle ends? should escorts refuel the player without asking as well?

##content
* Korath Raiders use Intrusion Countermeasure outfit which has quarg icon and flavor text

* barb proton variant should have a slightly different name than barb to make it apparent it's different and not an error in data  
according to ships.txt barb has a variant name but the shop isn't using it

* Algenib's syndicate fleet presence is too high considering it's two jumps into pirate territory after an empty system and its merchant presence is also strange, bringing goods to the planet makes sense to a degree but everyone nearby will attack merchants
