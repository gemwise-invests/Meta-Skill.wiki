# Proof of concept DAO Nomic

## Scenario

![campaign_image](https://user-images.githubusercontent.com/14944510/80296171-43826d80-87ab-11ea-9621-5afeaed4f5c8.png)

Settling back into his creaky chair, the MetaMagician (@jadbox) gazed at your party with a puzzled look. "You guys are a bit ... young to be trekking across the Glacier. Are you really that keen on seeking the Nomic DAO? Yes, I know of its power, the ability to scale to thousands which would supercede any existing guide but it's not for the faint of heart. You really have to go back and find the original DAO and tell me why you think you can do better. Anyway, I have a bit of a soft touch for those who dare to win. Talk with the monk camping out on the ice floes but beware, it can't hold more than two people". With that he hands you a rather tacky old rope which, if you close your eyes and pray, could serve as a swing bridge.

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