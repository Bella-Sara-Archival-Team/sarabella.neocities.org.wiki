**Game:** [[Website Games|Website Games]] - [[Adventures|Website Games - Adventures]]

---

Below is a reconstruction of the folder structure for the original adventures game. Missing files are marked with italics, and localised files are marked with the languages for which we have the original file, though do note that additional files probably do exist, we just do not have enough reference for them to add them to the list. All the files that we have so far have been found via cache dumping, so that is likely to be our best bet for finding more of the missing files.

As a note for the file types:
- swf files were used to store the assets for the game (images and animations)
- xml files were used to store much of the static data for the game (such as how long it takes weeds to spawn, or each horse's favourite food). Many of these were localised
- pbelevel were likely used to store user-specific data about quest progress and current inventory. They are unlikely to be important for game restoration (since we are using a different method to save user data), but are still marked here for reference

Also note that capitilisation on file/folder names does not appear to have been important, so capitilisation below can generally be ignored.

```
-Flash
|
|--Adventures
| |
| |--Art
| | |--Cutscenes
| | | |--*Carousel.swf*
| | | |--FP04.swf
| | | |--*GP01.swf*
| | | |--*herdstory_bellasara.swf*
| | | |--*herdstory_bellasara.xml*
| | | |--*herdstory_elemyn.swf*
| | | |--*herdstory_elemyn.xml*
| | | |--*herdstory_islander.swf*
| | | |--*herdstory_islander.xml*
| | | |--*herdstory_shahazar.swf*
| | | |--*herdstory_shahazar.xml*
| | | |--*herdstory_valeryk.swf*
| | | |--*herdstory_valeryk.xml*
| | | |--*snow.swf*
| | |
| | |--Inventory
| | | |--clothesinventory.swf
| | | |--herdcardinventory.swf
| | | |--horsecardinventory.swf
| | | |--items.swf
| | | |--items2.swf
| | | |--plantinventory.swf
| | |
| | |--NPCs
| | | |--carefoals1.swf
| | | |--humans.swf
| | | |--humansthumbnail.swf
| | | |--herdhorses.swf
| | | |--herdhorsesthumbnail.swf
| | | |--horses1.swf
| | | |--horses2.swf
| | | |--horses3.swf
| | | |--horsesthumbnail.swf
| | | |--magicalfriends.swf
| | | |--magicalfriendsthumbnail.swf
| | |
| | |--Plants
| | | |--plant.swf
| | |
| | |--Tilesets
| | | |--canterfarms.swf
| | | |--castletown.swf
| | | |--cottageobjects1.swf
| | | |--cottagerooms.swf
| | | |--desert.swf
| | | |--forestcave.swf
| | | |--objectsthumbnail.swf
| | | |--petalhome.swf
| | | |--placeableobjects1.swf
| | | |--placeableobjects2.swf
| | | |--placeableobjects3.swf
| | | |--ruralsky.swf
| | | |--worldobjects1.swf
| | | |--vtworldobjects.swf
| | |
| | |--Zones
| | | |--R001.swf
| | | |--R010.swf
| | | |--R011.swf
| | | |--R050.swf
| | | |--Z001.swf
| | | |--Z002.swf
| | | |--Z003.swf
| | | |--Z004.swf
| | | |--Z005.swf
| | | |--Z006.swf
| | | |--Z007.swf
| | | |--Z008.swf
| | | |--Z009.swf
| | | |--Z010.swf
| | | |--Z011.swf
| | | |--Z012.swf
| | | |--Z013.swf
| | | |--Z015.swf
| | | |--Z016.swf
| | | |--Z022.swf
| | | |--Z023.swf
| | | |--Z025.swf
| | | |--Z026.swf
| | | |--Z027.swf
| | | |--Z028.swf
| |
| |--Magicmatch
| | |--magicmatch.swf
|
| |--FakeUser
| | |--PlayerCharacter.xml
| | |--Tokens.xml
| | |--*Inventory.pbelevel*
| | |--*Avatar.pbelevel*
| | |--*QuestFilesList.pbelevel*
| | |--*ActivatedQuests.pbelevel*
| | |--*Completed.pbelevel*
| | |--*R001.pbelevel*
| | |--*R010.pbelevel*
| | |--*R011.pbelevel*
| | |--*R050.pbelevel*
| | |--*Z001.pbelevel*
| | |--*Z002.pbelevel*
| | |--*Z003.pbelevel*
| | |--*Z004.pbelevel*
| | |--*Z005.pbelevel*
| | |--*Z006.pbelevel*
| | |--*Z007.pbelevel*
| | |--*Z008.pbelevel*
| | |--*Z009.pbelevel*
| | |--*Z010.pbelevel*
| | |--*Z011.pbelevel*
| | |--*Z012.pbelevel*
| | |--*Z013.pbelevel*
| | |--*Z015.pbelevel*
| | |--*Z016.pbelevel*
| | |--*Z022.pbelevel*
| | |--*Z023.pbelevel*
| | |--*Z025.pbelevel*
| | |--*Z026.pbelevel*
| | |--*Z027.pbelevel*
| | |--*Z028.pbelevel*
| |
| |--Maps (these files do not contain localization data)
| | |--R001.xml
| | |--R010.xml
| | |--R011.xml
| | |--R050.xml
| | |--Z001.xml
| | |--Z002.xml
| | |--Z003.xml
| | |--Z004.xml
| | |--Z005.xml
| | |--Z006.xml
| | |--Z007.xml
| | |--Z008.xml
| | |--Z009.xml
| | |--Z010.xml
| | |--Z011.xml
| | |--Z012.xml
| | |--Z013.xml
| | |--Z015.xml
| | |--Z016.xml
| | |--Z022.xml
| | |--Z023.xml
| | |--Z025.xml
| | |--Z026.xml
| | |--Z027.xml
| | |--Z028.xml
| |
| |--Quests
| | |--collectibles.xml (fr): A set of adventures based on collecting a certain number of an item for an npc
| | |--freeplay.xml (fr): The main 'free' adventures that did not require codes to be unlocked. Appears to have been replaced with an updated version later on
| | |--freeplay_v2.xml (fr): The main 'free' adventures that did not require codes to be unlocked.
| | |--gp.xml (fr)
| | |--tutorials.xml (fr)
| | |--intro_cottage.xml (fr)
| | |--furniturestore.xml (fr): Short quest used to introduce the shopping feature
| | |--repeatable.xml (fr)
| | |--free_springfestival.xml (fr)
| | |--sc_1.xml (fr): Spring carnival adventure for finding the Bella carousel horse
| | |--*sc_2.xml*: Spring carnival adventure
| | |--*sc_3.xml*: Spring carnival adventure
| | |--*sc_4.xml*: Spring carnival adventure
| | |--*sc_5.xml*: Spring carnival adventure
| | |--sc_6.xml (fr): Final spring carnival adventure for after the other five have been completed
| | |--spc1activation.xml (fr): Short 'adventure' used to give a reward for activating spring carnival cards (1-5)
| |
| |--Shops (these files do not contain localization data)
| | |--*avatarCreation.xml*
| | |--*Shop1.xml*
| | |--*Shop2.xml*
| | |--FurnitureShop.xml
| | |--*MagicalfriendShop.xml*
| | |--*BookShop.xml*
| |
| |--*Templates*
| | |--*UI.pbelevel*
| | |--*Detritus.pbelevel*
| | |--*NPCS.pbelevel*
| | |--*PlaceableObject.pbelevel*
| | |--*Plants.pbelevel*
| | |--*Player.pbelevel*
| | |--*Soil.pbelevel*
| | |--*WorldObject.pbelevel*
| | |--*Zone.pbelevel*
| | |--*Inventory.pbelevel*
| | |--*Avatar.pbelevel*
| |
| |--UI
| | |--shared.xml (fr)
| | |--ZoneNames.xml (fr)
```