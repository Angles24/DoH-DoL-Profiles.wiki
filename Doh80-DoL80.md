## Setup
1. Download Doh80-DoL80 profile pack and move to an easy location such as RB "Folder/Profiles"
2. Download Kayla's [Llama Library](https://github.com/nt153133/LlamaLibrary) and place it in **Botbases** folder
3. Download [Exbuddy](https://github.com/Entrax643/ExBuddy) and place it in **Plugins** folder
4. Purchase a key for [Lisbeth](https://www.siune.io/account) and download and place it in **Botbases** folder
5. There will be times you will need to edit the Start.xml profile, for now you can edit the part where it says **ENTITY pref "1"** if you are **not** on a preferred realm change the "1" to a "0".
5. You are now good and ready to run the Start.xml profile.

### Tips
* Make sure Skip Cutscenes is disabled, this could cause issue with accepting the next quest.
* Before you restart the profile after crafting new gear make sure you redo gear sets in Lisbeth.
* Check for inventory space including armory whenever possible.
* Whenever you load a profile in Lisbeth check inventory space and also double check Lisbeth settings.
* Do not move profile from their original structure otherwise it will cause errors trying to load profiles.
* When crafting gear sets you may turn on Agil if you have it otherwise keep it off.

### FAQ
* **The bot is erroring giving red text.** Make sure you have all the required plugins/botbases/Quest behaviors.
* **The bot is skipping profiles.** Make sure you havn't changed the structure of the folders and havn't moved and profiles from there original location and make sure you have all the required plugins/botbases/Quest behaviors.
* **Bot is stopping whenever I run the Start profile.** This is because it requires your manual labor, there should be a log message on what its trying todo. If its saying you need to craft level 21 gear and your classes are all level 50+ just edit the Start profile settings and run the Start profile again.
* **I have already unlocked the firmament but I can't craft the collectables** You will need to talk to Potkin in the Firmament as a crafter level 20 or higher.
* **Why do you set to craft gear at 21/40/51/63/70?** To even things out I try to keep crafter and gathering at same level. At level 21 crafters get the ability Great Strides. Level 40 gathering set to help gather items alot quicker and to be able to HQ more frequent. Level 51 so that some of your gear is Heavensward items and also level 53 BTN & MIN tools to that HQ chance is higher. Level 63 gear so that its easier to craft class quest items up until level 70. Level 70 gear because the stats are good and will allow you to HQ the level 80 Dwarven gear.
* **Why are there so many profiles, couldn't you put them in 1 file?** This file would be huge, it will also take ages to load for some people and if there is any errors having seperate files makes it easier to fix.
* **How much gil will be required to level all crafters and gatherers?** I started leveling with 3.4mil gil. I have yet to drop down below 3mil. I have bought items from MB and bought some gear from a vendor but even then from doing a bit of collectables around level 60-70 and doing class quests the profile almost pays for itself.

## What Steps the Profile Will Do

### 1. Learning Crafters and Gathers
You will go around and learn all the crafters and gatherers. There is a quest behaviour that will auto equip main hand tool after it has completed a quest and automatically create a gear set. After you have learnt the classes the profile will call for the bot to stop, you will need to add the gear sets into Lisbeth and configure Lisbeth so that you won't run into any issues.


### 2. Classes to 21
Gathering and crafting classes leveled to 21. Once the classes are at level 21 the Start profile will call for the bot to stop, you will need to craft level 21 gear using Lisbeth. There is a profile already created that has all the level 21 gear that you can import into Lisbeth. Once crafted you can edit the start profile and set 'craft21 "1"' from 1 to 0. If you don't the profile will keep stopping at this point.

### 3. Unlocking Ishgard Firmamentdowbringers crafting gear unti
This porfile will detect if you are able to unlock Ishgard Firmament by checking to see if you have completed the MSQ quest "Litany of Peace". You will need the Firmament unlocked to level up crafters. If however you get stuck on the next part because you can't see gathering nodes and you have unlocked the Firmament it means you will need to talk to Potkin in the Firmamnet to be able to see gathering nodes and craft the crafting recipes. The quest profile will automatically do this tho.

### 3. Crafters to 51
Crafter classes will get leveled to 51 via crafting the Ishgard Firmament collectables and auto turning them in using Kayla's Ishgard HandIn botbase. 

### 4. Gatherers to 51
After gatherers hit level 40 the Start profile will call for the bot to stop to make level 40 gathering gear. There is a profile already created that has all the level 40 gathering gear that you can import into Lisbeth. Once crafted you can edit the start profile and set 'craft40 "1"' from 1 to 0. If you don't the profile will keep stopping at this point. It will then level gatheres to 51.

### 5. Heavensward Aether Currents
The Start profile will check to see if any Aether Current is missing or Quest and then go do it. This is to ensure that materials required for future craft are obtainale and also increases the speed at which you level with flying.

### 6. Craft Level 51 Gear
The Start profile will call for the bot to stop, you will need to craft level 51 gear using Lisbeth. There is a profile already created that has all the level 51 gear that you can import into Lisbeth, this profile also has BTN & MIN tools for level 53. Once crafted you can edit the start profile and set 'craft51 "1"' from 1 to 0. If you don't the profile will keep stopping at this point.

### 7. Crafters to 63
Crafter classes will get leveled to 63 via crafting the Ishgard Firmament collectables and auto turning them in using Kayla's Ishgard HandIn botbase. you level to 51 so when you next craft gear for crafters you will have better chance to increase quality of crafts.

### 8. Stormblood Aether Currents
The Start profile will check to see if any Aether Current is missing or Quest and then go do it. This is to ensure that materials required for future craft are obtainale and also increases the speed at which you level with flying. This profile is called before you level gathering through Heavensward as the next gathering profile may need level a bit in Stormblood in order to reach 63.

### 9. Gatherers to 63
After gatherers hit level 63 the Start profile will call for the bot to stop to make level 63 gear. There is a profile already created that has all the level 63 gear that you can import into Lisbeth. Once crafted you can edit the start profile and set 'craft63 "1"' from 1 to 0. If you don't the profile will keep stopping at this point.

### 10. Craft Level 63 Gear
The Start profile will call for the bot to stop, you will need to craft level 63 gear using Lisbeth. There is a profile already created that has all the level 63 gear that you can import into Lisbeth. Once crafted you can edit the start profile and set 'craft63 "1"' from 1 to 0. If you don't the profile will keep stopping at this point.

### 10. Crafters to 65 non Preferred
If your on a non preferred realm tour crafters will get to level 65.

### 11. Unlock Collecatbles
Profile will unlock collecables and a few other things like Idylshire and melding.

### 12. Craft Class Quest Items
The Start profile will call for a stop here, you will need to learn the Master III books in order to craft items required for Class Quests. There is a Lisbeth profile for Master III and the masterpiece recipe I usually craft is Baklava for Crafter's Yellow Scrip. Once you have got all the books and learnt them you can go ahead and load the Lisbeth profiles for each class, I have put a text document in the pack stating what materials you will need to manually buy to complete the crafts and what items need to be melded with each item. Once crafted you can edit the start profile and set 'craftClass "1"' from 1 to 0. If you don't the profile will keep stopping at this point.

### 13. Class Quests
**This section is split into 2 parts, only have CRP/BSM/ARM/GSM items in you inventory, store rest in retainer or saddle bag. This is so that you inventory doesn't cap out. Once finished edit the start profile setting, clear inventory, add LTW/WVR/ALC/CUL items to your inventory and run the start profile again.** If you have melded the items correctly and crafted the items you should power through the quests. If however you have missed an item Lisbeth will load and craft the item if it can. However if its an item that requires to be melded the profile will stop, this is why we craft and meld items before we run this profile.

### 14. Yellow Scrip Gear
The Start profile will call for the bot to stop and get level 70 gear. This time instead of crafting you will get the Yellow Scrip level 70 gear, this gear is pretty powerful and will be able to craft level 80 gear in HQ and easily level gathering to 80 without any trouble. There is a profile already created that has all the level 70 gear that you can import into Lisbeth. Once gotten you can edit the start profile and set 'craft70 "1"' from 1 to 0. If you don't the profile will keep stopping at this point.

### 14. Crafters to 70
Crafter classes will get leveled to 70 via crafting the Ishgard Firmament collectables and auto turning them in using Kayla's Ishgard HandIn botbase.

### 15. Class Quests non Preferred
Check if all class quests are up to level 70

### 16. Gatherers to 70
Gatherer classes will get leveled to 70 and do quests.

### 17. Classes to 80
Crafter classes will get leveled to 80 via crafting the Ishgard Firmament collectables and auto turning them in using Kayla's Ishgard HandIn botbase. Gatherers to level 80.


I will add Facet quests at a later date, since you can't track the progress of the crystarium deliveries the profile will be for when you hit level 80.
