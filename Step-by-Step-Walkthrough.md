
# FFXIV Crafting & Gathering Leveling Guide (Lisbeth & RB Setup)
________________________________________
## General Notes:
### 1. Gearsets & Materials:
> 	At levels 21/51/63/70/80/90, the bot may force a stop with a dialog. You will need to craft or buy gear to continue leveling. To do this, switch the botbase to Lisbeth and use the import button under Orders to load the correct file for your level. Once Lisbeth has finished crafting or gathering the necessary gear, make sure to redo your gearsets in-game and remove any unnecessary items from gathering or old gear. You may keep your gathering gear, except for weapons used for leveling fishing later.
### 2. Skybuilders' Scrip:
> 	Whenever the bot pauses for gearset crafting, check your Skybuilders' Scrip. Make sure you spend them if needed, but keep an eye on caps, as hand-ins will stop once you reach the cap.
________________________________________
## Initial Setup:
## Learning Crafters & Gatherers:
### 1.	Unlock DoH/DoL Classes:
- 	Load the Start.xml or UnlockDoHDoLClasses.xml to unlock all crafting and gathering classes.
- 	Go through each class, create a gearset, and save it.
- 	Once completed, the bot will stop, and you'll need to set up Lisbeth.
________________________________________
## Lisbeth Settings:
### 1.	Essential Settings:
> 	Disable Armory Inventory: Enable this option.
> 	Enable Equipment Optimization: Enable this option.
> 	Extract Materia: Enable this option.
### 2.	Other Settings:
> 	Set Appraiser, Summoning Bell, Exchange, Combat Job, and Combat Routine.
> 	Hit the Auto button under Character > Gearsets.
> 	Optional: Set a Home location (you can wait until you have access to Firmament).
> 	Buy food for crafting and gathering, and assign it in the crafting and gathering tab. (You can buy cheap food for EXP boost.)
________________________________________
## In-Game Settings:
### 1.	Item Settings:
> 	Untick "Store all newly obtained items in the Armory Chest."
> 	This ensures you only need to clean up your inventory and not the armory, unless you run out of weapon space with items you receive from quests. It will also be needed for the armory setting enabled in Lisbeth.
> o	Optional: Untick "Display confirmation prompt when selling items." It speeds up selling.
________________________________________
## Leveling Process: Using the Start.xml Profile with Orderbot
## Levels 1-21:
### 1.	Gathering:
> o	The bot will level MIN (Miner) to 21, then BTN (Botanist) to 21, completing quests at levels 1, 5, 10, and 15.
### 2.	Crafting:
> o	The crafting profile will load and follow a similar progression, leveling each crafting class to 21 and completing related quests.
### 3.	Firmament Unlock:
> o	Once both DoH & DoL classes reach level 21, the profile for unlocking the Firmament will load.
________________________________________
## Unlocking the Firmament:
### 1.	Prerequisites:
> o	You must have at least one max-level class, as unlocking the Firmament requires level 60 and the MSQ "Litany of Peace."
### 2.	Steps:
> o	The bot will automatically switch to a Combat Job to complete the quest, then switch back to DoH (for crafting Ishgard collectables) and DoL (to access the Diadem).
### 3.	After Unlocking Firmament:
> o	Once complete, you’ll be prompted to equip level 21 gear for all classes.
> o	Edit the Start Profile: Change craft21 "1" to craft21 "0".
> o	Re-run Start.xml to begin crafting levels 21-51.
________________________________________
## Levels 21-51:
### 1.	Crafting to 51:
> o	The bot will level all crafting jobs to 51.
> o	If using Road to 80, the bot will craft 15 items, turn them in, and repeat. Otherwise, it crafts 30 items at a time.
> o	Total crafts for this range: 30 with Road to 80, 60 without.
### 2.	Gathering to 51:
> o	The bot will level MIN & BTN to level 51, completing quests at levels 20, 25, 30, 35, 50, 45, and 50.
________________________________________
## Heavensward Aether Currents:
* •	If you haven’t already unlocked them, the Heavensward Aether Currents profile will auto-load.
* •	Once complete, you’ll be prompted to equip level 51 gear for all classes.
* •	Edit the Start Profile: Change craft51 "1" to craft51 "0".
* •	Re-run Start.xml to begin crafting levels 51-63.
________________________________________
## Levels 51-63 Crafting and Gathering:
### 1.	Crafting to 63:
> o	The bot will level all crafting jobs to 63.
> o	If using Road to 80, the bot crafts 15 items, turns them in, and repeats. Otherwise, it crafts 30 items at a time.
> o	Total crafts for this range: 30 with Road to 80, 60 without.
### 2.	Stormblood Aether Currents:
> o	If you’ve already unlocked them, the bot will skip to gathering.
> o	If not, it will load the Stormblood Aether Currents profile.
### 3.	Gathering to 63:
> o	The bot will level MIN & BTN to 63, completing quests at levels 50, 53, 55, 58, and 60.
### 4.	Unlock Collectables:
> o	Once gathering hits level 63, the bot will unlock Collectables and more features.
> o	Once complete, you’ll be prompted to equip level 63 gear for all classes.
> o	Edit the Start Profile: Change craft63 "1" to craft63 "0".
> o	Re-run Start.xml to begin crafting levels 63-67 for non-Road to 80 players.
________________________________________
## Class Quest Items & Quests (63/67+):
### 1.	Preparation:
> o	Free up inventory space and gather the Master III crafting books.
> o	Open the Class Quest Items Meld List and make sure you attach the correct Materia to the quest item as it’s required for the class quests. (You should also have a quest obtain during the Collectables and More profile to attach Materia in front of an NPC).
### 2.	Options for Completing Quests:
> o	Option 1: Buy Quest Items: Purchase all quest items from the Market Board.
> o	Option 2: Farm Quest Items: Use Lisbeth to get all the quest items and use a retainer to store them while collecting them. Once all quest items have been obtained, empty your inventory fully and place quest items in your inventory.
> o	Option 3: Craft Quest Items: Use the quest profiles to craft the required items.
### 3.	Profile Setup:
> o	Edit Start Profile: Change craftClass "1" to craftClass "0".
________________________________________
## After Class Quests are Completed:
### 1.	Collectables and More:
> o	The bot will unlock Collectables and More features.
### 2.	Craft Level 70 Gear:
> o	You’ll be prompted to equip level 70 gear for all classes.
> o	Edit the Start Profile: Change craft70 "1" to craft70 "0".
> o	Re-run Start.xml to begin gathering levels 63-70.
### 3.	Gathering to 70:
> o	The bot will do the 63/65/68/70 quests for gathering, completing them until you reach level 70.
> o	After finishing, the profiles for crafting 70-80 will auto-load.
________________________________________
## Levels 70-80 Crafting and Gathering:
### 1.	Crafting to 80:
> o	The bot will level all crafting jobs to 80.
### 2.	Shadowbringer Aether Currents:
> o	If you’ve already unlocked them, the bot will skip to gathering.
> o	If not, it will load the Shadowbringer Aether Currents profile.
### 3.	Gathering to 80:
> o	The bot will level MIN & BTN to 80.
### 4.	Craft Level 80 Gear:
> o	You’ll be prompted to equip level 80 gear for all classes.
> o	Edit the Start Profile: Change craft80 "1" to craft80 "0".
> o	Re-run Start.xml to begin gathering levels 80-90.
________________________________________
## Levels 80-90 Crafting and Gathering:
### 1.	Endwalker Aether Currents:
> o	If you’ve already unlocked them, the bot will skip to the Expanding House of Splendors quest.
> o	If not, it will load the Endwalker Aether Currents profile.
> o	After you’ve learned Endwalker Aether Currents, the profile will level gathering classes to 85.
### 2.	Gathering to 85:
> o	The bot will level MIN & BTN to 85.
### 3.	Crafting to 90:
> o	The bot will level all crafting jobs to 90.
### 4.	Gathering to 90:
> o	The bot will level MIN & BTN to 90.
### 5.	Craft Level 90 Gear:
> o	You’ll be prompted to equip level 90 gear for all classes.
> o	Edit the Start Profile: Change craft90 "1" to craft90 "0".
> o	Re-run Start.xml to begin gathering levels 90-100.
________________________________________
## Levels 90-100 Crafting and Gathering:
### 1.	Dawntrail Aether Currents:
> o	If you’ve already unlocked them, the bot will skip to the Dawn of a New Deal quest.
> o	If not, it will load the Dawntrail Aether Currents profile.
> o	After you’ve learned Dawntrail Aether Currents, the profile will level gathering classes to 95.
### 2.	Gathering to 95:
> o	The bot will level MIN & BTN to 95.
### 3.	Crafting to 100:
> o	The bot will level all crafting jobs to 100.
### 4.	Gathering to 100:
> o	The bot will level MIN & BTN to 100.
________________________________________
## Final Steps:
* •	Congratulations! You now have all crafters at level 100, along with MIN & BTN at 100.
* •	If you'd like to level Fishing, load the Fishing 1-100 profile, ensuring you clean your inventory before starting. (There is also a profile you can load into Lisbeth to grab fishing poles).
