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
| `String` | `data_bridge.getServerIP()` | Get ServerIP |
| `List` | `data_bridge.getOnlinePlayers()` | Get online Players |

### Player Data
| Type | Code    | Description                |
| :-------- | :------- | :------------------------- |
| `List<Double>` | `data_bridge.getPlayerPosition(String playerName)` | Get Player Postition |
| `String` | `data_bridge.getPlayerGamemode(String playerName)` | Get Players Gamemode |
| `double` | `data_bridge.getPlayerHealth(String playerName)` | Get Players Health |
| `Int` | `data_bridge.getPlayerFoodLevel(String playerName)` | Get Players Food Level |
| `float` | `data_bridge.getPlayerExperience(String playerName)` | Get Players EXP |

### Inventories
| Type | Code    | Description                |
| :-------- | :------- | :------------------------- |
| `List<String>` | `data_bridge.getPlayerInventoryItems(String playerName)` | Get Inventory as simple List without further data |
| `List<ItemStack>` | `data_bridge.getPlayerInventoryData(String playerName)` | Get Inventory as ItemStack Data |
| `List<String>` | `data_bridge.getPlayerInventoryNBT(String playerName)` | Get Inventory as NBT String |

### Scoreboards
| Type | Code    | Description                |
| :-------- | :------- | :------------------------- |
| `Int` | `data_bridge.getPlayerScore(String playerName, String objectiveName)` | Get Score from Scoreboard |


