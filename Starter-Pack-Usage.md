You have the starter pack, now what? You should return a CharacterDecision object for each turn.

## Java Usage
```Java
return new CharacterDecision(DecisionType decision, Position actionPosition)
return new CharacterDecision(DecisionType decision, int actionIndex)
```

## Python Usage
```Python
decision = CharacterDecision(decision_type="NONE", action_position=None, action_index=-1)
return decision

```

## Decision Types

### Put on equipment
decisionType = `EQUIP`

actionPosition = N/A

actionIndex = the inventory index of the item you want to equip

This will do nothing if you don't have an item at that index

### Drop
decisionType = `DROP`

actionPosition = N/A

actionIndex = the inventory index of the item you want to drop

This will do nothing if you don't have an item at that index

### Pick Up
decisionType = `PICKUP`

actionPosition = N/A

actionIndex = the index of the item you want to pick from the list of items on your current Tile

This will do nothing if that index does not exist in the list or the Tile doesn't have any items.

### Attack
decisionType = `ATTACK`

actionPosition = the Position you want to attack

actionIndex = N/A

This will do nothing if actionPosition is not within your Weapon range.

### Move
decisionType = `MOVE`

actionPosition = the Position you want to move to

actionIndex = N/A

This will do nothing if the actionPosition is out of your speed range.

### Travel
decisionType = `PORTAL`

actionPosition = N/A

actionIndex = -1 for home board, else index of specific portal from the portals list on the PVP board

This will do nothing if the current Tile you are on does not have TileType.PORTAL
