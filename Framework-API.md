_This page is currently incomplete._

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

- Skills getSkills(): The Skills object that contains all of the owner's PSkills
- String getName(): A user-facing moniker for the object. This will usually correspond to the objects "name" field (e.g. name on AbstractCard)
- String getID(): A system-facing identifier for the object. This will usually correspond to the objects "id" field (e.g. cardID on AbstractCard)

## Adding PSkills to your Object

To add a PSkill to your object, use the addUseMove from the PointerProvider interface. The following command will add an effect to your object that makes you draw a card when used:
```
addUseMove(PMove.draw(1));
```

You may also chain together multiple PSkills together to have them executed in tandem. Detailed interactions between such chained Skills are explained later in this Wiki. The following command will add an effect to your object that makes you draw a card when the object is exhausted:
```
addUseMove(PCond.onExhaust(), PMove.draw(1));
```

## Types of PSkills

PSkills can be broadly categorized into five main categories:

Name | Description
--- | ---
PMove | 
PMod | 
PCond | 
PDelay | 
PPrimary | 