"Affinity" describes a creature's attitude towards a player. It is used to allow some mobs to [run](#flee) from, [attack](#hostile), [not attack](#passive), or be [tameable](#tame) by the player. Creatures can have more than one type of affinity, such as `passive + tame` or `hostile + flee`. This is accomplished using a custom Capability and applying it to (almost) all creatures. 

## Passive
Mobs with this affinity will not attack the player unless provoked. This includes creatures that are normally hostile such as zombies and other monsters.

## Hostile
Mobs with this affinity will attack the player on sight. This includes creatures that are normally passive/neutral such as cows, iron golems, and other creatures.

## Flee
Mobs with this affinity will avoid the player within 8 blocks. This does not work reliably for flying or swimming creatures. Hostile mobs with this affinity will stop avoiding the player when hurt.

## Tame
Mobs with this affinity can be tamed by the player. Currently, the only way to allow a mob to be tamed is by defining a custom [perk](https://github.com/skyjay1/RPG-Gods/wiki/Perks) with the "affinity" [perk action](https://github.com/skyjay1/RPG-Gods/wiki/Perks#perk-action). Some mobs, such as slimes, cannot use this affinity.
When a mob is tamed by a player, it will:
* Have a custom name and not despawn. 
* Follow the player and teleport as necessary, except when sitting.
* Sit or stand when the owner right-clicks on the mob.

Creatures with custom sitting animations can be defined in the [config](https://github.com/skyjay1/RPG-Gods/wiki/Favor#config-file).

## Data
In a JSON file, affinity is defined by the following:
* `type` (string): one of the following: `"passive"`, `"hostile"`, `"flee"`, or `"tame"`
* `entity` (ID): the ID of the creature (such as `"minecraft:pig"`)

### Example
This affinity, when used in a perk, will cause cows to be hostile to the player
```
"affinity": {
    "type": "hostile",
    "entity": "minecraft:cow"
}
```
