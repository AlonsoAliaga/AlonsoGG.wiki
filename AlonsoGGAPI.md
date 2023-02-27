# AlonsoGGAPI
AlonsoGGAPI can be used to make some checks and modify player data easily.
## `com.alonsoaliaga.alonsogg.api.AlonsoGGAPI`
## Available methods
### `boolean isLoaded(UUID uuid)`
+ Returns if player is loaded.
### `List<String> getRewardTypes()`
+ Return the list with identifiers of available rewards.
### `@Nullable RewardData getRewardType(String identifier)`
+ Return RewardData linked to the provided identifier.\
:warning: Use it **ONLY** if you know what you are doing.
### `int getRealAutoGGStatus(Player player)`
+ Returns player AutoGG status from cache. Returns 0 if player is not loaded.\
Returned value can be 0 = not set, 1 = enabled or 2 = disabled.
### `boolean setRealAutoGGStatus(Player player, int status)`
+ Sets player AutoGG status. Returns false if player is not loaded.\
`status` value can be 0 = not set, 1 = enabled or 2 = disabled.
### `boolean getFinalAutoGGStatus(Player player)`
+ Returns player AutoGG final status. Returns default auto gg value if player is not loaded.\
This is different of [getRealAutoGGStatus](https://github.com/AlonsoAliaga/AlonsoGG/wiki/AlonsoGGAPI#boolean-getfinalautoggstatusplayer-player). This returns default value if player hasn't set one.
### `boolean hasAutoGGPermission(Player player)`
+ Returns if player has permission to use AutoGG.
### `boolean addPendingGG(Player player, long timeInTicks, String type, RemoveType removeType, boolean notify)`
:warning: This method is the one developers should use to [hook with AlonsoGG](https://github.com/AlonsoAliaga/AlonsoGG/wiki/Hooking-with-AlonsoGG).
+ Allow player to use GG to receive rewards. Returns false if player is offline or null, invalid type or time is negative.
### `boolean addPendingGG(Player player, long timeInTicks, String type, RemoveType removeType)`
:warning: This method is the one developers should use to [hook with AlonsoGG](https://github.com/AlonsoAliaga/AlonsoGG/wiki/Hooking-with-AlonsoGG).
+ Allow player to use GG to receive rewards. Returns false if player is offline or null, invalid type or time is negative.
### `boolean addPendingGG(Player player, long timeInTicks, String type)`
:warning: This method is the one developers should use to [hook with AlonsoGG](https://github.com/AlonsoAliaga/AlonsoGG/wiki/Hooking-with-AlonsoGG).
+ Allow player to use GG to receive rewards. Returns false if player is offline or null, invalid type or time is negative.
### `boolean addPendingGG(Player player, long timeInTicks)`
:warning: This method is the one developers should use to [hook with AlonsoGG](https://github.com/AlonsoAliaga/AlonsoGG/wiki/Hooking-with-AlonsoGG).
+ Allow player to use GG to receive rewards. Returns false if player is offline or null or "default" type doesnt exist.
### `List<Player> addPendingGG(List<Player> players, long timeInTicks, String type, RemoveType removeType, boolean notify)`
:warning: This method is the one developers should use to [hook with AlonsoGG](https://github.com/AlonsoAliaga/AlonsoGG/wiki/Hooking-with-AlonsoGG).
+ Allow players to use GG to receive rewards. Returns list of players that succeeded.
### `List<Player> addPendingGG(List<Player> players, long timeInTicks, String type, RemoveType removeType)`
:warning: This method is the one developers should use to [hook with AlonsoGG](https://github.com/AlonsoAliaga/AlonsoGG/wiki/Hooking-with-AlonsoGG).
+ Allow players to use GG to receive rewards. Returns list of players that succeeded.
### `List<Player> addPendingGG(List<Player> players, long timeInTicks, String type)`
:warning: This method is the one developers should use to [hook with AlonsoGG](https://github.com/AlonsoAliaga/AlonsoGG/wiki/Hooking-with-AlonsoGG).
+ Allow players to use GG to receive rewards. Returns list of players that succeeded.
### `List<Player> addPendingGG(List<Player> players, long timeInTicks)`
:warning: This method is the one developers should use to [hook with AlonsoGG](https://github.com/AlonsoAliaga/AlonsoGG/wiki/Hooking-with-AlonsoGG).
+ Allow players to use GG to receive rewards. Returns list of players that succeeded.
### `boolean removePendingGG(Player player)`
+ Remove player from pending GGs. Returns if player was removed from pending GGs. Returns false if player is null, is not online or doesn't pending gg.
### `List<Player> removePendingGG(List<Player> players)`
+ Remove players from pending GGs. Returns the list of players removed from pending GGs.
### `int clearAllPendingGG()`
+ Clear all pending GGs. Returns amount of pending GGs cleared.

### :warning: Find usage and more information about [hooking with AlonsoGG](https://github.com/AlonsoAliaga/AlonsoGG/wiki/Hooking-with-AlonsoGG).

## Available events
+ No events available for this plugin.