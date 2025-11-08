# Configuration

Timed Harvest uses a JSON config file at `config/timed-harvest.json`.

## Example Configuration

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