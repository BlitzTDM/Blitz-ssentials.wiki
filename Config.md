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
- Use %api% for Plugin's Spigot API and Dependancies (Admin Only)
- Use & for color codes!
- Use \n for Enter/Another Line

# NOTES:
- Remember the: Quotations ("<Mesaage>")
- The Order of Messages is: Default-Personal, then Admin-Personal (If they have the permission), and last, Global

# Join Message
Default Personal Message (Only users with the permission BlitzSsentials.join (default) can see this only, when they join)
 - default-personal:
   - enable-default-personal: true
   - default-personal-message: "&6%line%\n&b[&3BZSs&b] &aWelcome, &l%player%!\n&6%line%"
    
Admin Personal Message (Only users with the permision BlitzSsentials.adminjoin can see this only, when they join)
 - admin-personal:
   - enable-admin-personal: true
   - admin-personal-message: "&bWelcome Admin/Operator!\n&r%plugin% - %api%\n&6%line%"
    
Global Message (Everyone see's this when someone Joins)
 - global:
   - enable-global: true
   - global-message: "&aWelcome &l%player% &ato the Server Everyone!"

# Leave Message
- Leave Message (Everyone see's this when someone Leaves)
  - leave:
    - enable-leave-message: true
    - leave-message: "&eSay Goodbye to &l%player% &eEveryone!"