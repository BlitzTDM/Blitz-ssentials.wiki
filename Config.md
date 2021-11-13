BlitzSsentials Config!

# Launch Pad
- enable-launchpad
   - *true* or *false*
      - If true, then whenever someone steps on the chosen blocks, the get launched.
- top-block and bottom-block
   - The top-block would be a pressure plate or the block that the player is INSIDE of.
   - The bottom-block would be the block that the player STAND ON TOP of.
- sound-1 and sound-2
   - The first sound is when the player is FIRST LAUNCHED.
   - The second sound is after the launch-delay when LAUNCHED TO X-Z DIRECTION.
   - The sound volume and pitch are adjustable on both, to disable sound, set volume to 0.
- particle
   - The particle gets placed when the player is FIRST LAUNCHED.
   - The particle count is adjustable, to disable particle, set count to 0.

# MassSummon Command
- enable-max-amount:
   - *true* or *false*
      - If true, then you can't mass summon greater than or set amount.
- max-amount:
   - A number
      - The Number specifies the max amount you can summon for mass summon, only if enable-max-amount is true.

# Broadcasts/Countdown
- Countdown
   - end-message:
      - Set Message when Countdown ends
      - Can be Disabled
- Broadcasts
   - end-message:
      - Set Message when Broadcast Countdown ends
      - Can be Disabled
   - /BC
      - prefix:
           - Set prefix for when you send a broadcast
           - Can be Disabled
   - /Alert
      - prefix:
           - Set prefix for when you send a broadcast
           - Can be Disabled
      - sound:
           - Set a sound when you send a Alert
           - Set volume to 0 to disable

# Placeholders:
- Use %player% for Playername
- Use %line% for Line
- Use %plugin% for Plugin and Plugin Version (Admin Only)
- Use %api% for Plugin's Spigot API and Dependencies (Admin Only)
- Use & for color codes!
- Use \n for Enter/Another Line

# Notes:
- Remember the: Quotations ("<Mesaage>")
- The Order of Messages is: Default-Personal, then Admin-Personal (If they have the permission), and last, Global

# Join Config
Join Sound (When people join, this sound will play!)
- join-sound:
   - *true* or *false*
   - Default Sound is: "ENTITY_PLAYER_LEVELUP"
   - Default Volume is: 10
   - Default Pitch is: 0

Default Personal Message (Only users with the permission BlitzSsentials.join (default) can see this only, when they join)
- enable-default-personal:
   - *true* or *false*
      - If true, when someone joins, they get a message only sent to them
- default-personal-message:
   - Default is: "&6%line%\n&b[&3BZSs&b] &aWelcome, &l%player%!\n&6%line%"

Admin Personal Message (Only users with the permission BlitzSsentials.adminjoin can see this only when they join)
- enable-admin-personal:
   - *true* or *false*
      - If true, when someone with BlitzSsentials.admin-join joins, they get a message only sent to them
- admin-personal-message: 
   - Default is: "&bWelcome Admin/Operator!\n&r%plugin% - %api%\n&6%line%"

Global Message (Everyone sees this when someone Joins)
- enable-global:
   - *true* or *false*
      - If true, when someone joins, everyone sees this message.
- global-message: 
   - Default is: "&aWelcome &l%player% &ato the Server Everyone!"
# Leave Config
Leave Message (Everyone sees this when someone Leaves)
- enable-leave-message:
   - *true* or *false*
      - If true, when someone leaves, everyone sees this message.
- leave-message: 
   - Default is: "&eSay Goodbye to &l%player% &eEveryone!"

# DEFAULT CONFIG:
```
# BlitzSsentials Config!

# -----------------------------------------------------------
# MAIN/GENERAL CONFIG

launchpad:
  enable-launchpad: false
# Make sure that the block is valid (Use block item ID or /give to find/get your block)
  top-block: "heavy_weighted_pressure_plate"
  bottom-block: "redstone_block"
# Play Sounds to make the Launchpad feel more Dynamic
# Make sure that the sound is valid! (use /playsound to test and/or find sounds)
  sound-1:
    sound: "block.piston.extend"
    volume: 2
    pitch: 1
  sound-2:
    sound: "block.piston.contract"
    volume: 2
    pitch: 1
# Set Particle for Visuals
# Make sure that the particle is valid! (use /particle to test and/find particles)
  particle:
    particle: "cloud"
    count: 20
# Set Launch Power (XZ is direction, foward, backwards, left, right, and Y is height, Up)
  Y-launch: 1
  launch-delay: 5
  XZ-launch: 2

# -----------------------------------------------------------
# END OF MAIN/GENERAL CONFIG
# -----------------------------------------------------------
# COMMANDS CONFIG

mass-summon:
  enable-max-amount: false
  max-amount: 100

# -----------------------------------------------------------
# END OF COMMANDS CONFIG
# -----------------------------------------------------------
# JOIN/LEAVE CONFIG

# When someone joins, they hear a sound!
# Make sure that the sound is valid! (use /playsound to test and/or find sounds)
join-sound:
  enable-join-sound: true
  sound: "entity.player.levelup"
  volume: 2
  pitch: 0
  
# PLACEHOLDERS:
# Use %player% for Playername
# Use %line% for Line
# Use %plugin% for Plugin and Plugin Version (Admin Only)
# Use %api% for Plugin's Spigot API and Dependencies (Admin Only)
# Use & for color codes!
# Use \n for Enter/Another Line

# NOTES:
# Remember the: Quotations ("<Mesaage>")
# The Order of Messages is: Default-Personal, then Admin-Personal (If they have the permission), and last, Global
    
join-message:
# Default Personal Message (Only users with the permission BlitzSsentials.join (default) can see this only, when they join)
  default-personal:
    enable-default-personal: true
    default-personal-message: "&6%line%\n&b[&3BZSs&b] &aWelcome, &l%player%!\n&6%line%"
    
# Admin Personal Message (Only users with the permission BlitzSsentials.adminjoin can see this only, when they join)
  admin-personal:
    enable-admin-personal: true
    admin-personal-message: "&bWelcome Admin/Operator!\n&r%plugin% - %api%\n&6%line%"
    
# Global Message (Everyone sees this when someone Joins)
  global:
    enable-global: true
    global-message: "&aWelcome &l%player% &ato the Server Everyone!"

leave-message: 
# Leave Message (Everyone sees this when someone Leaves)
  leave:
    enable-leave-message: true
    leave-message: "&eSay Goodbye to &l%player% &eEveryone!"
    
# -----------------------------------------------------------
# END OF JOIN/LEAVE CONFIG
# -----------------------------------------------------------
# More to be added!

# -----------------------------------------------------------
# End of the line... Literally
```