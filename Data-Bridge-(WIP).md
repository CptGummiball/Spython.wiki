The DataBridge is still work in progress and will be integrated with version 0.7. This can then be used within a Python script to get data directly from the server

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


| Type | Code    | Description                |
| :-------- | :------- | :------------------------- |
| `String` | `data_bridge.getServerIP()` | Get ServerIP |
| `List` | `data_bridge.getOnlinePlayers()` | Get online Players |
| `Int` | `data_bridge.getPlayerScore(String playerName, String objectiveName)` | Get Score from Scoreboard |



