"Deities" are the core concept of RPG Gods. A deity can accept offerings and sacrifices, bless or curse players, and more.

## Data
Each deity is defined as a JSON file located at `data/[namespace]/deity/deity/[deity_name].json`. 

The JSON file can specify:
* `name` (Deity ID): the ID of the deity. Required.
* `enabled` (boolean): when `false`, the deity will not grant perks or change favor. Defaults to `true`
* `unlocked` (boolean): `true` if the deity is unlocked when the player begins the game. Optional. Defaults to `true`
* `icon` (Item Stack or Item ID): the item to display in the Favor GUI. Optional. Defaults to empty.
* `minlevel` (number): the minimum favor level for the deity. Optional. Defaults to -10
* `maxlevel` (number): the maximum favor level for the deity. Optional. Defaults to 10

## Example
This Deity is located at `data/greek/deity/deity/zeus.json` and declares a deity for `greek:zeus` who is unlocked by default and can have favor levels from -10 to 10.
```
{
  "name": "greek:zeus",
  "unlocked": true,
  "icon": {
    "id": "minecraft:diamond_helmet",
    "Count": 1
  }
  "minlevel": -10,
  "maxlevel": 10
}
```