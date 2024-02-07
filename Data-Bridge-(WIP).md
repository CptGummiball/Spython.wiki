The DataBridge is still work in progress and will be integrated with version **0.7**. This can then be used within a Python script to get data directly from the server

## Example usage
````

def main(java_args):
    # Access to DataBridge
    data_bridge = java_args.getMember("dataBridge")

    # Example: Get a player's score (Fictional function, PlayerScore is not integrated)
    player_score = data_bridge.getPlayerScore(player)
    
    # Further actions with the received data
    print("Player Score:", player_score)

````

## List of available functions

### Server Data
| Type | Code    | Description                |
| :-------- | :------- | :------------------------- |
| `String` | `data_bridge.getServerIP()` | Get Server IP |
| `Int` | `data_bridge.getServerPort()` | Get Server Port |
| `String` | `data_bridge.getServerAdress()` | Get Server full adress |
| `List` | `data_bridge.getOnlinePlayers()` | Get online Players |
#### Example outputs
data_bridge.getServerIP()
````
123.456.789.012
````
data_bridge.getServerPort()
````
25565
````
data_bridge.getServerAdress()
````
123.456.789.012:25565
````
data_bridge.getOnlinePlayers()
````
[Player1, Player2, Player3]
````

### Player Data
| Type | Code    | Description                |
| :-------- | :------- | :------------------------- |
| `List<Double>` | `data_bridge.getPlayerPosition(playerName)` | Get Player Postition |
| `String` | `data_bridge.getPlayerGamemode(playerName)` | Get Players Gamemode |
| `double` | `data_bridge.getPlayerHealth(playerName)` | Get Players Health |
| `Int` | `data_bridge.getPlayerFoodLevel(playerName)` | Get Players Food Level |
| `float` | `data_bridge.getPlayerExperience(playerName)` | Get Players EXP |
#### Example outputs
data_bridge.getPlayerPosition(playerName)
````
// X, Y, Z
[123.45, 64.0, -789.0]
````
data_bridge.getPlayerGamemode(playerName)
````
SURVIVAL
````
data_bridge.getPlayerHealth(playerName)
````
20.0
````
data_bridge.getPlayerFoodLevel(playerName)
````
20
````
data_bridge.getPlayerExperience(playerName)
````
10.0
````

### Inventories
| Type | Code    | Description                |
| :-------- | :------- | :------------------------- |
| `List<String>` | `data_bridge.getPlayerInventoryItems(playerName)` | Get Player Inventory as simple List without further data |
| `List<ItemStack>` | `data_bridge.getPlayerInventoryData(playerName)` | Get Player Inventory as ItemStack Data |
| `List<String>` | `data_bridge.getPlayerInventoryNBT(playerName)` | Get Player Inventory as NBT String |
| `List<String>` | `data_bridge.getChestInventoryItems(x, y, z, worldName)` | Get Chest Inventory as simple List without further data |
| `List<ItemStack>` | `data_bridge.getChestInventoryData(x, y, z, worldName)` | Get Chest Inventory as ItemStack Data |
| `List<String>` | `data_bridge.getChestInventoryNBT(x, y, z, worldName)` | Get Chest as NBT String |
#### Example outputs
data_bridge.getPlayerInventoryItems(playerName) | data_bridge.getChestInventoryItems(x, y, z, worldName)
````
DIAMOND_SWORD
AIR
IRON_CHESTPLATE
````
data_bridge.getPlayerInventoryData(playerName) | data_bridge.getChestInventoryData(x, y, z, worldName)
````
Material=Diamond Sword, Amount=1
AIR
Material=Iron Chestplate, Amount=1
````
data_bridge.getPlayerInventoryNBT(playerName) | data_bridge.getChestInventoryNBT(x, y, z, worldName)
````
{amount=1, type=DIAMOND_SWORD, meta={...}}
{}
{amount=1, type=IRON_CHESTPLATE, meta={...}}
````

### Scoreboards
| Type | Code    | Description                |
| :-------- | :------- | :------------------------- |
| `Int` | `data_bridge.getPlayerScore(playerName, objectiveName)` | Get Score from Scoreboard as integer |
| `List<String>` | `data_bridge.getAllScoreboards()` | Get a List of all Scoreboards |
#### Example outputs
data_bridge.getPlayerScore(playerName, objectiveName)
````
50
````
data_bridge.getAllScoreboards()
````
[Scoreboard1, Scoreboard2, Scoreboard3]
````

### GameRules
| Type | Code    | Description                |
| :-------- | :------- | :------------------------- |
| `Map<String, Object>` | `data_bridge.data_bridge.getAllGamerules(worldName)` | Get all gamerules from world |
| `Object` | `data_bridge.getGamerule(worldName, gamerule)` | Get a gamerule from world|
| `function` | `data_bridge.setGamerule(worldName, gamerule, value)` | Set a gamerule for world (boolean or int) |
#### Example outputs
data_bridge.data_bridge.getAllGamerules(worldName)
````
{doMobSpawning=true, doDaylightCycle=false, keepInventory=false, ...}
````
data_bridge.getGamerule(worldName, gamerule)
````
// true, false or int
false
````