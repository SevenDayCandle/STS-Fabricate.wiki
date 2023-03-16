_This page is currently incomplete._

Fabricate includes several new mechanics for usage with your custom cards.

# Tags

Tags are card properties that determine what happens when that card is played or is moved between piles. A card's Tags are shown on the top-right corner of a card. Most tags are expended when they are activated. The following tags are available:

Tag | Description | Field | Expends?
--- | --- | --- | ---
Autoplay | This card automatically plays itself when drawn |  `AutoplayField.autoplay` (from StsLib) | No
Delayed | When your deck is shuffled (or at the start of battle), this card is put at the bottom |  `DelayedField.value` | Yes
Ephemeral | Once drawn, Purges at the end of turn or when played. Cannot be played multiple times by card effects | `EphemeralField.value` | No
Ethereal | Identical to base game Ethereal | `isEthereal` | No
Exhaust | The card moves to your Exhaust pile after this tag is expended. When this tag is set to 1, behaves identically to the base game Exhaust | `ExhaustiveField.ExhaustiveFields.exhaustive` (from StsLib) | Yes
Fleeting | This card Purges and is removed from your deck on use. Cannot be played multiple times by card effects | `FleetingField.fleeting` | No
Fragile | This card Exhausts when in your hand while you play another card | `FragileField.value` | No
Grave | Start each combat with this card in your discard pile | `GraveField.grave` (from StsLib) | No
Haste | When drawn, draw a card | `HasteField.value` | Yes
Innate | When your deck is shuffled (or at the start of battle), this card is put at the top. When this tag is set to 1, behaves identically to the base game Innate | `InnateField.value` | Yes
Loyal | If the card would go to your discard pile, move it to your draw pile instead | `LoyalField.value` | Yes
Persist | Only discards after a certain number of uses each turn | `PersistFields.setBaseValue` method | No
Purge | Once expended, this card is removed until end of combat | `PurgeField.value` | Yes
Recast | At the start of your next turn, play an Ephemeral copy of this card that does not Recast | `RecastField.value` | Yes
Retain | Not discarded at the end of your turn | `RetainField.value` | Yes
Unplayable | Cannot be played | `UnplayableField.value` | No

By default, tags will be displayed on the top-right corner of a card as a symbol. If you wish to have them in the card description instead, check the "Display Card Tags in Description" option in this mod's Settings menu.

# Keywords

Fabricate introduces several new keywords for effects.

Keyword | Description
--- | ---
Chance | Activates with a certain probability
Cycle | Discard cards, then draw that same amount (identical to the Animator's Cycle)
Limited | Can only be activated once per battle (identical to the Animator's Limited)
Reshuffle | Move cards to your draw pile
Scout | Draw cards, then put that many cards on the top of draw pile
Semi-Limited | Can only be activated once per turn (identical to the Animator's Semi-Limited)
Spread | Copy a power from a target to another target
Stabilize | Prevent a turn-based power from decreasing this turn
Starter | Activates if the card is the first card played this turn (identical to the Animator's Starter)

# Affinities

_This section is currently incomplete._

**NOTE:** This mechanic is only available for characters that support it.

Affinities are card variables that are designed to work differently depending on the character being played. Implementing your character's custom card interactions with Affinities means that their cards will still have "full" functionality when played with other characters that support Affinities.


# Augments

_This section is currently incomplete._

**NOTE:** This mechanic is only available for characters that support it. \n
**NOTE 2:** The current implementation of Augments will be overhauled in the near future.

Augments are item that can be slotted into cards to alter their stats and effects. These are stored in a separate menu accessed from a new top panel item visible on characters that support Augments. From this screen, you will be able to select Augments to slot into compatible cards. Augments can also be removed in the Single Card View popup screen for an individual card.