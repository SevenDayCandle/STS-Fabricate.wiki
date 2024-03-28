# Using the Card Creator

## Selecting a Card to Edit

To access the card creator, click on the "Customize" option on the main menu and select the card creator in the submenu that pops up.

![image](https://user-images.githubusercontent.com/85974823/225404372-d69ed98f-7ce1-46a5-873e-ca61f90af394.png)

You will be taken to a grid that shows all of the custom cards you have created for each character. There are several options for you to take on this page.

![image](https://user-images.githubusercontent.com/85974823/225131693-a30bdd4d-8ea7-40fc-8b99-2f4cf920a3b9.png)

* **_Open Card Folder_**: Open the game folder containing your custom-made cards. This is a subdirectory called "custom" in your Slay the Spire game folder.
* **_Reload Cards_**: Updates the custom card grid to reflect all of the cards currently in the folder mentioned above. This will REMOVE any cards that have been moved out of the folder
* **_Load From Card_**: Create a card using an example template based off of cards in the base game
* **_New Card_**: Create a card from a blank slate

You may also right-click a card you have already created for additional options:

* **_Duplicate_**: Create a copy of the card with the same card color
* **_Duplicate to Color_**: Create a copy of the card underneath a different card color. Incompatible effects will not be carried over
* **_Delete_**: Delete the card

## Editing a Card

### Common Actions

![image](https://github.com/SevenDayCandle/STS-CardEditor/assets/85974823/45f64475-d051-45ae-9f85-e68baabf3889)


Selecting a card to edit will open up another screen comprised of several pages as well as buttons for performing various actions on the card.

Label | Description
--- | ---
A | This lets you manage alternate upgrade paths for your card. All upgrade paths share the same Primary Info, but their attributes and effects can differ.
B | This lets you load a card image to use for your card. See the Image Editor section below for more details.
C | This reverts the last change you made to your card
D | This saves all changes made to your card
E | This discards all changes made to your card
F | This bar lets you access individual pages to further customize your card's effects.

### Image Editor

![image](https://user-images.githubusercontent.com/85974823/225139862-9c59e738-8899-46ae-93eb-d0f39272ba5c.png)

This editor allows you to load an image from an existing card, a file on your computer, or your clipboard. Any image format that is compatible with the java.awt.Image class (e.g. PNG, JPG, BMP) will work.

After loading a card, you can use the scrollbar to zoom in or out to adjust the portion of the image that will be used for the card.

Note that if you save an image, it will only get written to disk if you save the card as well.

### Primary Info Editor

![image](https://github.com/SevenDayCandle/STS-CardEditor/assets/85974823/0ee4c4bc-531a-4d62-bd6a-a11db41abc8f)


The Primary Info page lists basic properties of the card such as its Rarity and Type. Hovering over the dropdowns will provide you on more details about what they do.

 * **_ID Suffix_**: This is used to construct the card's ID, which is in turn used to reference instances of this card in the console (i.e. through the obtaincustom command) as well as the file name it is given when saving the card. Card IDs are generated with the following format: `PCLC_{name_of_card_color}_{id_suffix}`. An ID suffix is automatically generated for you by default when creating a card. You may click this field to edit it, but two cards under the same color CANNOT have the same ID suffix. 
 * **_Name_**: The name of the card as it will appear to the player. Use the Language dropdown to adjust the card's name for different languages. Languages that do not have a name will default to the English name.

### Attributes Editor

![image](https://user-images.githubusercontent.com/85974823/225139992-f79cdc6e-6bc6-40ed-8dd7-b486b5f92d3e.png)

 * **_Tags_**: In the dropdown, the left-hand number signfies the number of uses the Tag has while un-upgraded, while the right-hand number determines the number of uses for the upgraded card. For more information on how Tags work, see https://github.com/SevenDayCandle/STS-CardEditor/wiki/Custom-Mechanics#tags.
 * **_Attribute Editors_** (Damage, Block, Damage Ct., etc.): The top value signifies the base amount of this stat. The bottom value signifies the amount that this stat is increased per upgrade level.

### Effect Editor

![image](https://github.com/SevenDayCandle/STS-CardEditor/assets/85974823/34a19ae4-a4d4-4f77-9322-8469a393366d)

Card effects are created by chaining together effect nodes. 


Label | Description
--- | ---
A | New nodes can be added as children to existing nodes by dragging items from the top bar onto them
B | Rearrange existing nodes by clicking on them and dragging them onto another node. Clicking on a node without dragging it will open up a details page that lets you edit individual properties of the node
C | Clicking on the root node will allow you to change it into a *Main Condition* node, which determines how the effects underneath act when played, as well as what effects are available

The following types of effects are available:

 * **_Effect_**: The meat of what the effect actually does (e.g. draw cards, grant powers).
 * **_Multi Effect_**: A composite effect whose sub-effects may be executed all at once or selected by the user. Modifiers and conditions above this effect will affect all of its sub-effects.
 * **_Trait_**: Modifies a value on the source object (e.g. damage value on a card). This can also be used in powers to provide passive bonuses to the player.
 * **_Modifier_**: Modifies the amounts of the node below it based on some parameter (e.g. number of cards in hand)
 * **_Condition_**: Determines when the effect can activate (e.g. if played when you have an Attack in hand, or when drawn)
 * **_Multi Condition_**: A composite condition that passes if any one of its sub-conditions passes (i.e. an "or" condition)
 * **_Branch Condition_**: A composite effect that executes one of its sub-effects depending on the output of its child condition (e.g. if you drew a card this turn, gain 1 Strength, otherwise, gain 1 Dexterity)
 * **_Turn Delay_**: The effect will be executed after the specified number of turns. 

**_NOTE:_** Turn Delay nodes are not affected by Modifiers (those nodes will affect this node's child instead)

The following types of *Main Conditions* are available:
 * **_Limited_**: Can only activate once per battle, across all card copies
 * **_Semi-Limited_**: Can only activate once per turn, across all card copies

### Damage/Block Editor

These editors allow you to define damage effects scaling off of a card's damage stat or block effects scaling off of a card's block stat respectively. These are identical to the effect editors but come with a few differences:
 * Clicking on the root note will provide you with a node that defines the card's damage move or block move
 * Certain conditions and modifiers are unavailable
 * Only effects that modify card damage/block output are available

### Power Editor

![image](https://github.com/SevenDayCandle/STS-Fabricate/assets/85974823/61ccb6ff-0102-4459-8378-e7f689277b71)

The Power Editor allows you to define a custom Power that can be applied with the card's effects. The way the Power behaves when applied to the player is determined by its Main Condition

The following types of *Main Conditions* are available:
 * **_Interactable_**: Click on the power to activate the effect once per turn, provided that the conditions are met (e.g. paying Energy)
 * **_Passive_**: This power applies passive modifications to cards, such as modifying their damage, when their condition is met
 * **_When_**: The power will trigger whenever a specified condition is met (e.g. whenever you Exhaust a card)

When selecting effects through nodes, some effects may be greyed out. This means that they will have no effect under the current Main Condition.

Once you have created your power, click  the "Add to Effect" buttons to add a special Effect node that applies this power to one of your effect pages. You can edit this node to choose which targets the effect will apply the power to, as well as how many turns it will last.

![image](https://github.com/SevenDayCandle/STS-Fabricate/assets/85974823/d35de795-a01f-4faf-a22e-15c4a51814d4)

# Using the Relic Creator

![image](https://github.com/SevenDayCandle/STS-CardEditor/assets/85974823/c4a70a58-d2a5-4457-bb51-7dd11bbd83d1)


W.I.P.

# Using Custom Cards in Runs

There are several ways to access custom cards in your runs:
1. The custom run menu has a checkbox called "Custom Cards" that lets you use all custom cards created for your selected character for that run.
2. The "Enable Custom Cards in Normal Runs" option in the Mod Settings menu lets you use all custom cards created for the current character in your runs.
3. If you have the "Enable Debug Functionality" option in EUI enabled, you can right-click cards on its card pool screen to add them to your hand or deck.
4. Use the "obtaincustom" or "obtaindeckcustom" Basemod console command.
5. If you have ImGUI enabled, select your custom card in its card spawning panel.

# Exporting Custom Items

Saved custom items are located in a subdirectory in your game folder called `custom`. This folder is split into further subfolders named after the types of items they hold. In each folder, there will be two files corresponding to your item whose name is equivalent to that item 's ID: a JSON file containing the actual data, and a PNG file containing the item 's image.
- {path to your STS installation}/custom/blights: Contains custom blights
- {path to your STS installation}/custom/cards: Contains custom cards
- {path to your STS installation}/custom/potions: Contains custom potions
- {path to your STS installation}/custom/powers: Contains custom powers
- {path to your STS installation}/custom/relics: Contains custom relics

There are additional subfolders in this folder that contain auxiliary information used by the items listed above
- {path to your STS installation}/custom/flag: Contains custom flags used by custom cards
- {path to your STS installation}/custom/loadout: Contains custom sets used by custom cards
- {path to your STS installation}/custom/preset: Contains starting loadout configurations used by characters that support them (e.g. The ___)

All JSON files in this directory are read when the game is first loaded, when clicking on the "Reload Items" button on the custom card/relic selection screen, or when the reloadcustoms Basemod console command is used. If the latter two options are used, items that are no longer backed by a JSON file will be deleted. Items do not need to have a PNG image to be loaded; they will be given a placeholder image in this instance.

# Uploading to Steam

There are two ways to share your custom items on Steam:
- Bundling them into a traditional JAR file that registers items with Fabricate and uploading that to the Steam workshop (Recommended method)
- Uploading a loose folder containing your Fabricate items to the Steam workshop

## Method 1: Traditional Mod

This is the recommended method for sharing custom cards through the Workshop, as it will ensure that your bundle will contain the intended experience as it receives updates, and it also allows for the player to toggle the bundle on or off without having to unsubscribe from the mod.

First off, you'll need to set up a Java project for your mod. If you are new to STS modding, I recommend starting off with https://github.com/Alchyr/BasicMod (https://github.com/DarkVexon/ProTemplate is another option for experienced modders). You will also need to be familiar with Java.

To incorporate your custom items into a traditional mod, create a folder in your project's resources directory (usually located in src/main/resources subfolder) that contains a single type of entity (i.e. cards, relics, potions) along with their images. In your code, you will then want to call one of the following methods, depending on what type of entity you are loading:

Call | Description
--- | ---
PCLCustomCardSlot.addProvider | For custom cards
PCLCustomRelicSlot.addProvider | For custom relics
PCLCustomPotionSlot.addProvider | For custom potions
PCLCustomBlightSlot.addProvider | For custom blights
PCLCustomPowerSlot.addProvider | For custom powers

All five methods take in a singular CustomFileProvider object, which must provide a FileHandle to said directory through its getFolder() method. These methods need to be called before BaseMod's PostInitializeSubscriber hooks are called, as the custom items will be loaded in Fabricate's PostInitializeSubscriber hook.

## Method 2: Loose Folder

This method does not require any code or Java experience, but your mod will not be visible in the MTS launcher. Items uploaded through this method will get automatically picked up by Fabricate when the game launches.

To do this, follow these steps:
1. Make a copy of Slay The Spire's default mod upload template (located in the base game's folder)
2. In the content folder, create a folder called "custom". The folder MUST have this exact name, or the items within will not get loaded
3. Add the content folders from the "custom" folder in your base game directory that you wish to share into the new "custom" folder. Be sure to preserve the exact folder structure of the original "custom" folder, or the items within will not get loaded
4. Upload the resulting mod by executing a command prompt based out of the base game's folder to execute the "mod-uploader.jar" file in that folder. This will look something like this on Windows.
```
java.exe -jar mod-uploader.jar upload -w {FOLDER_WITH_YOUR_CONTENT}
```

Fabricate items uploaded in this fashion will remain available unless the Workshop item is unsubscribed from, the files in the workshop folder get moved, or files are deleted through Fabricate (such files are treated as any other Fabricate item, and as such can freely be editing, copied, or deleted in-game). Updates to your workshop item will replace or update any items currently in the targeted workshop folder.

If you go with this method, it is highly recommended to mention the content in this section in your mod's front page to avoid confusion on the user end.