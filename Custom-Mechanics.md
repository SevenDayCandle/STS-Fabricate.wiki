Fabricate includes several new mechanics for usage with your custom cards.

# Tags

Tags are card properties that determine what happens when that card is played or is moved between piles. A card's Tags are shown on the top-right corner of a card. Most tags are expended when they are activated. The following tags are available:

Tag | Description | Field
--- | --- | ---
Autoplay | This card automatically plays itself when drawn. Does not expend when activated |  `AutoplayField.autoplay` (from StsLib)
Delayed | When your deck is shuffled (or at the start of battle), this card is put at the bottom |  `DelayedField.value`
Ephemeral | Once drawn, Purges at the end of turn. | `EphemeralField.value`
Ethereal | Identical to base game Ethereal. Does not expend when activated | Base Game field
Exhaust | The card moves to your Exhaust pile after this tag is expended | `ExhaustiveField.ExhaustiveFields.exhaustive` (from StsLib)
Fleeting | This card Purges and is removed from your deck on use | `FleetingField.fleeting`
Fragile | This card Exhausts when in your hand while you play another card. Does not expend when activated | `FragileField.value`
Grave | Start each combat with this card in your discard pile | `GraveField.grave` (from StsLib)
Haste | When drawn, draw a card | `HasteField.value`
Innate | When your deck is shuffled (or at the start of battle), this card is put at the top | `InnateField.value`
Loyal | If the card would go to your discard pile, move it to your draw pile instead | `LoyalField.value`
Persist | Only discards after a certain number of uses each turn | `PersistFields.setBaseValue` method
Purge | Removed until end of combat | `PurgeField.value`
Recast | At the start of your next turn, play an Ephemeral copy of this card that does not Recast | `RecastField.value`
Retain | Not discarded at the end of your turn | `RetainField.value`
Unplayable | Cannot be played.  Does not expend when activated | `UnplayableField.value`

# Keywords

Fabricate introduces several new keywords for effects.