##bugs

* The Deneb wormhole ends won't be marked as visited for some reason but ultimate thule's will

* being overtop of a non-landable planet will trigger the "you can't land here for x reason" message even if you have a landing target already

* going to the map screen and changing your route while powering up for a jump results in a reset route post-jump and a message saying you can't jump to the selected system, changing your route while powering down from a jump doesn't do this and simply adopts the new path

* intermittent blank landscape picture loading makes any landscape using that image not load, eg. any land using `landscape land/badlands6` if that image doesn't load no planet using it will have it  
Likely cause is that after an image is queued it's added to the preloaded list but if the image fails to load it won't be made to load again because it's already in the preloaded list. an image can't be guaranteed to have been tried to be loaded until SpriteQueue::Finish() has returned so a check would need to come after that. Technically you could check if load worked when the file is being loaded but then you'd need a failqueue since they load asyncronously  
this could happen for any deferred image, but only land/ images are deferred currently

* large battles in mesuket are causing framerate lag issues with low reported cpu and gpu use, posibly a single thread chokepoint somewhere. these battles involved a large number of mines, but they would also have a unreal number of repeater shots so that's a possible cuplrit as well  
this is more obvious in a debug build but with large enough battles will occur with a release build too  
in the last large battle there were a lot of disabled ships so perhaps an optimization could involved skipping disabled ships, depends on the culprit. I doubt it's collision because an unreal shitload of mines didn't slow things down.

* game should inform you when you fail to board due to being cloaked, shouldn't prevent it though in case you want to get in close with 'b' then drop cloak to board at last second

* cloaking device that runs out of fuel will fail to cloak you and continue to drain fuel, should turn off with out of fuel message so your fuel can recharge if it can  
technically you could run a play where when you're near to the system center your ramscoops push enough fuel to keep you cloaked and you fly in an out of range to mess with enemies, but it's not exactly hard to press 'c' so it should really just shut off when empty

* ships sometimes jitter in place and blur, turning might need a fudge factor or blurring might need one or there's possibly a rounding issue when deciding which direction to face since this happens most when the ships don't have targets and are mimicking the player's actions

* quarg wardragon ran out of fuel in Feroteri, left when I refueled it, not sure if its friends left without or or why it was still there

* sometimes the travel route is blank despite actually having a route set, possibly happens from messing with the m button often during travel?

* recently I stole a navy carrier and left the system to make the navy friendly again, when I came back right away its drones docked with it before I left the system though I didn't own them

* ships whose only thrusters are reverse can't move in normal cases, basically all it can do is turn and stop for jumps while in the same system as the player, why can the drak do this?  
ingeniously the drak have a turret that seems to push them backwards each shot as long as it's trained on an enemy

* if you land on a planet while an escort is refueling on another planet it will recharge shields and hull if able but it won't fill up fuel  
this could be added to TakeOff to refuel ships which are landed on other planets where able

* there are oddities related to unparking ships that aren't in the same system as you, specifically fighters  
they seem to all choose one ship as parent when then fail to get loaded on other ships so they take off and sit in the system instead, when reentering the system to pick them up they all try to load en masse on one ship at a time, suggesting the parent issue

* mission escorts can refuel at planets you can't, there's no real reason for unfettered to be okay with a navy escort refueling if they don't like you

* there seems to be cases where an empty target causes ships to fly off into the wild blue yonder

* it seems like if you leave an escort waiting for fighters to dock it will stay in the system waiting for them to dock forever since they don't seem to be able to when you're not present

* pressing certain buttons while in the map panel passes them through to the main panel, e.g. you can turn off autopilot by pressing any of the AutopilotCancelKeys while on the map. Since AutopilotCancelKeys are only available in AI.cpp it means that map key presses are bleeding through to AI::UpdateKeys

* extra crew hired for your other ships, while not contributing to anything on the hire screen or crew salaries, seems to be counting against space for being able to accept missions

* the sell-off warning for outfits will check if your total space works but doesn't take into account being able to fit everything in real ship holds. items not fitting in this fashion will be sold without warning. recommend to abstract out the ship-cargoloading code to be used in this check as well as actual loading of ship cargo  
e.g.: 3 sparrows (15 cargo each) can not take off with 2 Liquid Nitrogen Coolers (20 space each), despite their 45 cargo space holding 2 coolers as a total. Because the total can be held no warning will be issued.  

* friendly units that dock to repair you (sometimes?) don't stay for the 2 second they should to make a dock apparent

* player disabled and not destroyed by single wasp enemy during escort mission, wasp stopped moving and let nearby ships disable it despite escorted ship still being active.

* game does not gracefully handle non-existent systems and especially planets during player load, segfaults when querying a non-existent planet's government, map screen can segfault with wrong system or map info, ships can get lost, invalid systems/planets typically come about from mods, some day a change in game files or mod toggling might cause this to be a larger issue so it should be addressed  
most reasonably the game could default missing info to the sources determined in StartConditions.cpp

* if you map a maximum distance route: when you're currently jumping to hyperspace you've just paid your fuel cost but you're not in the next system yet, if you hit 'm' during this period the route on the map will claim you're able to make one less jump than you actually can, almost certainly because it's checking against your now diminished fuel ammount vs the system you're technically still in. once jump completes this fixes itself but is odd and potentially confusing to people. probably easiest just to add a step to the route color if you're currently hyperspacing

* recently saw route displaying my first jump as green and the rest as yellow but the only ship with so little fuel for one jump was disabled so technically couldn't make any jumps and was many systems away  
^ https://gist.github.com/MarcelineVQ/2feb06b48182ecc61a76a91327cc793e  
similar situation when I have two ships stranded in the kor system  
apparently the drawing logic for travel plans is based on ships hyperspace type and fuel totals, the strange color is because the disabled ships has the fuel to make that jump even though it can't do it until it's repaired  
if a ship can't eventually make it to the same path as the player its fuel shouldn't play a role in the coloring, if anything the route should be solid yellow since part of your fleet can make none of the motions, e.g. capturing a kor mereti/sestor ship and your fleet leaving kor space.

* recently when I came back into the system a disabled enemy ship ended up located over a station it could land on and it seemed to try it a few times before drifting off it, the ship was disabled though

##mechanics

* The text for planet names in the map minimap can overlap the frame if large enough, specifically noticeable with Scheat, Charybdis Station

* no one seems to care if you're flying an unliscenced ship despite outfits referencing that as an issue

* you take off and don't have room for fighters but ships parked on the planet do they should store them

* ships not in your system due to being out of fuel should travel to their system's centers to maximize ramscooping

* autofire will shoot at boarded targets you undock from, AI also tend to do this but that doesn't mean the player would prefer it

* [pay all] should probably ask for confirmation

* the claoking shader isn't very interesting, consider some sort of transperency and/or wavyness in motion

* you can park fighters or drones so fighters and drones should be forced to park instead of being sold off if they can't take off with you?

* clicking on a ship twice to go to the ship info panel while landed should count mouseup's not mousedowns, so you can drag a selected ship

* capital ship should change right away when moved in the info panel list, otherwise park/unpark is kinda odd  
it does change, what is odd is moving a parked ship to be flagship, taking off will not choose that ship as your flagship automatically  
either unpark ships moved to the top right away or allow leaving in a parked ship if it's the first ship in the list  
additional oddity, if your first ship is parked your second ship will be unable to be parked, as though the check for flagship starts at the first unparked ship  
additionally a ship moved to the front of the list in the outfitter should be unparked when you exit the outfitter

* escorts can ask for refuels from friendly races you don't know the language of, kind of odd but who knows what races you've hired

* the effectiveness of interference plating should depend on cargo hold size, or ship mass to make it more general since there's both illegal cargo and illegal outfits  
currently it's just a flat equation, which when true means the scan fails:  
`Random::Real() > 1. / (1. + ship->Attributes().Get("scan interference"))` where Random::Real is between 0 and 1  
this means as your plating increases the likelihood of the random number being the larger, and the scan failing, increases

* with autofire, when a ship has a variety of shot speeds which affect its aiming lead it should prefer to pick a lead that gives the best dps, if your ship has two beam laser and an energy blaster the lead for the blaster will tend to cause the lasers to not hit the target  
is this based on range?

* an escort ship refueling on a planet during a journey should recharge shields and possibly hull, especially if the date ticks over during

* ships spawned by escort missions stay in the system if you disable them and land, random spawn ships disappear when you land, oddity

* during escort missions you should have to wait for escorts to be ready to jump, in a similar way to how your fleet must wait for you when you hold 'j', escorted ships are essentially invulnerable if you're not in the same system as them so a mechanic to make them spend more time with you like this should be desirable

* a lot of file related code doesn't care about the extension of the file it reads as long as it ends in a 3 letter extension, saves typically

* capturing a ship before it releases its fighters (and probably drones) will jettison the fighters, which makes sense for manned craft but what about unmanned?

* escorts are currently aware of wormhole and system connections the player isn't

* dead ships shouldn't cause yellow course plotting, they're dead not 'unable to jump' or 'out of fuel' - fixed in branch 'travel-route-fixes'

* outfitter should check if you have a slot free to equip a weapon/turret before saying you don't have space for it

* enemy ships should try to capture you when you're disabled, otherwise the capture defense stat is very limited

* when you request fuel from an escort and it can supply enough for your jump but won't have enough for itself after, it should still provide you with it

* when you have deploy-fighters toggled off, fighters you have just captured try to dock but when in combat they  don't trigger their parent to stay still so they can dock quickly, typically causing them to get disabled/destroyed due to their low hp

* having just a single ship causes yellow course plotting on map - fixed in branch 'travel-route-fixes'

* you can scroll the outfits/ships farther with arrow keys than mousewheel in shopscreen

* hold position should probably hold a position, not just halt

##enhancements

* flagship should be parkable but it moves the next non-selected ship to the top of the list?

* galaxies should probably segregate, you can technically scroll to the pug galaxy if you drag the map to just the right spot because it's all one giant map. it's not an issue itself but it would be easier for content creators to not have to look up  where other galaxies are

* the ability to specify the illegality and fine of an item per government
```
outfit "Illegal Thing"
    illegal 1000000  #generally illegal for 1m, 0 or omitting this means only the following apply
        "Republic" 5000000  #illegal in the republic for 5m
        "!Drak"  #Drak don't care if you have it
```

* clicking a target on the radar could select it

* some way to see base stats of a ship in game, you should be able to know that your stolen mereti/sestor ship has inherant ramscooping

* planetary storage facilities for outfits you might want to keep in reserve

* mission escorts should show up in the info panel ship list

* the outfit scanner should arrange things by category

* shipyard/outfitter/infopanel should tell you how many ships you have selected

* the space port button should have an icon (!) displayed when a mission is available there, I found the free worlds mission very difficult to start because I didn't know I had to click on a spaceport at all  
the author wasn't thrilled by this idea because these missions are supposed to be a surprise, and people have suggested it would be better to find something more to do at the spaceports than reading flavor text in order to be more likely to trigger this kind of mission

* create a travel route by dragging the mouse

* Create a message log pane that pops up when you click on the message area, stores every message in the current game session.

* F1 menus that explain what can be done with any given top UI element

* make check [x] boxes with labels next to them for ui tables

* player creation panel with toggles like [hardcore and permadeath mode](https://github.com/MarcelineVQ/endless-sky/wiki/Permadeath-and-Hardcore)  
hardcore mode only allows one save file or might only allow saves/autosaves at planets with spaceports or reduce cash inflows or other possibilities  
permadeath mode flatly means that when your ship explodes all that captain's saves are deleted  
possibly your captain is added to a list of dead captains, which features a summary of their net worth, licenses, combat rating, and their flagship, between the middle and right panels

* allow clicking on a destination system multiple times on the map to give the next best couple routes within a certain tolerance

* allow a selection of ships to be dragged in info panel or shop panel

* clicking on ship, model, system, shields, etc on the info screen should sort the ship list by that heading, alphabetic in the case of ship name  
should this rearrange the ships permanently like dragging does?

* fleet summary tab or table giving you things like total fighter/drone slots and average fleet dps

* clicking on an outfit in the ship info panel should give you its stats

* when in space and you select a single ship from your fleet on the info screen, there should be a button to exit info screen with that ship targeted or it should just happen

* no-room-for-cargo-on-liftoff dialogue was done by author, good addition but when ask occurs it just says cargo which is vague, reasonable to tell you it's dumping outfits if it is since it may be hard to get them again

* outfitter screen available on any planet, limited to what's on your ships and in cargo if no Outfitter present, possibly mass limits to keep planets with real outfitters more relevant?  
likely too complicated for its actual utility

* add brake key to halt flagship, considered braking using hold fleet button but if you want your fleet to remain in another system this would likely cause them to move around while you're toggling your halt

* prioritize boarding by ship value in some reasonable way, alt b?

* allow planets to move very slowly and also time to pass while sitting in a system? the mechanics exist already so likely the author has considered this and didn't implement it on purpose

* 'total:' row in bank tab might as well be a 'totals:' row and display total principals as well as payments

* outfitter panel of map screen should have tick boxes for outfits to filter locations  
enhancement of very low priority  
alternatively one could use ctrl+click to select multiple outfits and show outfitters that have all of them

* weapons capable of hitting multiple ships at once in a line, weapons that aren't stopped by the first thing they hit in other words. should asteroids count as ship hits or stop it?
`lance 3` weapon will strike though up to 3 ships

* weapons whose projectiles go right to the target or only hit things near the target, it seems like the gridfire turret was intended to hit its target directly based on how it looks visually but it will still hit intervening targets
`direct [pixel radius]` radius determines how far away from the target to consider checking for hits, omitting it means the weapon will hit only the target

* damage-over-time weapon attribute
`dot [<total damage>] [<duration> default 15s]`

* conditional damage, such as hull or shield %, enabling something like a missile that doesn't detonate when the target's hull is low enough to be disabled

* mission conditions and text substitutions should have access to your flagship's attributes and fleet attribute totals

##question

* main menu map and missions map use slightly different colors or some sort of feathering which affects route line width and colors, intended?

* since it has demarcations, check to see if some unreasonable fuel total breaks the fuel indicator in the main ui

* game uses a concerning amount of fixed numbers in ui drawing, determine if they're just convenient and are actually scaled and if not consider options for scaleable UI

* ship turning can be quite jittery when performing a boarding dock, possibly occurs with faster turn speeds, look for solutions to this

* Fighters you capture seem to need to land on a planet before they'll recharge/repair in your bays, I guess 'ownership' doesn't happen until you land, like swizzle color change, is this intended?
Check if bay regen is based off parent's shield and hull regen  
is this reproduceable?

##content


* neutron weaponry that kills the crew of a ship, seriously overpowered and I can't imagine how you'd balance it but it's a well known sci-fi thing

* Korath Raiders use Intrusion Countermeasure outfit which has quarg icon and flavor text

* barb proton variant should have a slightly different name than barb to make it apparent it's different and not an error in data  
according to ships.txt barb has a variant name but the shop isn't using it

* Algenib's syndicate fleet presence is too high considering it's two jumps into pirate territory after an empty system and its merchant presence is also strange, bringing goods to the planet makes sense to a degree but everyone nearby will attack merchants  
this is intended it seems due to events in the freeworld's storyline

* add a ship defibrillator outfit that will bring your ship back online after being disabled for a duration and possibly also give a small amount of hull repair in general  
redundant, though still good for variety, if escorts become able to repair player automatically

* the number of nanobots in a system should increase over time if they are able to do hull damage to shipss

* varu k'est has a typo in the description, spare

* Flycatch is under interceptor but it has no interstellar systems

##internals

* commonly a stat is desired for the player's fleet which means a lot of for loop repetition in the code with slight variations, see if it's reasonable to create a playerfleet or fleetstat class to hold these commonalities as functions