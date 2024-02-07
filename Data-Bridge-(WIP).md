The DataBridge is still work in progress and will be integrated with version **0.7**. This can then be used within a Python script to get data directly from the server, execute commands or execute server-side actions.

## Important Note: Accessing the DataBridge

To utilize the functionality provided by the DataBridge in your Python script, it is crucial to include the following lines within your `main` function:

```python
def main(java_args):
    # Access to DataBridge
    data_bridge = java_args.getMember("dataBridge")
````
## Example usage
````python
def main(java_args):
    # Access to DataBridge
    data_bridge = java_args.getMember("dataBridge")

    # Example: Get a player's score (Fictional function, PlayerScore is not integrated)
    player_score = data_bridge.getPlayerScore(player)
    
    # Further actions with the received data
    print("Player Score:", player_score)

````

## List of available functions
**NOTE:**  _Unlike other types that focus on data retrieval, the "function" type is intended to execute server-side actions. These actions can range from changing the weather, altering time, or performing other dynamic functionalities._

### Server Data
Access essential server information such as IP address, port, full address, online player list, and the server Message of the Day (Motd).

| Type | Code    | Description                |
| :-------- | :------- | :------------------------- |
| `String` | `data_bridge.getServerIP()` | Get Server IP |
| `Int` | `data_bridge.getServerPort()` | Get Server Port |
| `String` | `data_bridge.getServerAdress()` | Get Server full adress |
| `List` | `data_bridge.getOnlinePlayers()` | Get online Players |
| `String` | `data_bridge.getServerMotd()` | Get the Motd |
| `function` | `data_bridge.setServerMotd(motd)` | Set the Motd |
| `function` | `data_bridge.setServerMotd(motd)` | Run Command as Console |
| `function` | `data_bridge.setServerMotd(motd)` | Run Command as Player |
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
data_bridge.getServerMotd()
````
Best Server ever!!!
````

### Player Data
Retrieve detailed information about players, including their position, gamemode, health, food level, experience points (EXP), and inventory data. Perform actions such as teleporting players, kicking, and banning them.

| Type | Code    | Description                |
| :-------- | :------- | :------------------------- |
| `List<Double>` | `data_bridge.getPlayerPosition(playerName)` | Get Player Postition |
| `String` | `data_bridge.getPlayerGamemode(playerName)` | Get Players Gamemode |
| `double` | `data_bridge.getPlayerHealth(playerName)` | Get Players Health |
| `Int` | `data_bridge.getPlayerFoodLevel(playerName)` | Get Players Food Level |
| `float` | `data_bridge.getPlayerExperience(playerName)` | Get Players EXP |
| `function` | `data_bridge.teleportPlayer(playerName,x, y, z, worldName)` | Teleport Player to coords |
| `function` | `data_bridge.teleportPlayerToPlayer(playerName, targetPlayerName)` | Teleport Player to Player |
| `function` | `data_bridge.teleportAllPlayers(x, y, z, worldName)` | Teleport all Players to coords |
| `function` | `data_bridge.teleportAllPlayersToPlayer(targetPlayerName)` | Teleport all Players to Player |
| `function` | `data_bridge.kickPlayer(playerName, kickMessage)` | Kick Player |
| `function` | `data_bridge.banPlayer(playerName, banMessage)` | Ban Player |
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
Explore player and chest inventories with functions that provide a simple list of items, detailed ItemStack data, and NBT (Named Binary Tag) strings. This functionality allows you to inspect and manage inventory contents.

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
Interact with player scoreboards by retrieving individual scores for a specified player and objective. Additionally, get a list of all available scoreboards. Scoreboards are a crucial aspect of gameplay and competition, and these functions provide insights and data for effective server management.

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
Manage and query game rules (gamerules) for specific worlds. Retrieve a list of all gamerules, get the value of a specific gamerule, and set a new value for a gamerule. Useful for controlling various game mechanics.

| Type | Code    | Description                |
| :-------- | :------- | :------------------------- |
| `Map<String, Object>` | `data_bridge.getAllGamerules(worldName)` | Get all gamerules from world |
| `Object` | `data_bridge.getGamerule(worldName, gamerule)` | Get a gamerule from world|
| `function` | `data_bridge.setGamerule(worldName, gamerule, value)` | Set a gamerule for world (boolean or int) |
#### Example outputs
data_bridge.getAllGamerules(worldName)
````
{doMobSpawning=true, doDaylightCycle=false, keepInventory=false, ...}
````
data_bridge.getGamerule(worldName, gamerule)
````
// true, false or int
false
````

### World Control
Control server environment settings such as weather and time. Set or query the current weather conditions, alter the time of day, create new worlds, and delete existing worlds. These functions offer control over the server's dynamic aspects.

| Type | Code    | Description                |
| :-------- | :------- | :------------------------- |
| `function` | `data_bridge.setWeather(worldName, weatherType)` | Set Weather |
| `String` | `data_bridge.getWeather(worldName)` | Get Weather |
| `function` | `data_bridge.setTime(worldName, time)` | Set Time |
| `long` | `data_bridge.getTime(worldName)` | Get Time |
| `function` | `data_bridge.createWorld(worldName, worldType, environment)` | Create World |
| `function` | `data_bridge.deleteWorld(worldName)` | Delete World |
#### Example outputs
data_bridge.getWeather(worldName)
````
clear
````
data_bridge.getTime(worldName)
````
6000
````

### File Handling
The Files class offers functionality for reading and writing data in various file formats such as YAML, JSON, XML, and TXT. It serves as an alternative to what Python already provides, aiming to complement basic file operations. For more complex file processing, consider utilizing Python code instead of these function calls.

| Type | Code    | Description                |
| :-------- | :------- | :------------------------- |
| `Object` | `data_bridge.queryData(filePath, fileType)` | Read Data from File |
| `function` | `data_bridge.writeData(filePath, fileType, data)` | Write Data into File|

**Supported File Types**
- YAML
- JSON
- XML
- TXT

#### Example
````
# Write data to a JSON file
json_data = {"key": "value"}
data_bridge.writeData("/path/to/file.json", "JSON", json_data)
````

### Run Commands
These functions execute commands as the console or as a specific player.
**Note:** _"/" Not needed_
| Type | Code    | Description                |
| :-------- | :------- | :------------------------- |
| `function` | `data_bridge.executeConsoleCommand(command)` | Run Command as Console |
| `function` | `data_bridge.executePlayerCommand(playerName, command)` | Run Command as Player |