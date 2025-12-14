**You Are Here:** [[Website|Website]] - [[Adventures|Website Games - Adventures]] - [[Adventures References|Website Games - Adventures - References]] - [[Entity Interactions|Website Games   Adventures   Entity Interactions]]

---

## References:

* [Official Info Pages - Actions](https://web.archive.org/web/20100402160431/http://bellasara.com/bsa-help-gameui-actions.aspx)

* [Cached Template Files](https://github.com/Bella-Sara-Archival-Team/bellasaraarchives/tree/main/archive%20dump/0.%20From%20caches/Adventures/Templates)


## Interactive Entity Types

* The following template types have interaction commands:

    * Detritus

    * NPCs

    * Plants

    * Placeable Objects

    * World Objects


## Interaction Commands and Icons

* <img width="79" height="94" alt="ToolsIconGive_1" src="https://github.com/user-attachments/assets/b050204f-2e91-439f-bd27-309990ca06ed" /> Give: Uses an item on the entity and removes it from your inventory

    * NPCs, Placeable Objects, World Objects - `GiveCommand`

* <img width="79" height="85" alt="ToolsIconUse_1" src="https://github.com/user-attachments/assets/bc1edf74-47f9-4a14-8502-26b6511270c6" /> Use: Uses an item on the entity, but does not remove it from your inventory

    * NPCs, World Objects - `ApplyCommand`

* <img width="79" height="99" alt="ToolsIconTake_1" src="https://github.com/user-attachments/assets/7ec9fdc3-8a8a-45ab-ac85-d10e3f5578e2" /> Take: Removes the item from the world and adds it to your inventory

    * Detritus, NPCs, Placeable Objects, World Objects - `TakeCommand`

    * Plants - `TakePlantCommand`

* <img width="79" height="79" alt="ToolsIconTrash_1" src="https://github.com/user-attachments/assets/1cdfb387-c353-4265-9628-78b593aec145" /> Trash: Removes the item from the world. No item is picked up, it is simply removed

    * Detritus, World Objects - `TrashCommand`


### NPCs

* <img width="79" height="79" alt="ToolsIconTalk_1" src="https://github.com/user-attachments/assets/8bee0dfc-2495-4f82-8464-aa4f2a784dc5" /> Talk: Checks if the NPC has available dialogue

    * NPCs - `TalkCommand`

* <img width="79" height="79" alt="ToolsIconShop_1" src="https://github.com/user-attachments/assets/30de347c-1606-4937-99de-f2fe69e66551" /> Shop: Opens the shop UI

    * NPCs - `ShopCommand`

    * NPCs - `AvatarShopCommand`

* <img width="93" height="93" alt="ToolsIconMove_1" src="https://github.com/user-attachments/assets/f17006b5-beac-4062-ae52-a6e876393f5d" /> Move: Used on certain NPCs to allow you to move them

    * NPCs - `MoveCommand`

* <img width="96" height="86" alt="ToolsIconPlay_1_crop" src="https://github.com/user-attachments/assets/ee3eea84-a605-4f2a-96c1-58c8eb80d57f" /> Play: Appears to only be used for the Twinkle Imp to open the Magic Match game

    * NPCs - `InteractCommand`

* <img width="79" height="79" alt="ToolsIconBrush_1" src="https://github.com/user-attachments/assets/be3469bd-3fe8-4d8b-932a-ec32efdb7900" /> Brush:

    * NPCs - `BrushCommand`


### Plants

* <img width="79" height="79" alt="ToolsIconWater_1" src="https://github.com/user-attachments/assets/54278336-af32-4324-99a0-2d1b5dc326d4" /> Water: Waters a plant so it is allowed to grow

    * Plants - `WaterPlantCommand`

* <img width="79" height="79" alt="ToolsIconUproot_1" src="https://github.com/user-attachments/assets/0408a374-d2a9-4a53-b1d2-59b9f5b3ef52" /> Uproot: Removes a plant and takes its seeds back

    * Plants - `UprootCommand`

* <img width="78" height="79" alt="ToolsIconCollect_1_crop" src="https://github.com/user-attachments/assets/8698c885-24ba-45a1-8683-2588c9da7d76" /> Collect: Harvests produce from a plant, but leaves the plant behind. The plant will get set back a few stages, so you will need to wait for the plant to regrow

    * Plants - `CollectPlantCommand`


### Placeable Objects

* <img width="93" height="79" alt="ToolsIconChangeVariant_1" src="https://github.com/user-attachments/assets/cca10f79-a9af-4eac-8742-90d117d15468" /> Change Variant:

    * Placeable Objects - `VariantCommand`

* <img width="79" height="79" alt="ToolsIconRotate_1" src="https://github.com/user-attachments/assets/0e27cc5a-7f85-4b42-946a-bf861a76fcff" /> Rotate:

    * Placeable Objects - `RotateCommand`


### Unknown

* <img width="79" height="79" alt="ToolsIconPlayMovie_1" src="https://github.com/user-attachments/assets/9bfaabc3-a63b-41c7-9786-cb9f131f82b5" /> Play Movie: Unused?

* Unknown:

    * Placeable Objects - `StackCommand`

    * Placeable Objects - `UnstackAllCommand`

    * Placeable Objects - `UnstackCommand`

    * Placeable Objects, World Objects - `TradeCommand`

    * World Objects - `WaterRemoveCommand`
