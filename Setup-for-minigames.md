# Setup for minigames
If the minigame you want is not listed in [**supported plugins**](https://github.com/AlonsoAliaga/AlonsoGG/wiki/Supported-plugins) you can still,\
use the plugin ONLY IF the plugin you want run commands as console when game ends.\
\
If you are sure your minigame/plugin can run console commands **FOR EACH PLAYER** follow steps below:
## Using commands in minigames
### 1) Identify the player placeholder
Most plugins that run commands on game end use placeholders like:
* %name%
* %player%
* {PLAYER}
* {player}
* [PLAYER]
* [player]

This depends **ONLY ON** the plugin that run the commands. :warning: **NOT AlonsoGG** :warning:\
\
If you don't know which is used by the plugin, check examples of the config of that plugin.\
If you are STILL not sure which one, ask in the support server of **THAT** plugin.

### 2) Identify the command section
The following is an example of a random plugin that allows console commands:
```yaml
Commands:                //This is JUST an example of the section.
- "eco give %name% 100"  //This is JUST an example of the plugin adding coins.
```

### 3) Using our commands
To allow players to get rewards for GG, we will use `settimer` subcommand. ([Info here](https://github.com/AlonsoAliaga/AlonsoGG/wiki/Commands#alonsogg-settimer-player-time-in-ticks-typedefault-removetypedefault-outputtrue-notifyfalse))\
`/alonsogg settimer <player> <time-in-ticks> [type=default] [removetype=DEFAULT] [output=true] [notify=false]`\
* **\<player>** is the name of the player (we will use the player placeholder from Step 1).\
* **\<time-in-ticks>** is the time in ticks the player has to type GG.\
* **[type=default]** is the identifier of the reward type from config `Options.GG.Types`. ("default" is used if not specified)\
* **[removetype=DEFAULT]** is the remove type. This is used to remove the player automatically. Available: DEFAULT, WORLD_CHANGE\
  * DEFAULT = Player is removed when time expires or when types GG.
  * WORLD_CHANGE = Player is removed when player changes world or when types GG. (Useful for minigames with lobby world)
* **[output=true]** is the option to decide if there should be a response when using the command. Set to false to prevent spam in console.\
* **[notify=false]** is the option to decide if "Notification" commands should be run to notify the player to use GG. (Default: false)\


In this example we will allow players to get rewards for typing gg for 5 seconds with "default" type from config.\
Remember that config is **AN EXAMPLE**. The command should look like this:
```yaml
Commands:                //This is JUST an example of the section.
- "eco give %name% 100"  //This is JUST an example of the plugin adding coins.
   //This is our plugin allowing player to get rewards from "default" section.
   //We don't want console spam so we set output to false.
- "alonsogg settimer %name% 100 type=default output=false"
```

### 4) Apply changes
You can now save changes and restart your server to make sure changes are applied.\
Now, test playing a match and make sure it works correctly before using it with your players.
***
### :warning: If you have issues, join our [discord server for support](https://alonsoaliaga.com/discord).