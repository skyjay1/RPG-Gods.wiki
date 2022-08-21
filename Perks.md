"Perks" are favor events that can be caused by a wide variety of actions and can affect the player in many different ways. Click [here](https://github.com/skyjay1/RPG-Gods/wiki/Perks#example-3) for a full example.

## Data
Each perk is defined as a JSON file at `data/[namespace]/deity/perk/[deity_name]/[perk_name].json`. The `perk_name` is not important but must be unique to the deity.

The JSON file can specify:
* `icon` ([PerkIcon](#perk-icon)): Defines how the perk is displayed in the Favor GUI. Optional. Defaults to empty.
* `range` ([FavorRange](#favor-range)): Range of favor levels with a deity to unlock the perk. Defaults to empty.
* `condition` ([PerkCondition](#perk-condition)): One or more conditions for the perk to run. Defaults to empty.
* `action` ([PerkAction](#perk-action)): One or more actions to perform when the perk runs. Defaults to empty.
* `chance` (number): Percent chance that the perk will run when its conditions are met (from 0.0 to 1.0). Defaults to 1
* `cooldown` (number): Amount of time (in ticks) for the perk to "unlock" after being run. Defaults to 600.
* `cooldown_category` (string): Cooldown category. Every perk with the same category will be on cooldown at the same time. Defaults to the `PerkAction` `type`.

### Perk Icon
Defines how to display a perk in the Favor GUI.
* `item` (Item Stack or Item ID): The item to display on the perk icon. Defaults to empty.
* `color` (number): The decimal color of the outline around the perk icon. Use a [Hex to Dec calculator](https://www.rapidtables.com/convert/number/hex-to-decimal.html) to convert hexadecimal colors to decimal numbers. Optional. Defaults to white.
* `hidden` (boolean): Whether to hide the perk from the Favor GUI. Optional. Defaults to `false`.

### Favor Range
Defines a range of favor levels with a given deity. Used to determine if a player meets some favor criteria. The JSON must define:
* `deity` (Deity ID): The namespaced deity ID, such as `"greek:athena"`.
* `minlevel` (number): The minimum favor level. Can be negative.
* `maxlevel` (number): The maximum favor level. Can be negative.

If `minlevel` is greater than `maxlevel` then the two will automatically be swapped.

#### Example
This defines a range where the player must have favor level with `greek:aphrodite` between 7 and 10, inclusive.
```
"range": {
  "deity": "greek:aphrodite",
  "minlevel": 7,
  "maxlevel": 10
}
```

### Perk Condition
Matches some condition to determine if the perk can run.
* `type` (string): The type of condition
* `data` (string): Some data to be used when evaluating the condition

Here are the possible values for `type` and the other tags that are required for each one:
* `"patron"`: matches when the player has a patron deity
  * `data`: the Deity ID
* `"biome"`: matches the biome or biome tag at the player's location
  * `data`: either the biome type (such as `"WATER"` or `"PLAINS"`) or the biome ID (such as `"minecraft:birch_forest"`)
* `"day"`: matches when it is daytime (`data` is not required)
* `"night"`: matches when it is nighttime (`data` is not required)
* `"random_tick"`: matches when the player's favor updates (every 2-5 seconds by default). Does not require `data`.
* `"mainhand_item"`: matches the item in the player's main hand
  * `data`: the Item ID (such as `"minecraft:bamboo"`) or item tag prefixed by `"#"` (such as `"#forge:crops"`)
* `"structure"`: matches when the player is inside a structure
  * `data`: the structure ID
* `"dimension"`: matches when the player is in a specific dimension
  * `data`: the dimension ID
* `"effect_start"`: matches when the player gains a potion effect
  * `data`: the potion effect ID
* `"entity_hurt_player"`: matches when the player is hurt
  * `data`: the ID of the creature that hurt the player
* `"entity_killed_player"`: matches when the player is killed
  * `data`: the ID of the creature that killed the player
* `"player_hurt_entity"`: matches when the player hurts a creature
  * `data`: the ID of the creature that is hurt
* `"player_killed_entity"`: matches when the player kills a creature
  * `data`: the ID of the creature that is killed
* `"player_interact_entity"`: matches when the player right-clicks a creature
  * `data`: the ID of the creature that is clicked
* `"player_interact_block"`: matches when the player right-clicks a block
  * `data`: the ID of the block (such as `"minecraft:farmland"`) or block tag prefixed by `"#"` (such as `"forge:ores"`)
* `"player_ride_entity"`: matches when the player is riding an entity. Best if used along with `random_tick`
  * `data`: the ID of the vehicle entity (boat, horse, etc.)
* `"player_crouching"`: matches when the player is crouching (`data` is not required)
* `"enter_combat"`: matches when the player begins a fight (`data` is not required)
* `"near_altar"`: matches when the player is within 8 blocks of an altar.
  * `data`: the namespaced ID of the altar
* `"level_up"`: matches when the player favor level increases
  * `data`: the namespaced ID of the deity
* `"level_down"`: matches when the player favor level decreases
  * `data`: the namespaced ID of the deity

#### Example
This condition will match when a player is hurt by a wolf AND it is night time.
```
"condition": [
    {
        "type": "entity_hurt_player",
        "data": "minecraft:wolf"
    },
    {
        "type": "night"
    }
]
```

### Perk Action
Defines an action to perform when the perk runs. The JSON file can specify:
* `type` (string): the type of action. Required.
* `data` (string): some data for the action. Optional.
* `id` (namespace:id): some ID for the action. Optional.
* `tag` ([NBT Tag](https://minecraft-archive.fandom.com/wiki/NBT_Tags)): some NBT tag for the action. Optional.
* `item` (Item Stack): some Item Stack for the action. Optional.
* `favor` (number): some favor amount for the action. Optional.
* `multiplier` (number): some multiplier for the action. Optional.
* `affinity` ([Affinity](https://github.com/skyjay1/RPG-Gods/wiki/Affinity#data)): some affinity for the action. Optional. 
* `patron` ([Patron](#patron)): some patron data for the action. Optional.
* `hidden` (boolean): whether to show this perk action in the Favor GUI (when the perk is not hidden). Optional.

Use different tags depending on the `type`. `type` can be one of the following:
* `"function"`: a function to run
  * Requires `id` to be an MC Function ID
* `"potion"`: a potion effect to give the player
  * Requires `tag` to be a Potion NBT tag
* `"summon"`: an entity to summon near the player
  * Requires `tag` to be an entity NBT tag
  * Optional: use `multiplier` to define the maximum distance from the player to summon the entity
* `"item"`: an item to give the player
  * Requires `item` to be an Item Stack tag
* `"favor"`: an amount of favor to give the player
  * Requires `favor` to be the number of favor points to add or remove
  * Requires `id` which is the deity ID
* `"affinity"`: a creature affinity to activate
  * Requires `affinity` to be an [Affinity](https://github.com/skyjay1/RPG-Gods/wiki/Affinity#data) tag
  * **Perk Conditions are ignored except when using the `tame` affinity**
* `"arrow_damage"`: an amount of damage to multiply when the player shoots an arrow
  * Requires `multiplier` to be the damage multiplier (where `0` means no damage, `1.5` means 150% damage, etc.)
* `"arrow_effect"`: a tipped arrow effect to give when the player shoots an arrow
  * Requires `potion` to be a Potion tag
* `"arrow_count"`: a number of "bonus" arrows to shoot when the player shoots an arrow
  * Requires `multiplier` which is the number of arrows to add. Must be positive.
* `"offspring"`: an amount of offspring to add (or remove) when the player breeds baby animals
  * Requires `multiplier` which is the number of offspring to add _or remove_. If `multiplier` is `-1` then no baby offspring will be born
* `"crop_growth"`: grows or reverses crops near the player (within 5 blocks)
  * Requires `multiplier` which is the number of growth stages to add _or remove_.
* `"crop_harvest"`: adds or removes item drops when the player harvests a crop
  * Requires `multiplier` which is the number of item drops to add _or remove_.
* `"damage"`: used with `entity_hurt_player` and `player_hurt_entity` conditions to multiply damage
  * Requires `multiplier` which is the amount to multiply damage dealt/received
* `"durability"`: adds or removes item durability
  * Requires `multiplier` which is the percentage of durability to add or remove
  * Requires `data` which is the item slot (`"mainhand"`, `"offhand"`, `"head"`, `"chest"`, `"legs"`, or `"feet"`)
* `"autosmelt"`: allows the player to automatically smelt blocks that they mine (except when using a Silk Touch tool)
  * No other tags are required.
* `"unsmelt"`: causes ore blocks to drop cobblestone when the player attempts to mine.
  * No other tags are required.
* `"special_price"`: adds or removes discount prices with villagers
  * Requires `multiplier` which is the amount to increase or decrease prices for villager trades
* `"patron"`: causes the player to declare or lose a patron deity
  * Requires `patron` to be a [Patron](#patron) tag
* `"unlock"`: causes the player to unlock a deity
  * Requires `id` which is the ID of the deity to unlock
* `"xp"`: adds or removes experience when the player picks up an XP orb
  * Requires `multiplier` which is the amount to multiply XP (where `0` means no XP, `1.5` means 150% XP, etc.)
* `"add_decay"`: adds or removes favor decay for a deity
  * Requires `multiplier` which is the amount of favor decay to add or remove
  * Requires `id` which is the deity ID

#### Patron
Contains information about the result of declaring a patron.
* `"deity"`: the namespaced deity ID of the patron. Required.
* `"penalty"`: the amount of favor to remove from the previous patron, if any. Optional. Defaults to 0.
* `"decay"`: the amount to change favor decay chance for the new patron. This is reset to the value in the config when the patron changes. Optional. Defaults to 0.
* `"perk_chance"`: the amount to add to the probability of perks given by the deity. This is reset to the base perk chance when the patron changes. Optional. Defaults to 0.

##### Patron Example
```
"action": [
  {
    "type": "patron",
    "patron": {
      "deity": "greek:zeus",
      "penalty": -1000,
      "decay": -0.5,
      "perk_chance": 0.15
    }
  }
]
```

#### Example
This Perk Action will give the player Poison I for 220 ticks (11 seconds)
```
"action": [
    {
        "type": "potion",
        "tag": {
            "id": "minecraft:poison",
            "Amplifier": 0,
            "Duration": 220
        }
    }
]
``` 
This perk action will give the player a diamond and summon a powered creeper within 4 blocks.
```
"action": [
    {
        "type": "item",
        "item": {
            "id": "minecraft:diamond",
            "Count": 1
        }
    },
    {
        "type": "summon",
        "tag": {
            "id": "minecraft:creeper",
            "powered": true,
            "CustomName": "\"Wrath of Zeus\""
        },
        "multiplier": 4
    }
]
```
## Example
This perk has a 1.5% chance each favor update (about every 2-5 seconds) to give the player the Invisibility potion effect while they are in the Nether. The player must have favor with `greek:hades` between level 5 and level 10. After the perk runs, it will be 8900 ticks (about 7 minutes) before it can run again.
```
{
    "icon": {
        "item": "minecraft:spider_eye",
        "color": 14277081
    },
    "range": {
        "deity": "greek:hades",
        "minlevel": 5,
        "maxlevel": 10
    },
    "condition": [
        {
            "type": "random_tick"
        },
        {
            "type": "dimension",
            "data": "minecraft:the_nether"
        }
    ],
    "action": [
        {
            "type": "potion",
            "tag": {
                "Potion": "minecraft:invisibility",
                "Amplifier": 0,
                "Duration": 1600
            }
        }
    ],
    "cooldown": 8900,
    "cooldown_category": "hades:potion",
    "chance": 0.015
}
```

This perk has a 100% chance of reducing a villager trade and has no cooldown. It will run when the player has favor with `greek:hermes` between level 2 and level 4
```
{
    "icon": {
        "item": "minecraft:emerald",
        "color": 4128580
    },
    "range": {
        "deity": "greek:hermes",
        "minlevel": 2,
        "maxlevel": 4
    },
    "action": {
        "type": "special_price",
        "multiplier": -2
    },
    "cooldown_category": "special_price_down",
    "cooldown": 0
}
```

The perk has a 6.4% chance of running when these conditions are met:
* The player has favor with `greek:poseidon` between level 4 and level 10
* _and_ player is riding a horse
* _and_ during a random update

The perk will summon a splash potion of swiftness at the player's position.
```
{
    "icon": {
        "item": "minecraft:saddle",
        "color": 65535
    },
    "range": {
        "deity": "greek:poseidon",
        "minlevel": 4,
        "maxlevel": 10
    },
    "condition": [
        {
            "type": "random_tick"
        },
        {
            "type": "player_ride_entity",
            "data": "minecraft:horse"
        }
    ],
    "action": [
        {
            "type": "summon",
            "tag": {
                "id": "minecraft:potion",
                "Item": {
                    "id": "minecraft:splash_potion",
                    "Count": 1,
                    "tag": {
                        "Potion": "minecraft:swiftness"
                    }
                }
            },
            "multiplier": 0
        }
    ],
    "chance": 0.064,
    "cooldown_category": "riding_horse",
    "cooldown": 8000
}
```