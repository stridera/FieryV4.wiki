# Thoughts
We want as much to be driven from the database as possible.  This means that the only things that need to be hardcoded are effects that actually require code to handle.  

## Command Thoughts
It might be valuable to keep ALL COMMANDS (!!!) in the database.  Commands should look like the spell above.


## Hardcoded Affects
This is a list of all the items that I feel are REQUIRED to be hardcoded.  If possible to move to the database, I'm in favor of that.

### move
- Args: Direction (Cardinal, In, Out, Up, Down, Other)
- Action: Moves the character in the direction matching a direction in the room.
- Effect: If direction exists in the room, is not blocked (door closed), and doesn't require an effect (fly/swim) then move the player.

### modify_(zone, room, exit, mobile, object)
- Args: (Room, World, Object, Exit), modification, force
- Action: Attempt to modify a flag on whatever it is enacted upon.
- Effect: Can be used to modify a flag.  For example, modify_exit will let you unlock/lock/open an exit.  Verifies the user has the ability (key, flag, etc) to modify the exit unless force=true. 

### 

### 
- Args: 
- Action:
- Effect:




## Examples

### Movement
Name: north n -- We should put all aliases/abbreviations here.  It can help create the hierarchy for the disambiguation of commands.
- Level: 0 -- (IMM/GOD/IMPL/etc)
- Stance: alert -- Must be alert (Dead, Mortally Wounded, Incapacitated, Stunned, Sleeping, Resting, Alert, Fighting
- Position: Standing -- Minimum stance.  You have to be standing at least to move. (Prone, Sitting, Kneeling, Standing, Flying)
- Function: Move  -- A compiled list of hardcoded functions that we're able to call.
- Argument: North -- The arguments to send to the function
- Script: None -- This command doesn't have an extra script attached
- LUA: None -- Random script affects that only affect this command and don't link to an external script.

## Skill/Spell
For example, The spell flood should be stored in the database.  The spell effect <DAMAGE> will be hardcoded.  The arbitrary effects of sweeping all items out of the room should be a script attached to the spell.  So in the web editor, it would look like the following:

Name: Flood
- Affects:
  - Damage: 200 * SpellCircle / SkillLevel
- Scripts:
```lua
for item in room.items: 
  if item.weight < 10 && item.flags.include('TAKE') then 
    room.message("{item.name} was washed away by the flood."}
    item.remove()
  done 
done
```



