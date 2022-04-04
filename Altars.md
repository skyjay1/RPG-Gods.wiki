Altars are customizable, poseable statues that can be used to interact with a deity, or simply as decoration.
## Use
Use an altar item to place an altar (similar to an armor stand). Interact with the altar to open a GUI that has two tabs: Pose and Item. 

In the Pose tab, you can adjust XYZ rotations of each body part, alternate between male and female models, select thin or regular arms, choose to use a rotation preset, or reset the XYZ rotations for that body part.

![Pose tab](https://github.com/skyjay1/img/blob/master/rpggods/altar_gui1.png?raw=true)

In the Items tab, you can place items in the armor and hand inventory slots, place a block (usually a slab) in the block slot, and change the name of the altar. Entering a player name will cause the altar to use that player's skin, as long as they have a verified Minecraft account.

![Items tab](https://github.com/skyjay1/img/blob/master/rpggods/altar_gui2.png?raw=true)

## Data
To see and use an altar in-game, create a JSON folder at `data/[namespace]/deity/altar/[altar_name].json`. The JSON file can specify:
* `enabled` (boolean): not currently used. Optional. Defaults to true.
* `name` (string): the ID of the deity for this altar, or a custom name to apply to the altar when it is placed. Optional.
* `female` (boolean): true to use the female model. Optional. Defaults to false.
* `slim` (boolean): true to use the model with slim arms. Optional. Defaults to false.
* `icon` (ItemStack or Item ID): the item to display in the Favor GUI, if this altar is for a deity. Optional. Defaults to empty.
* `items` ([AltarItems](#altar-items)): the inventory contents and settings of the altar. Optional. Defaults to empty items.
* `material` (string): not currently used. Optional.
* `pose` ([AltarPose](#altar-pose)): the rotation settings of the altar model. Optional. Defaults to empty rotations.
* `pose_locked` (boolean): true to prevent the player from changing the altar pose. Optional. Defaults to false.

### Altar Items
Defines the inventory contents and settings of an altar. The JSON file can specify:
* The equipment slot (`head`, `chest`, `legs`, `feet`, `mainhand`, `offhand`, `block`)
* The Item Stack (or Item ID) of the slot contents
  * The block slot can only accept a Block ID
* `armor_locked` (boolean): True if the armor cannot be changed after the altar is placed (and will not be dropped when it is removed). Optional. Defaults to false.
* `hands_locked` (boolean): True if the mainhand and offhand items cannot be changed after the altar is placed (and will not be dropped when it is removed). Optional. Defaults to false.
* `block_locked` (boolean): True if the block cannot be changed after the altar is placed (and will not be dropped when it is removed). Optional. Defaults to false.

#### Example
This pose defines hand, armor, and block items for the altar. None of these will drop when the altar is removed. Item slots that are not defined (such as chest, legs, feet) will default to empty.
```
"items": {
  "mainhand": "minecraft:trident",
  "offhand": {
    "id": "minecraft:nautilus_shell",
	"Count": 1
  },
  "head": {
    "id": "minecraft:turtle_helmet",
	"Count": 1
  },
  "block": "minecraft:prismarine_brick_slab",
  "armor_locked": true,
  "hands_locked": true,
  "block_locked": true
}
```

### Altar Pose
Defines the XYZ rotations for each model part. The JSON file can specify:
* The model part (`head`, `body`, `left_arm`, `right_arm`, `left_leg`, `right_leg`, `offset`)
* The x, y, and z rotations of that model part _in radians_. Use a ["Degrees to Radians" converter](https://www.rapidtables.com/convert/number/degrees-to-radians.html) to calculate rotations. Defaults to `x=0,y=0,z=0`

#### Example
This pose defines head, left arm, and right arm angles. Body parts or rotations that are not defined will default to zeroes. 
```
"pose": {
  "head": {
    "x": 0.087266
  },
  "left_arm": {
    "x": -1.012291,
    "y": 0.610865
  },
  "right_arm": {
    "x": -1.012291,
    "y": -0.610865,
    "z": 0
  }
}
```

## Example
This file at `data/greek/deity/hera.json` defines an altar to the deity with ID `greek:hera`
```
{
  "enabled": true,
  "name": "greek:hera",
  "female": true,
  "slim": true,
  "icon": {
    "id": "minecraft:golden_helmet",
    "Count": 1
  },
  "items": {
    "mainhand": "minecraft:iron_sword",
    "offhand": "minecraft:shield",
    "block": "minecraft:quartz_slab",
    "armor_locked": false,
    "hands_locked": true,
    "block_locked": true
  },
  "pose": {
    "head": {
      "x": 0.174533
    },
    "left_arm": {
      "x": -1.012291,
      "y": 0.610865
    },
    "right_arm": {
      "x": -1.012291,
      "y": -0.610865
    },
    "left_leg": {},
    "right_leg": {}
  },
  "pose_locked": false
}
```

## Recipe
To create a crafting recipe for an altar, use the crafting recipe type `"rpggods:altar_shaped"` or `"rpggods:altar_shapeless"`. Ensure the result item is `"rpggods:altar"`. Then, add an additional tag for `"altar": "datapack:altar_name"` that will determine which altar properties are used when the item is placed.

### Example
This recipe will create an altar that references `data/rpggods/deity/altar/steve.json`. This example recipe is _shaped_ and follows the normal [crafting recipe rules](https://minecraft.fandom.com/wiki/Recipe#JSON_format).
```
{
  "type": "rpggods:altar_shaped",
  "pattern": [
    "O",
    "O",
    "#"
  ],
  "key": {
    "#": { "item": "minecraft:stone_slab" },
    "O": { "item": "minecraft:stone" }
  },
  "result": {
    "item": "rpggods:altar",
    "count": 1
  },
  "altar": "rpggods:steve"
}
```

## Item
The altar item uses NBT data to determine which texture to use. The command to give yourself a specific altar is as follows:

`/give @p rpggods:altar 1 {altar:"namespace:deity_name"}`

`"namespace:deity_name"` is the deity ID, such as `"greek:athena"`, or the altar ID, such as `"rpggods:steve"`

### Define the altar item texture
First, the altar "index" is calculated as a number between 0 and 1. Then the item model JSON file uses the index to select the correct item texture. 

The index represents the alphabetical ordering of the altar. For example, with 4 altars, the index can be `0.25`, `0.5`, `0.75` or `1.0` corresponding to the following altars (in alphabetical order)
* `abc:altar_a` = `0.25`
* `abc:altar_z` = `0.5`
* `xyz:altar_a` = `0.75`
* `xyz:bbbb` = `1.0`

See the Greek resource pack for an example.