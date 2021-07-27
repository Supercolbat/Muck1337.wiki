# Functioning chat commands
### `/tp <username>`
Teleports you to a specified player. Non-case sensitive.

### `/item <item name> <amount>` (alias: `/i`)
Spawns an item into your inventory or drops it onto the floor if your inventory is full.

### `/powerup <powerup name> <amount>` (alias: `/pow`)
Grants you the specified amount of the powerup listed.

### `/dupe` (alias: `/d`)
Dupes all the items in your inventory (including armor) and drops them on the floor.

### `/sail` (alias: `/sl`)
Ignores the boat completion percentage and begins the boat sail event.

### `/hell`
**ACTIVATE EVERY BOSS, GUARDIAN, AND COMBAT SHRINE.**

**HELL HAS BEEN UNLEASHED.**

> Note: much funnier when you are playing with unsuspecting players and you have invincibility

### `/killmobs` (alias: `/mobs`)
Kills every mob in the map.


# Semi-Functioning chat commands
### `/pickup ([items, powerups])` (alias: `/pick`)

Picks up every item or powerup in the map. If none are chosen, it will default to pickup up everything.

> Issue: Items pick up even when you choose powerups. Not the other way around.
> Issue 2: The powerups stack in a pillar (from below the ground to above you) when the command is ran instead of all of them getting picked up by you.

### `/chests`
Opens every loot chest within the player's vicinity.

> Issue: As stated, only the chests around the player open (however the range is large). I assume that some of the chests don't open because they aren't loaded.

# Testing commands
### `/id`
Returns the ID of the item you are holding.

> Minor issue: Does not check when the item you are holding is null.

### `/test`
Best not use this command just in case.