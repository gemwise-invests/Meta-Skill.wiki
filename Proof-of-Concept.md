# Proof of concept DAO Nomic 

1. [Scenario](/gemwise-invests/Meta-Skill/wiki/Proof-of-Concept#scenario)
1. [Scene](/gemwise-invests/Meta-Skill/wiki/Proof-of-Concept#scene)
1. [Smart Contract](/gemwise-invests/Meta-Skill/wiki/Proof-of-Concept#smart-contract)
1. [Situation Normal](/gemwise-invests/Meta-Skill/wiki/Proof-of-Concept#situation-normal-all-forked-up)
1. [Shards, Signalling & Swarms](/gemwise-invests/Meta-Skill/wiki/Proof-of-Concept#shards-signalling-and-Swarms) TBD

## Scenario 

![campaign_image](https://user-images.githubusercontent.com/14944510/80296171-43826d80-87ab-11ea-9621-5afeaed4f5c8.png)

> Settling back into his creaky chair, the MetaMagician (@jadbox) gazed at your party with a puzzled look. "You guys are a bit ... young to be trekking across the Glacier. Are you really that keen on seeking the Nomic DAO? Yes, I know of its power, the ability to scale to thousands which would supercede any existing guide but it's not for the faint of heart. You really have to go back and find the original DAO and tell me why you think you can do better. Anyway, I have a bit of a soft touch for those who dare to win. Talk with the monk camping out on the ice floes but beware, it can't hold more than two people". With that he hands you a rather tacky old rope which, if you close your eyes and pray, could serve as a swing bridge.

## Scene

![MetaGame-jadBox0](https://user-images.githubusercontent.com/14944510/80296389-539b4c80-87ad-11ea-8c4b-96200b0a127b.png)

The constraints/boundaries of this instance are:
* start off at cottage with party of 3 (others can leave/watch);
* cannot move back to shore without abandoning instance (separately or together?);
* but people standing on west mountain can see 2 hexes out including the monk's cave;
* ice near shore holds max of 3 people, the thin ice 2, and monk's cave where fire is only 1;
* if you let go of the rope (ie non-continuous) you can fall into water and suffer hypothermia damage;
* rope only extends 2 hexes from cottage (pinion) and can't go up mountain or hill to topleft;

## Smart Contract

![image](https://user-images.githubusercontent.com/14944510/80297520-361eb080-87b6-11ea-9875-8c02503bd296.png)

Because this is a learn-by-doing exercise, we have to challenge the players to program the rope correctly to share and allow no more than two people to stand on ice, with all characters to be contiguous. We can increase difficulty for the players by (of course) inviting a few guests to join the campfire tea party and if they are "cheating" by communicating with voice, add a few random lurches due to ice cracking underfoot. So you can see in the above scene, players should "see" the TentacLAWS" but not the shipwreck further away. ie outside game foresight (aka cheating) should not affect game dynamics if at all possible. Here the smart contract is like enforcing the rules of chess ... I leave implementation as exercise for the reader.

## Situation Normal (All Forked Up) 

![TentacLAW](https://github.com/wesnoth/wesnoth/blob/master/data/core/images/portraits/monsters/deep-tentacle.png)

The original [specs](https://docs.google.com/document/d/19DIMfSzj14FLj_9zEWpTfDFL2Qi-oMRFC--HqG-5vp4/edit#) postulated a zombie apocalyse scenario. Apart from the physics of frozen corpsicles, we can add a few uninvited guests to the party

### Master
1. ![TentacLAW](https://raw.githubusercontent.com/wesnoth/wesnoth/master/data/core/images/units/monsters/deep-tentacle.png) The only sure thing in life is death and taxes, this boss combines both (eats your wallet to regenerate)
1. ![Goverment PoliSea](https://raw.githubusercontent.com/wesnoth/wesnoth/master/data/core/images/units/monsters/seaserpent.png) Fortunately too large to get close to shore but suspected of disabling the first DAO
1. ![Snake](https://raw.githubusercontent.com/wesnoth/wesnoth/master/data/core/images/units/monsters/water-serpent-n.png) you are more likely to see the local descendant but doesn't like exerting itself in the cold
1. ![Fweep](https://github.com/wesnoth/wesnoth/blob/master/data/core/images/units/monsters/yeti.png) Nicknamed feature bloat, this fweepng creaturism easily disguises itself, appearing innocuous to eyes of non-experts

### Mini-Boss
1. PapaBear, MommaBear, BearCub
1. Aligator - legal attack
1. Giant Rat - anything to do with concurrency
1. Ouroboros offspring - token engineering falures

### Monsters
1. Real-time Attacks = Poor exception handling, deadlock, race conditions
1. Spider = privacy breaches
1. Locust
1. Ant
1. Snake = token design, miscalibration, behavioural economics, emergent properties

### Minions
1. ![Ghoul](https://raw.githubusercontent.com/wesnoth/wesnoth/master/data/core/images/units/undead/ghoul.png) ![Necrophage](https://raw.githubusercontent.com/wesnoth/wesnoth/master/data/core/images/units/undead/necrophage.png) ![Ghast](https://raw.githubusercontent.com/wesnoth/wesnoth/master/data/core/images/units/undead/ghast.png) Whilst not your common brain-sucking undead, the poison is a definite party unfriend
1. ![ZombieKid](https://raw.githubusercontent.com/wesnoth/wesnoth/master/data/core/images/units/undead/zombie-dwarf.png) ![Zombie](https://github.com/wesnoth/wesnoth/blob/master/data/core/images/units/undead/zombie.png) ![ZombieBig](https://raw.githubusercontent.com/wesnoth/wesnoth/master/data/core/images/units/undead/soulless.png) Fortunately short on brains themselves, they are too slow to move in the cold
1. ![ZombieBird](https://raw.githubusercontent.com/wesnoth/wesnoth/master/data/core/images/units/undead/zombie-bat-die-1.png) ![ZombieDog](https://raw.githubusercontent.com/wesnoth/wesnoth/master/data/core/images/units/undead/zombie-wolf.png) ![ZombieMobile](https://raw.githubusercontent.com/wesnoth/wesnoth/master/data/core/images/units/undead/zombie-mounted.png) You will never think of Rover in the same light again

### Mutiny

The ex-govt is here to "help" ... mostly themselves
1. ![Infantry](https://github.com/imkharn/Battleground_Europe/blob/master/images/Infantry/infantry.png) ![Marine](https://raw.githubusercontent.com/imkharn/Battleground_Europe/master/images/Infantry/marine.png) ![Sniper](https://github.com/imkharn/Battleground_Europe/blob/master/images/Infantry/sniper.png) ![Grenadier](https://raw.githubusercontent.com/imkharn/Battleground_Europe/master/images/Infantry/grenadier.png) Light infantry
1. ![RPG](https://raw.githubusercontent.com/imkharn/Battleground_Europe/master/images/Infantry/manpads.png) ![Flamer](https://raw.githubusercontent.com/imkharn/Battleground_Europe/master/images/Infantry/flamethrower.png) ![Anti-Armor](https://raw.githubusercontent.com/imkharn/Battleground_Europe/master/images/Infantry/antiarmor.png) ![Terrorist](https://raw.githubusercontent.com/imkharn/Battleground_Europe/master/images/Infantry/suicidebomber.png) Heavy Infantry
1. ![Officer](https://raw.githubusercontent.com/imkharn/Battleground_Europe/master/images/Infantry/officer.png) ![Medic](https://raw.githubusercontent.com/imkharn/Battleground_Europe/master/images/Infantry/medic.png) Officer, medic

## Shards, Signalling and Swarms

The [basic concept](https://en.wikipedia.org/wiki/The_Wisdom_of_Crowds) is that a group can make collective decisions better than an individual expert when:
* independent individuals 
* diversity of opinions (even if eccentric)
* draw upon decentralised local knowledge 
* mechanism to aggregate into collective action
* trust that the outcome will be fair.

Now lets consider how a swarm of insects would attack the intrepid group above. (TBC)