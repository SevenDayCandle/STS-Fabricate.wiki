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

![image](https://github.com/SevenDayCandle/STS-CardEditor/assets/85974823/c34bcd87-416e-4a8c-b37b-d44199a92305)

Card effects are created by chaining together effect nodes. New nodes can be added as children to existing nodes by dragging items from the top bar onto them. You may also rearrange existing nodes by clicking on them and dragging them onto another node. Clicking on a node without dragging it will open up a details page that lets you edit individual properties of the node. The following types of effects are available:

 * **_Effect_**: The meat of what the effect actually does (e.g. draw cards, grant powers).
 * **_Multi Effect_**: A composite effect whose sub-effects may be executed all at once or selected by the user. Modifiers and conditions above this effect will affect all of its sub-effects.
 * **_Modifier_**: Modifies the output of the effect based on some parameter (e.g. number of cards in hand)
 * **_Condition_**: Determines when the effect can activate (e.g. if played when you have an Attack in hand, or when drawn)
 * **_Multi Condition_**: A composite condition that passes if any one of its sub-conditions passes (i.e. an "or" condition)
 * **_Branch Condition_**: A composite effect that executes one of its sub-effects depending on the output of its child condition (e.g. if you drew a card this turn, gain 1 Strength, otherwise, gain 1 Dexterity)
 * **_Turn Delay_**: The effect will be executed after the specified number of turns

### Damage/Block Editor

![image](https://user-images.githubusercontent.com/85974823/225140266-4d47155e-5357-4120-aa19-e605a0527827.png)

Check the "Enable" checkbox to allow this card to deal damage or give Block. This damage/Block scales off of Strength/Dexterity, respectively. Targeting for damage effects is identical to the card's targeting, while Block effects always target yourself.

You can also chain Conditions, Modifiers, and Sub-Effects to the damage and Block effects, although the available options to choose from are much more limited.

Damage effects have two additional fields:
 * **_Attack Type_**: These affect an Attack's damage calculations as well as its interaction with powers on the target.
 * **_Attack VFX_**: The visual effect that plays on the target when this card is played.

### Power Editor

![image](https://user-images.githubusercontent.com/85974823/225140773-0a6732ad-4bc2-48c7-8f48-c1290966b7d8.png)

The Power Editor allows you to define a custom Power that can be applied with the card's effects. Each custom card can have up to two powers.

Like effects, powers consist of Sub-Effect, Modifiers, and Conditions, although they cannot have a Main Condition. Instead, they have an additional required field called a Trigger, which determines how the Power is activated. There are two types of Triggers:

 * **_Interactable_**: Click on the power to activate the effect once per turn, provided that the conditions are met (e.g. paying Energy)
 * **_When_**: The power will trigger whenever a specified condition is met (e.g. whenever you Exhaust a card)

There are a few other fields available on this page to further customize the way the entire effect works:
 * **_Uses_**: The number of times this power can activate. If it is at -1, then it can be activated any number of times.
 * **_Choices_**: Identical to effects
 * **_If/Else_**: Identical to effects
 * **_Or_**: Identical to effects

Once you have created your power, click on one of the "Add to Effect" buttons to add a special Sub-Effect to the corresponding effect that applies this power. You will then be able to choose which targets the effect will apply the power to, as well as how many turns it will last.

![image](https://user-images.githubusercontent.com/85974823/225404624-9306f1f8-8ed0-4ccc-b412-bf0f3bf8e904.png)

# Using Custom Cards in Runs

There are several ways to access custom cards in your runs:
1. The custom run menu has a checkbox called "Custom Cards" that lets you use all custom cards created for your selected character for that run.
2. The "Enable Custom Cards in Normal Runs" option in the Mod Settings menu lets you use all custom cards created for the current character in your runs.
3. If you have the "Enable Debug Functionality" option in EUI enabled, you can right-click cards on its card pool screen to add them to your hand or deck.
4. Use the "obtaincustom" or "obtaindeckcustom" Basemod console command.
5. If you have ImGUI enabled, select your custom card in its card spawning panel.

# Exporting Custom Cards

When you save a custom card, its data will be placed in a subdirectory in your game folder called `custom`. There will be two files corresponding to your card whose name is equivalent to that card's ID: a JSON file containing the actual card data, and a PNG file containing the card's image.

All JSON files in this directory are read when the game is first loaded, when clicking on the "Reload Cards" button on the custom card selection screen, or when the reloadcustoms Basemod console command is used. If the latter two options are used, cards that are no longer backed by a JSON file will be deleted. Cards do not need to have a PNG image to be loaded; they will be given a placeholder image in this instance.