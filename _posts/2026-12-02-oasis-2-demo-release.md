---
title: "OASIS II Demo Changelog"
category: oasis
tags: [changelog]
excerpt: demo changelog
---

Hi! Those who played and submitted feedback for the playtest, thank you again! The demo is now available on the game's store page. I've made some significant additions and changes across the game. This includes a post-mission summary, the implementation of button sounds, an indicator when alert level rises to a dangerous level, and much more!

Also, adding this due to February's Next Fest being canceled - game is not being delayed, Early Access release still in April.

{% include video id="Wl-9T-Ylqdc" provider="youtube" %} 

Here's a changelog on what's different from the playtest:
## Content
- Removed the Kansai region (just for the demo, will be in the Early Access release)
- Kasumi now has a temporary shop mission in the Chugoku region and is unlocked at the same point Kansai was unlocked in the playtest.
- Since the Kansai region has been removed, most of the quests for that region are now inaccessible (they exist, but if you load a save that had them from the playtest any missions linked to them won't be playable, with one exception below)
- Kasumi's Mining Pick quest's mission has temporarily been moved to Chugoku so it will still be completable. This quest and the prerequisite Spare Parts will not reward region XP in this demo version, however.
- Added a new quest to Hara (unlocked after Restock - Chugoku)
- Added tutorial scene (only accessible when creating a profile, will make replayable in the Early Access release. the leaderboard for shoothouse times isn't local this time, but times on it will not transfer to the Early Access release version)
  
## Improvements
- Updated Godot version (sticky sprint bug fixed)
- Added telemetry system/gameplay data collection
- Raw lobby ID as "code" has been replaced with an alphanumeric code system
- Various feedback improvements across the game's UI (sounds for buttons that had none, little animations for some things, etc)
- Meta-related effects mostly earned via quest rewards (time spent reductions, etc) are now shown through a new button in the Stats tab
- When dying, a message now shows with how many days passed (2-4 days pass when failing a mission via dying)
- Quests with an expire date now won't expire if it is completable when its time is up (the only quest that has this right now is the new Hara quest)
- Available quests now appear in the inventory quest tab
- Added buttons to sort the quest tab list (by trader, quest name, status)
- Gave shop missions static seeds (the buildings won't change colors in-between visits now)
- Added soundscapes to shop missions that were missing them
- Added a little animation that Maki plays when she has a quest available and you look at her (animation is temporary, plan to replace it in the future)
- Added a post-mission summary screen (for now this only shows the mission name, the ending state of the mission, the length of the mission, whether each player ended alive or dead, and kills for each player. will expand in the future)
- Added a label to the pause menu with the current map seed (please include it when reporting any map-related issues)
- Improved basic health HUD, the readout frequency now *increases* at lower health
- Added the current baseline difficulty of the current region to the mission selection UI, as a % of the maximum difficulty (this reaches at most 80% in the demo)
- Added stat bars for weapons (affected by equipped attachments but not by player buffs)
- Dying while solo/in offline now requires you to press the ready key to continue, instead of interact
- When a non-follower in a squad dies (typically leaders but not always), follower bots in its squad may randomly change their in-combat AI (may start rushing, may start hiding in cover) and their personal difficulty will be reduced by 2 levels
- Bots will now have a longer delay between bursts if their target is sprinting or has no weapon out (delay is reduced at higher difficulties)
- Improved lighting during night-time for offices (it's just the same ambient color as day now lol)
- Enabled multi-bounce ambient occlusion
- Changed audio for Rossberg fire sound
- Added item move audio for items that were missing it (loose shotgun ammo, psu)
  
## Balance
- The protection mechanic implemented in the playtest has been buffed:
	- The damage threshold for temporary immunity due to headshot has been reduced to 45 hp (from 60)
	- The player can now only take up to 60 hp in one instance of damage (from 75)
	- This will continue to be adjusted as necessary
- Arming Up and Restock - Chugoku are no longer limited time quests, but Arming Up now requires 5 weapons (may do a separate style of limited time mechanic for them in the future, but I didn't feel like the current one worked well for these)
- Shops now take 2 weeks to restock (was one week)
- The current region level now affects prices for shop items, shop upgrades, and cyberware
- Alert level-related squads now only spawn after at least 120 seconds, regardless of the mission's completion state (no more completing the bounty mission 10 seconds after starting it and like 15 seconds later they're on top of you lol)
- Reviving can now be done without a Revival Kit, though much slower - takes 3 seconds with, 15 seconds without (bigger revive rework planned for post launch)
- Upload/Cluster objectives now require a player to be near the entities when active in order to them to progress (a sound plays when you leave or re-enter the radius)

## Fixes
These are some issues I believe were likely in the playtest, but didn't find or fix them until after.

- Fixed cyberware shop being accessible when loading it with existing cyberware in child slots
- Fixed being unable to remove cyberware from a slot when loading the shop with existing cyberware
- Fixed being unable to remove cyberware from a slot if the current shop doesn't have any cyberware in that slot
- Sawnoff version of the double barrel's nearwall raycast was reversed
- Fixed the template faction currently being used as the low-level alert faction's squad leaders not being setup correctly
- Fixed item move audio not playing when transferred via lctrl+double click
- Fixed helmet sometimes not getting removed on death
- Fixed FOV getting reset after modifying slider
- Fixed handling of nonexistent regions, if you reach a level that would unlock a future region that region will now be automatically available when it is added (if you reached Kansai level 4 during the playtest, you'll likely need to restart in order to unlock the 4th region when that gets added next year, sorry!)
- Fixed clients not getting the Steam ID for other clients
- Fixed AK weapons not having any transitions between animations when a foregrip is attached
- Fixed item preview when moving to/from item slots (should line up more with where the item will actually go when you start dragging from the edges of the slot now)
- Default fullscreen state is now on

As always, please join the [Discord](https://discord.gg/ub2DQSS2xE) and let me know what you think and if you find any issues. Thank you for your support!