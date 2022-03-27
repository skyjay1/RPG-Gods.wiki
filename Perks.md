"Perks" are favor events that can be caused by a wide variety of actions and can affect the player in many different ways.

## Data

### Perk Icon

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

### Perk Action

## Example