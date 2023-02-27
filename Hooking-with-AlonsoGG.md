# Hooking with AlonsoGG
⚠ **This is only for developers.**\
⚠ **This is only for developers.**\
⚠ **This is only for developers.**\
⚠ **This is only for developers.**\
⚠ **This is only for developers.**\
⚠ **This is only for developers.**\
\
To hook with AlonsoGG and allow rewards you must import our jar to your project.\
\
**We don't support maven/gradle at this moment.**\
You'll have to use jar dependency to import jar.
## Using our API
### 1) Decide when you will allow GG rewards
You must decide when you will allow players to get rewards for saying gg.\
Herer are some tips of "when" to do it depending on your plugin type:
* **Minigame**: When game ends and winner is selected. (Before returning to lobby/spawn)
* **Duel**: When match ends and winner is selected. (Before returning to lobby/spawn)
* **FFA**: When someone kills another player.
* **Minigame**: When winner is selected. (Before returning to lobby/spawn)
* **Minigame**: When winner is selected. (Before returning to lobby/spawn)

### 2) Importing the API
Find the class from the next package
### **`com.alonsoaliaga.alonsogg.api.AlonsoGGAPI`**
We have many methods to be used. Use the one that fits your needs.\
![Available methods](https://i.imgur.com/MJbWS1z.png)

### 3) Using the API
This is an example of a minigame code when game ends and winners/losers are selected.
```java
    public void selectWinnersAndEndGame() {
        //You get the winners/losers/players of the game.
        List<Player> winnersList = getWinnersMethod();
        List<Player> losersList = getLosersMethod();
        for (Player winnerPlayer : winnersList) {
            //Sending win message to player and doing other stuff like adding coins using vault, commands, etc..
            winnerPlayer.sendMessage("You won the game!");
        }
        for (Player loserPlayer : losersList) {
            //Sending loss message to player and doing other stuff like adding coins using vault, commands, etc..
            loserPlayer.sendMessage("You lost the game!");
        }
    }
```
We will allow players to receive different rewards.\
Winners will receive "winners" reward type and losers will receive "losers" reward type.\
This is **NOT** controlled by the developer, but by the server owner who setup reward types.\
\
You can make that customizable in your own config.yml file.\
You can always check if provided is a valid identifier using [AlonsoGGAPI.getRewardTypes()](https://github.com/AlonsoAliaga/AlonsoGG/wiki/AlonsoGGAPI#liststring-getrewardtypes) method.\
\
The code we added will allow all players in winnersList list to get "winners" reward\
and all players in losersList to get "losers" reward until they change current world.\
They have 100 ticks (5 seconds) to do it before it expires.
```java
    public void selectWinnersAndEndGame() {
        //You get the winners/losers/players of the game.
        List<Player> winnersList = getWinnersMethod();
        List<Player> losersList = getLosersMethod();
        for (Player winnerPlayer : winnersList) {
            //Sending win message to player and doing other stuff like adding coins using vault, commands, etc..
            winnerPlayer.sendMessage("You won the game!");
        }
        for (Player loserPlayer : losersList) {
            //Sending loss message to player and doing other stuff like adding coins using vault, commands, etc..
            loserPlayer.sendMessage("You lost the game!");
        }
        //We allow winners to type gg to receive rewards from "winners" type from "Options.GG.Types" (5 seconds)
        AlonsoGGAPI.addPendingGG(winnersList, 100, "winners", RemoveType.WORLD_CHANGE);
        //We allow losers to type gg to receive rewards from "losers" type from "Options.GG.Types"  (5 seconds)
        AlonsoGGAPI.addPendingGG(losersList, 100, "losers", RemoveType.WORLD_CHANGE);
    }
```
Alternatively, you can clear pending ggs before teleporting your players to spawn or next arena.\
This is optional as players will be removed from pending GGs when they type "gg" or changes world.\
:warning: **This requires you to use a reference of the players you added pending GGs.**
### 4) Adding (soft-)depend
Finally, don't forget to add "AlonsoGG" as depend or soft-depend in your plugin.yml!
```yaml
depend:       //If your plugin requires AlonsoGG to be installed.
- AlonsoGG
softdepend:   //If AlonsoGG is optional and not required by your plugin.
- AlonsoGG
```
### 5) That's all! Congratulations, your plugin hooks with AlonsoGG now! 🎉 
***
### :warning: If you have issues, join our [discord server for support](https://alonsoaliaga.com/discord).