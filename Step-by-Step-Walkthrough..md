## Step by Step Walkthrough
### Note
* After crafting the level 21/51/63/70 gearsets in lisbeth you can also gather all materials for related sections for crafting, you can find these files in "Lisbeth/Materials for Crafting", you can also find other helpful files in the Lisbeth folder like Gearsets and Class Quest Items.
* Lisbeth fall back option for gathering is always the level 80 items so if you want to be a little bit more efficient either buy materials from Diadem off the Marketboard or full gather materials for the crafting section your up to.
* When the bot calls for a stop to make gearsets check your Skybuilders' Scrip and go spend or take note if your near cap, handins will stop if your capped.

### Learning Crafters and Gathers
Profile will load UnlockDoHDoLClasses.xml go around and learn all classes, create a gearset and save it. Once it has finished the bot will stop and you will need to setup Lisbeth.

**Lisbeth Settings**
* Tick "Disable armory inventory."
* Optional, Tick "Disable Forced Chocobo Mount" (If you tick this make sure Global Setting on RB is set to a small mount)
* Tick "Enable Equipment Optimization"
* Tick "Extract Materia"
* Set Appraiser/Summoning Bell/Exchange/Combat Job/Combat Routine
* Hit the "Auto" button under Gearsets
* Tick "The Diadem" under flying
* Optional, set a Home. (You can wait until you have access to Firmemnt for this.)

**In Game Settings**
* Untick "Store all newly obtained items in the Armory Chest." (This is so that you only need to clean up inventory not armory unless you run out of weapon space and the setting "Disable armory inventory." works properly)
* Optional, Untick "Display confirmation prompt when selling items." (This makes selling items alot faster)
Both of the above settings are under Character Configuration > Item Settings in game.

Once done you can re run the Start.xml and begin level 1-21.

### Levels 1-21
The Start profile will load MIN to 21 than BTN to 21 and level to 21 and also do the 1/5/10/15 quests. Once done the crafter profile will load and will do the same thing as the BTN and MIN. Once both DoH & DoL classes are at level 21 the profile to Unlock the Firmament will auto load.

### Unlocking the Firmament
If your leveling DoH/DoL you should have at least a class that is max level as unlock the Firmament requires level 60 and the MSQ quest "Litany of Peace". This will switch to a CombatJob and do the quest, once its finished it will switch to a DoH job to unlock the crafting log for crafting the Ishgard collectables and swith to a DoL job to gain access to Diadem. Once this profile is completed the bot will stop and a message will appear on your screen or in the RB log window telling you to get level 21 gear for all classes. Once you have done that you will need to edit the Start Profile and change **<!ENTITY craft21 "1">** to **<!ENTITY craft21 "0">**, redo gearsets on Lisbeth, set a home in Firmamnet if you like and clean your inventory/armory. Once done you can re run the Start.xml and begin crafting 21-51.

### 21-51 Crafting
Bot will level all crafters to 51, if you have road to 70 it will do 15 crafts than turn in and repeat until 51, however if you don't it will do 30. Average crafts for 21-51 is 30 with road to 70 and 60 without. Once you have all crafters to 51 the profile for MIN & BTN to 40 will auto load.

### 21-40 Gathering
The profile will Level MIN & BTN to Level 40 while doing the Level 20/25/30/35 quests. Once this profile is completed the bot will stop and a message will appear on your screen or in the RB log window telling you to get level 40 gear for all classes. Once you have done that you will need to edit the Start Profile and change **<!ENTITY craft40 "1">** to **<!ENTITY craft40 "0">**. Once done you can re run the Start.xml and begin gathering 40-51.

### 40-51 Gathering
The profile will Level MIN & BTN to Level 51 while doing the Level 40/45/50 quests. Once DoL classes are at level 51 the profile Heavensward Aether Currents will auto load.

### Heavensward Aether Currents
If you have already learnt Heavensward Aether Currents it will skip loading it. However RB will stop and a message will appear on your screen or in the RB log window telling you to get level 51 gear for all classes. Once you have done that you will need to edit the Start Profile and change **<!ENTITY craft51 "1">** to **<!ENTITY craft51 "0">**, redo gearsets on Lisbeth and clean your inventory/armory. Once done you can re run the Start.xml and begin crafting 51-63.

### 51-63 Crafting
Bot will level all crafters to 63, if you have road to 70 it will do 15 crafts than turn in and repeat until 63, however if you don't it will do 30. Average crafts for 51-63 is 30 with road to 70 and 60 without. Once you have all crafters to 63 the profile for Stormblood Aether Currents will auto load.

### Stormblood Aether Currents
If you have already learnt Stormblood Aether Currents it will skip loading it and move on to auto load the profile for gathers 51-63.

### 51-63 Gathering
The profile will Level MIN & BTN to Level 63 while doing the Level 50/53/55/58/60 quests. Once you have gatherers to 63 the profile for Unlock collectables and more will auto load.

### Unlock Collectables and More
This profile will go around and learn Collectables, melding materia and more. Once done RB will stop and a message will appear on your screen or in the RB log window telling you to get level 63 gear for all classes. Once you have done that you will need to edit the Start Profile and change **<!ENTITY craft63 "1">** to **<!ENTITY craft51 "0">**, redo gearsets on Lisbeth and clean your inventory/armory. Once done if you do not have the road to 70 buff run the Start.xml and begin leveling crafters to 67 or if you do have the buff this is where you need to get class quest items.

### Class Quest Items & Quests
