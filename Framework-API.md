_This page is currently incomplete._

# Using Fabricate as an API

If your mod is *not* dependent on Fabricate to run, any calls to the API should always be encapsulated with the following condition, which will ensure that the code is only run when Fabricate is loaded:
`Loader.isModLoaded("pinacolada-fabricate")`

If your mod *requires* Fabricate to run (i.e. all its cards are made with its framework), you should add "pinacolada-fabricate" as a hard dependency to the dependencies field in your ModTheSpire.json file.

# Annotations

Fabricate introduces several new annotations to quickly register components with the game within a single class file:

Name | Variables | Description
--- | --- |---
VisibleCard | N/A | Automatically registers a card extending AbstractCard with BaseMod. This class MUST have a constructor with no parameters
VisiblePotion | N/A | Automatically registers a potion extending AbstractPotion with BaseMod. This class MUST have a constructor with no parameters
VisibleRelic | N/A | Automatically registers a relic extending AbstractRelic with BaseMod. This class MUST have a constructor with no parameters
VisibleSkill | `data` (String) | Registers a PSkill with Fabricate to allow it to be selectable in the card creator. See https://github.com/SevenDayCandle/STS-CardEditor/wiki/Framework-API#adding-a-new-pskill for more details. `data` defaults to "DATA" if omitted.

# PCLCustomCardSlot

This class characterizes a custom card that has been loaded from a JSON file. If you have JSON files that you have created with Fabricate, you can have them loaded by Fabricate whenever it reloads its custom cards by subscribing a CustomCardFileProvider:

```
CustomCardFileProvider provider = ...;
PCLCustomCardSlot.addProvider(provider);
```

Your provider must implement a method called `getCardFolder`, which returns a FileHandle that points to a folder that contains your custom cards.


# PSkills

## Introduction

PSkills are objects that encapsulate individual "effects" in Slay the Spire. Such effects include card effects, potion effects, relic effects, and even monster moves. There are several benefits of using PSkills to characterize effects versus coding effects for specific objects manually:

- PSkills can be re-used over multiple objects. For example, if you want multiple potions to apply powers to a random enemy, you can simply use the PMove_StackPower skill on those potions instead of coding up the targeting logic for each potion separately
- PSkills generate descriptions for their effects automatically. This means that you don't have to worry about maintaining your card/potion/relic descriptions to match any changes you make to your object's effect. For example, if you added a PMove_StackPower effect to a potion and had it apply Vulnerable to a single enemy, your potion would automatically have the description "Apply X Vulnerable" without you having to mess with its card strings.
- This will also handle translations automatically, so the potion description will not have to be updated by your translators either
- PSkills also serve as metadata for the effects they describe. This enables functionality that would be difficult or impossible to code for vanilla STS objects without hardcoding, such as altering effects, negating effects, and copying effects from one object to another.
- PSkills can be converted into JSON objects and vice versa, allowing you to save them via CustomSavables

## Setting up your Object to use PSkills

Any object (e.g. card, relic) that relies on PSkills to determine its effects needs to implement the PointerProvider interface. This interface allows skills to refer back to their owner to update their values, and also provides some convenient methods to manage an object's skills. All PointerProviders need to implement the following methods:

Name | Return Type | Description
--- | --- | ---
`getSkills` | Skills | The Skills object that contains all of the owner's PSkills
`getName` | String | A user-facing moniker for the object. This will usually correspond to the objects "name" field (e.g. name on AbstractCard)
`getID` | String | A system-facing identifier for the object. This will usually correspond to the objects "id" field (e.g. cardID on AbstractCard)

## Adding PSkills to your Object

To add a PSkill to your object, use the addUseMove from the PointerProvider interface. The following command will add an effect to your object that makes you draw a card when used:
```
addUseMove(PMove.draw(1));
```

You may also chain together multiple PSkills together to have them executed in tandem. The following command will add an effect to your object that makes you draw a card when the object is exhausted:
```
addUseMove(PCond.onExhaust(), PMove.draw(1));
```

## Structure of a PSkill

PSkills contain many fields that allow one to customize them to their liking. Below is a listing of some important fields on this class:

Name | Type | Description
--- | --- | ---
amount | int | A numerical value used to determine the magnitude of the PSkill's effect
childEffect | PSkill<?> | Another PSkill that is chained to this PSkill. It is normally executed after the parent PSkill is done executing
data | PSkillData<T> | Metadata on this PSkill, including its ID, class, and available fields
extra | int | Another numerical value used to determine the magnitude of the PSkill's effect
fields | T | Additional information that this PSkill uses to determine its effects. The exact contents are determined by its data field
parent | PSkill<?> | Another PSkill that this PSkill is chained to (i.e. the reverse of childEffect)
source | PointerProvider | An entity that calls this PSkill. Among other things, this is used to determine base skill amounts and check for valid targets

PSkills can be broadly categorized into five main categories:

Name | Description
--- | ---
PMove | A granular game action (e.g. drawing cards)
PMod | A modifier that modifies the amounts of its children PSkills based on some game state
PCond | A gatekeeper that only allows its children to execute if some condition is met
PDelay | A gatekeeper that delays the execution of its children by some amount of turns
PPrimary | A special PSkill that determines when and where it is allowed to be placed

## Adding a new PSkill

To register your PSkill with Fabricate to have it available for cards to use, your PSkill class must meet a few requirements:
- Your class must be annotated with `@VisibleSkill`. You may optionally provide the String field `data`, which will default to "DATA" if omitted.
- It must have a static PSkillData field whose name matches the value of the `data` field in the `@VisibleSkill` annotation and whose generic parameter type T matches that of your PSkill class (i.e. type T)
- It must have an empty constructor. You should be passing in your class's static PSkillData field into a super call here.
- It must have a constructor that takes in a single PSkillSaveData argument, or your PSkill will not be able to be deserialized

For examples on how a PSkill class is created, check out classes like this: https://github.com/SevenDayCandle/STS-CardEditor/blob/master/src/main/java/pinacolada/skills/skills/base/moves/PMove_Exhaust.java

# EditorCard

In order to make your card class be editable with the card creator, it must implement the EditorCard interface. This interface extends the PointerProvider interface, meaning that your class must supply a Skills object that determines its card effects. You are also required to implement the following fields:

Name | Return Type | Description
--- | --- | ---
`getPortraitImageTexture` | Texture | Fetches the texture to be used for your card's image
`hitCount` | int | The variable that determines how many times an attack hits
`hitCountBase` | int | The base amount of hitCount (i.e. what value is used a base to calculate the final hitCount)
`rightCount` | int | The variable that determines how many times a Block effect is executed
`rightCountBase` | int | The base amount of rightCount (i.e. what value is used a base to calculate the final rightCount)
`loadImage` | void | The process that the card uses to load an image from a file path

# PCLCard

PCLCard is a subclass of AbstractCard extending EditorCard that has built-in integration with the Fabricate framework. Custom cards that are created through the in-game card editor or loaded through a CustomCardFileProvider are built using this card class. Below is a listing of some important fields on this class:

Name | Type | Description
--- | --- | ---
auxiliaryData | PCLCardSaveData | Additional save data stored with this card, which may include modified stats and external information. Created by default for all PCLCards.
data | PCLCardData | Metadata about this card (e.g. base stats, rarity, type) that is shared amongst all copies of this card. All PCLCards are required to have this field.
skills | Skills | The skills object that determines this card's effects. Created by default for all PCLCards.
tooltips | ArrayList<EUITooltip> | A list of EUITooltips that are shown when hovering over this card.

**Implementation Notes:**
- PCLCard renders its tips through EUI via its `tooltips` field instead of using the base game tips array. As such, the `tips` array will be empty on PCLCards.
- When viewing a PCLCard in the single card view pop-up, an alternate version of this pop-up will be used that can properly render this card. Mods that make changes to the base single card view pop-up screen will be ignored for PCLCards
- PCLCard does not extend Basemod's CustomCard class due to differences in the way card rendering and resource loading is handled. If your cards require functionality provided by CustomCard, you will need to create a separate card class extending CustomCard that implements the EditorCard interface.

# EffekseerEFK

This class allows you to define an Effekseer resource that can be played with the EffekseerEffect game effect. Define an EffekseerEFK as follows:

```
EffekseerEFK MYEFFECT = new EffekseerEFK({path_to_effekseer_efk});
```

- path_to_effekseer_efk: The relative path in your mod jar that points to the EFK file to load. See https://github.com/SevenDayCandle/STS-EUI/wiki/Using-Effekseer-Animations for more information