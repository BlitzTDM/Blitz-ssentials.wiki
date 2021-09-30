BlitzSsentials Config!

# MassSummon Command
- enable-max-amount:
   - *true* or *false*
      - If true, then you can't mass summon greater than or set amount.
- max-amount:
   - A number
      - The Number specifies the max amount you can summon for mass summon, only if enable-max-amount is true.
# VARIABLES:
- Use %player% for Playername
- Use %line% for Line
- Use %plugin% for Plugin and Plugin Version (Admin Only)
- Use %api% for Plugin's Spigot API and Dependencies (Admin Only)
- Use & for color codes!
- Use \n for Enter/Another Line

# NOTES:
- Remember the: Quotations ("<Mesaage>")
- The Order of Messages is: Default-Personal, then Admin-Personal (If they have the permission), and last, Global

# Join Message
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
# Leave Message
Leave Message (Everyone sees this when someone Leaves)
- enable-leave-message:
   - *true* or *false*
      - If true, when someone leaves, everyone sees this message.
- leave-message: 
   - Default is: "&eSay Goodbye to &l%player% &eEveryone!"