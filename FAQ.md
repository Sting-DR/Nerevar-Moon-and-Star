## FAQ
- [OpenMW Crash / Not Launching / Shaders not working properly](#openmw-crash--not-launching--shaders-not-working-properly)
- [Automatically Disabled Plugins](#automatically-disabled-plugins)
- [New keybinds for added actions](#new-keybinds-for-added-actions)
- [Notable Gameplay and Balance Changes](#notable-gameplay-and-balance-changes)
- [Misaligned HUD / Transparent box on screen](#misaligned-hud--transparent-box-on-screen)
---
 
### OpenMW Crash / Not Launching / Shaders not working properly:  
 
* If OpenMW.exe refuses to launch through MO2 with any error mentioning antivirus preventing it,   
  Just restart MO2 and try launching it again.
 
* If your OpenMW.exe crashes on start with the text,   
 
  OpenMW: Fatal error
  failed initializing shader: objects   
  
  This almost always means you're on a wrong version of OpenMW, or something else went wrong with the OpenMW setup.   
  *Try re-downloading and re-installing the linked OpenMW and following the install guide to set it up again.*
 
* If PBR shaders hasn't been installed properly, specular textures will result in a **green/blue shine on most textures.**   
This is different from the cyan/green screen issue which is addressed below.
 
* If you encounter a **green/cyan screen bug** then you're probably *launching the game through the Openmw-launcher.exe instead of Openmw.exe*
  
* If you are seeing red textures ingame inplace of dark/black areas then go to the post processing menu again and disable both Multi-LUT_performance and Multi-LUT_interior_performance.
 
---
### Automatically Disabled Plugins
 
- When loading up your game if you happen to come across the issue of having multiple plugins disabled all you have to do is try 
  unchecking and checking back a random esp in the load order from mo2.  
    
  That should sync up your mo2 load order and openmw enabled esps again.
 
- If the plugins are somehow disabled in MO2 itself,  
  Right click on any plugin and select enable all.   
  Then manually disable all esps from right under the last esm (which should be Vvardenfell On Vellum.esm for now) to groundcover.omwaddon.esp
---
 
### New keybinds for added actions:  
| Key | Action | Mod |
|---|---|---|
| U | Toggle Photo Mode | [Photo Mode for OpenMW](https://www.nexusmods.com/morrowind/mods/57040) |
| Shift | Hold to sprint/walk fast | [Slim Sprinting](https://www.nexusmods.com/morrowind/mods/61214) |
| E | Allows you to climb over various surfaces, only works when a visual indicator appears below the crosshair | [Simple Climbing](https://www.nexusmods.com/morrowind/mods/61066) |
| N | Undress or dress back up instantly, helpful for taking baths | [Devilish Dress Undress Hotkey](https://www.nexusmods.com/morrowind/mods/57941) |
| V | Equip any Light sources you have | [LightHotkey](https://www.nexusmods.com/morrowind/mods/60740) |
| X | Toggle status bars lock for target while you're looking at them | [Enemy Plate](https://www.nexusmods.com/morrowind/mods/61255) |
| C | Command followers depending on what you are looking at | [Follower Commands](https://www.nexusmods.com/morrowind/mods/58818) |
| R | While hovering over an item in your inventory, equip/use it | [Inventory Extender](https://www.nexusmods.com/morrowind/mods/59205) |
| Alt | While hovering over an item to to compare it to your equipped item | [Inventory Extender](https://www.nexusmods.com/morrowind/mods/59205) |
| K | While hovering over an item in your inventory, mark it as junk | [Loot n Dump - Mark as Junk and Autosell Items](https://www.nexusmods.com/morrowind/mods/60373) |
| Z | Bring up the added new Journal | [Questman - Modern Quest Journal](https://www.nexusmods.com/morrowind/mods/59493) |
| F7 | Open notepad with pinnable notes | [ToDoNotes](https://www.nexusmods.com/morrowind/mods/60610) |
| G | While focusing on an item (not owned by other NPCs), move it around | [Perfect Placement](https://www.nexusmods.com/morrowind/mods/46562) |
| G | When facing a locked door, knock on it — if the owner is inside they will open it shortly | [Devilish Knocking](https://www.nexusmods.com/morrowind/mods/59672) |
| Shift + 1/2/3 | Switch the active quick-select hotbar | [QuickSelect Ultimate](https://www.nexusmods.com/morrowind/mods/57590) |
| Shift + F | Dispose of a body while looking at its inventory | [Quickloot](https://www.nexusmods.com/morrowind/mods/54950) |
| Shift + R | Open the vanilla looting window while looking at a container | [Quickloot](https://www.nexusmods.com/morrowind/mods/54950) |
| Shift + Right-click | Open inventory without the character swirl animation | [Inventory Extender](https://www.nexusmods.com/morrowind/mods/59205) |
| Shift + Space | Pick up a book instead of reading it (may break a few quest scripts) | [Book Pickup](https://www.nexusmods.com/morrowind/mods/46625) |
| Hold R | Bring up spell wheel | [Handy Stylish Quick Access Wheels](https://www.nexusmods.com/morrowind/mods/60449) |
| Hold F | Bring up weapon wheel | [Handy Stylish Quick Access Wheels](https://www.nexusmods.com/morrowind/mods/60449) |
| X | While raising a weapon for attack, attempt a spellstrike — combine weapon and spell attacks together | [Spellstrike](https://www.nexusmods.com/morrowind/mods/59812) |
| Left-Alt | Parry | [N'Garde](https://www.nexusmods.com/morrowind/mods/58658) |
---
 
### Notable Gameplay and Balance Changes:
| Feature | Description | Mod / Source |
|---|---|---|
| Game Difficulty | Game Difficulty can be adjusted using the script settings in-game | [Harder Better Faster Stronger (HBFS)](https://www.nexusmods.com/morrowind/mods/55542) |
| Survival Mechanics | Several immersive survival mechanics added to the game. All of them can be disabled or tweaked using the script settings if needed in Sun's Dusk: Primary Needs | [Sun's Dusk](https://www.nexusmods.com/morrowind/mods/57526) |
| Faction Requirements | Faction Favored Skills and Attributes have been changed, check the mod-page to find the new joining requirements | [Better Faction Favored Skills and Attributes](https://www.nexusmods.com/morrowind/mods/59168) |
| Magicka Regen | All characters in-game now regen magicka depending on various factors, primarily the Willpower stat. Hover over the magicka bar in your inventory screen to see regen rate | [State-Based Magicka Regen](https://www.nexusmods.com/morrowind/mods/58254) |
| Armor Affects Cast Chance | Wearing armor now affects your chance of casting spells, reaching 50 in the respective armor skill removes this penalty | [Armor Affects Magic](https://www.nexusmods.com/morrowind/mods/60400) |
| Summoned Creatures: Soul Trap | Summoned Creatures cannot be soul trapped | [Friendlier Fire](https://www.nexusmods.com/morrowind/mods/57975) |
| Summoned Creatures: Obedience | Summoned Creatures may act disobedient depending on enemy level | [Disobedient Summons](https://www.nexusmods.com/morrowind/mods/58542) |
| Hidden Traps | All traps are hidden initially, try using a probe to have a chance of revealing the trap | [Hidden Traps](https://www.nexusmods.com/morrowind/mods/59667) |
| Lock Breaking | All locks are breakable by hitting them if you have enough strength | [Brute Force](https://www.nexusmods.com/morrowind/mods/57841) |
| NPC Behavior | Harsh weather will make wandering NPCs go to their homes / taverns or kind of disappear for the duration of the weather. | [Lua NPC Schedule](https://www.nexusmods.com/morrowind/mods/58635) |
| Owned Books | NPCs no longer allow you to read owned books for free. Either befriend them (80 disposition), or sneak to read the book illegally | [Shelf Control](https://www.nexusmods.com/morrowind/mods/57441) |
| Item Ownership | When an NPC dies or disappears, they lose ownership of all previously owned items | [Dead Mer Tell No Tales](https://www.nexusmods.com/morrowind/mods/57431) |
| Night Curfew | Loitering around at night time in cities is prohibited, allowed only if you carry a light source with you | [Night Patrol](https://www.nexusmods.com/morrowind/mods/58553) |
| Vampirism & Helmets | Wearing Helmets will hide your vampirism from all NPCs | [Hiding Vampirism Under Helmets](https://www.nexusmods.com/morrowind/mods/58216) |
| Vampire Sun Protection | You can protect yourself from sun damage as a vampire by completely covering your body with clothing or armor | [Protection From Sun Damage](https://www.nexusmods.com/morrowind/mods/58399) |
| Necromancy and Daedra summoning Prohibition | Necromancy and summoning Daedra is prohibited in most cities. | [Illegal Necromancy](https://www.nexusmods.com/morrowind/mods/58335) |
 
---
### Misaligned HUD / Transparent box on screen:  
 
If you are playing with any resolution other than 1080p you'll likely come across some of the HUD elements spread out weirdly on your screen.  
They can be easily adjusted by unlocking their position and dragging them around to your liking through the in-game script settings for the following mods -  
- OpenHUD Rerework
- TimeHUD
- Sun's Dusk: UI (can be dragged around when the game is paused)
- Best Friends Forever: HUD (follower HUD that only appears when you have a companion in your party)
 
  for HUD customization adjust the above mod settings to your liking plus OpenHUD Enemy Plate for target 
  HUD display.
 ---
 
