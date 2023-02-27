## Commands
There main command is: **/alonsogg**\
\
**Aliases available are:**\
/agg

**\<>** = **Required arguments**.\
**\[ ]** = **Optional arguments**.

## Sub commands
### /alonsogg settimer \<player> \<time-in-ticks> [type=default] [removetype=DEFAULT] [output=true] [notify=false]
**Description:** Start the "timer" for the player with specific time in ticks, type and remove type.\
💠type = This is the Reward type that will be given. Read 'Options.GG.Type' for more information. By default it uses "default" type.\
💠removetype = This is the remove type after added to pending gg list. Available types: DEFAULT, WORLD_CHANGE. By default DEFAULT.\
💠output = Should success message be sent to console/player using the command? By default enabled.\
💠notify = Should 'Notification' commands be run so player know he can type 'gg'? By default disabled.\
**Permission:** alonsogg.admin

### /alonsogg stoptimer \<player> [output=true]
**Description:** Stops player from being rewarded the next time he types 'gg'.\
💠output = Should success message be sent to console/player using the command? By default enabled.\
**Permission:** alonsogg.admin.

### /alonsolevels clearall
**Description:** Stop all players from being rewarded the next time they type 'gg'.\
**Permission:** alonsogg.admin.

### /alonsolevels toggleautogg \<player> [output=true] [notify=true]
💠output = Should success message be sent to console/player using the command? By default enabled.\
💠notify = Should 'Notification' commands be run so player know he can type 'gg'? By default disabled.\
**Description:** Toggle autogg for player.\
**Permission:** alonsogg.admin.

### /alonsogg reload
**Description:** Reload messages and some checks. **(Restart recommended)**\
**Permission:** alonsogg.admin