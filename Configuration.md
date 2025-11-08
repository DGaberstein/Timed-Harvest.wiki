# Example Configuration

```json
{
  "resourceWorlds": [
    {
      "worldId": "mining_world",
      "dimensionName": "timed_harvest:mining",
      "resetIntervalHours": 168,
      "worldType": "minecraft:overworld",
      "seed": 0,
      "generateStructures": true,
      "worldBorderSize": 5000,
      "enabled": true
    }
  ],
  "enableAutoReset": true,
  "notifyPlayersOnReset": true,
  "warnBeforeResetMinutes": [60, 30, 10, 5, 1],
  "kickPlayersOnReset": true
}

## Configuration Options

|--------------------------|---------|---------------------------------------------------------------------------------|
| Field                    | Type    | Description                                                                     |
|--------------------------|---------|---------------------------------------------------------------------------------|
| `worldId`                | String  | Unique identifier for the world                                                 |
| `dimensionName`          | String  | Dimension identifier (e.g., `timed_harvest:resource`)                           |
| `resetIntervalHours`     | Number  | Hours between automatic resets                                                  |
| `worldType`              | String  | World type (`minecraft:overworld`, `minecraft:the_nether`, `minecraft:the_end`) |
| `seed`                   | Number  | World seed (0 = auto-generate unique seed)                                      |
| `generateStructures`     | Boolean | Generate structures (villages, temples, etc.)                                   |
| `worldBorderSize`        | Number  | World border diameter in blocks (0 = no border)                                 |
| `enabled`                | Boolean | Whether this world is active                                                    |
| `enableAutoReset`        | Boolean | Global toggle for automatic resets                                              |
| `notifyPlayersOnReset`   | Boolean | Send broadcast messages on reset                                                |
| `warnBeforeResetMinutes` | Array   | List of times (in minutes) to warn before reset                                 |
| `kickPlayersOnReset`     | Boolean | Teleport players out before reset                                               |
|--------------------------|---------|---------------------------------------------------------------------------------|
