"Perks" are favor events that can be caused by a wide variety of actions and can affect the player in many different ways.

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
`deity` (Deity ID): The namespaced deity ID, such as `"greek:athena"`.
`minlevel` (number): The minimum favor level. Can be negative.
`maxlevel` (number): The maximum favor level. Can be negative.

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

`type` can be one of the following:
* `patron`: matches when the player has a patron deity
  * `data`: the Deity ID
* `biome`: matches the biome or biome tag at the player's location
  * `data`: either the biome type (such as `"WATER"` or `"PLAINS"`) or the biome ID (such as `"minecraft:birch_forest"`)
* `day`: matches when it is daytime (`data` is not required)
* `night`: matches when it is nighttime (`data` is not required)
* `random_tick`: matches when the player's favor updates (every 2-5 seconds by default). Does not require `data`.
* `mainhand_item`: matches the item in the player's main hand
  * `data`: the Item ID
* `structure`: matches when the player is inside a structure
  * `data`: the structure ID
* `dimension`: matches when the player is in a specific dimension
  * `data`: the dimension ID
* `effect_start`: matches when the player gains a potion effect
  * `data`: the potion effect ID
* `entity_hurt_player`: matches when the player is hurt
  * `data`: the ID of the creature that hurt the player
* `entity_killed_player`: matches when the player is killed
  * `data`: the ID of the creature that killed the player
* `player_hurt_entity`: matches when the player hurts a creature
  * `data`: the ID of the creature that is hurt
* `player_killed_entity`: matches when the player kills a creature
  * `data`: the ID of the creature that is killed
* `player_interact_entity`: matches when the player right-clicks a creature
  * `data`: the ID of the creature that is clicked
* `player_ride_entity`: matches when the player is riding an entity. Best if used along with `random_tick`
  * `data`: the ID of the vehicle entity (boat, horse, etc.)
* `enter_combat`: matches when the player begins a fight (`data` is not required)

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

#### Example

## Example
