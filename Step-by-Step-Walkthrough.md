### Notes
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
* Buy and set food under crafting & gathering
* Set Manual for crafting when you have completed the class quest part

**In Game Settings**
* Untick "Store all newly obtained items in the Armory Chest." (This is so that you only need to clean up inventory not armory unless you run out of weapon space and the setting "Disable armory inventory." works properly)
* Optional, Untick "Display confirmation prompt when selling items." (This makes selling items alot faster)
Both of the above settings are under Character Configuration > Item Settings in game.

Once done you can re run the Start.xml and begin level 1-21.

### Levels 1-21
The Start profile will load MIN to 21 than BTN to 21 and level to 21 and also do the 1/5/10/15 quests. Once done the crafter profile will load and will do the same thing as the BTN and MIN. Once both DoH & DoL classes are at level 21 the profile to Unlock the Firmament will auto load.

### Unlocking the Firmament
If your leveling DoH/DoL you should have at least a class that is max level as unlock the Firmament requires level 60 and the MSQ quest "Litany of Peace". This will switch to a CombatJob and do the quest, once its finished it will switch to a DoH job to unlock the crafting log for crafting the Ishgard collectables and swith to a DoL job to gain access to Diadem. Once this profile is completed the bot will stop and a message will appear on your screen or in the RB log window telling you to get level 21 gear for all classes. Once you have done that you will need to edit the Start Profile and change **craft21 "1"** to **craft21 "0"**, redo gearsets on Lisbeth, set a home in Firmamnet if you like and clean your inventory/armory. Once done you can re run the Start.xml and begin crafting 21-51.

### 21-51 Crafting
Bot will level all crafters to 51, if you have road to 70 it will do 15 crafts than turn in and repeat until 51, however if you don't it will do 30. Average crafts for 21-51 is 30 with road to 70 and 60 without. Once you have all crafters to 51 the profile for MIN & BTN to 40 will auto load.

### 21-40 Gathering
The profile will Level MIN & BTN to Level 40 while doing the Level 20/25/30/35 quests. Once this profile is completed the bot will stop and a message will appear on your screen or in the RB log window telling you to get level 40 gear for all classes. Once you have done that you will need to edit the Start Profile and change **craft40 "1"** to **craft40 "0"**. Once done you can re run the Start.xml and begin gathering 40-51.

### 40-51 Gathering
The profile will Level MIN & BTN to Level 51 while doing the Level 40/45/50 quests. Once DoL classes are at level 51 the profile Heavensward Aether Currents will auto load.

### Heavensward Aether Currents
If you have already learnt Heavensward Aether Currents it will skip loading it. However RB will stop and a message will appear on your screen or in the RB log window telling you to get level 51 gear for all classes. Once you have done that you will need to edit the Start Profile and change **craft51 "1"** to **craft51 "0"**, redo gearsets on Lisbeth and clean your inventory/armory. Once done you can re run the Start.xml and begin crafting 51-63.

### 51-63 Crafting
Bot will level all crafters to 63, if you have road to 70 it will do 15 crafts than turn in and repeat until 63, however if you don't it will do 30 crafts. Average crafts for 51-63 is 30 with road to 70 and 60 without. Once you have all crafters to 63 the profile for Stormblood Aether Currents will auto load.

### Stormblood Aether Currents
If you have already learnt Stormblood Aether Currents it will skip loading it and move on to auto load the profile for gathers 51-63.

### 51-63 Gathering
The profile will Level MIN & BTN to Level 63 while doing the Level 50/53/55/58/60 quests. Once you have gatherers to 63 the profile for Unlock collectables and more will auto load.

### Unlock Collectables and More
This profile will go around and learn Collectables, melding materia and more. Once done RB will stop and a message will appear on your screen or in the RB log window telling you to get level 63 gear for all classes. Once you have done that you will need to edit the Start Profile and change **craft63 "1"** to **craft63 "0"**, redo gearsets on Lisbeth and clean your inventory/armory. Once done if you do not have the road to 70 buff run the Start.xml and begin leveling crafters to 67 or if you do have the buff this is where you need to get class quest items.

### Class Quest Items & Quests
This part will require you to have a full free inventory and get the Master III crafting books, remember to enable them in lisbeth once you have collected them. Once you have your inventory free you should open up the "Class Quest Items Checklist" document and buy the required materials used for this part from the Marketboard. There are 3 different options you can do here which will be explained below. 
1. You don't care about gil? Then you can buy all the class quest items from marketboard.
2. You would rather farm all class quests items before starting any of the quests, this will require 1 retainer to have full free inventory for storage. You will also need to load up each class 20-60 lisbeth json profile(these are in the "Lisbeth/Quest Items" folder) when you complete one class you should store the class quest items in the free retainer, this will make it so the next json profile you load can possibly use materials in your inventory and you have enough free space, repeat until finished, clean up inventory and pull all class quest items from retainer.
3. You want the quest profile to craft the items while doing the quest. With this you will need to prepare the crafted class quest melded items.

Once you have chosen your option, melded the required class items(check "Class Quest Items Meld List" document) you can edit the Start Profile and change **craftClass "1"** to **craftClass "0"** and re run the start profile.

**Note:** Leatherworking quests will load last, this is because there is a quest where you need to manual do, once done just hit start on RB.

### Craft Level 70 gear!
Craft? nah I mean collect through yellow scrip gear. For crafting your required to have a masterpiece set, again there is lisbeth json files in the folder for the gearsets, my personal opinion for the crafting masterpiece is to set a recipe for either Armorer or Weaver as when you craft thses classes from 70-80 they require alot of Tiger Skins. For the gathering gear your level should be between 63-70, you may even get level 70 while farming for gathering gear which is a plus. Once finished edit the Start Profile and change **craft70 "1"** to **craft70 "0"** and re run the start profile.

### 63-70 Gathering
Even if you are already 70 you will go and do the 63/65/68/70 quests. Once finished the profiles for crafting 70-80 will auto load.

### 70-80 Crafting
With the crafting you did to get the 70 gear and class quests you will probably have at least 1 mayb 2 classes at level 80 and rest at 71 or higher. Once done the Shadowbringer's Aether Currents profile will load.

### Shadowbringer's Aether Currents & Gathering to 80
Once you learned all Shadowbringer's aether currents the profile to level gathers to 80 will auto load

### Finished
You now have all crafters at 80 aswell as BTN & MIN. If you want to level fishing you can do so by loading the fishing 1-80 just remember to clean your inventory first!!!
