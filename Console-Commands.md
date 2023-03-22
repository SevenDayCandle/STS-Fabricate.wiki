Fabricate adds the following Basemod console commands:

Command | Syntax | Description 
--- | --- | ---
effekseer| `effekseer {id}` | Play the EffekseerEFK effect with the ID `id`. See https://github.com/SevenDayCandle/STS-CardEditor/wiki/Framework-API#effekseerefk for more information
exportcsv | `exportcsv {card_color}` | Export a CSV containing information on all cards with the color `card_color` to "exported.csv" in your game directory
obtain | `obtain {data} {count} {upgrade_count} {form}` | Add `count` copies of the card denoted by the specified data to your hand. They have the form `form` and are upgraded `upgrade_count` times.
obtaincustom | `obtaincustom {id} {count} {upgrade_count} {form}` | Add `count` copies of the custom card with the card ID `id` to your hand. They have the form `form` and are upgraded `upgrade_count` times.
obtaindeck | `obtaindeck {id} {count} {upgrade_count} {form}` | Identical to obtain except the cards are added to your deck
obtaindeckcustom | `obtaindeckcustom {id} {count} {upgrade_count} {form}` | Identical to obtaincustom except the cards are added to your deck
reloadcustoms | `reloadcustoms` | Reload all custom cards in your custom card directory (identical to the "Reload Cards" command from the Customize menu)
unlockall | `unlockall` | Unlock all cards available in the card library