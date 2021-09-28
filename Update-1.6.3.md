### Please remember to review your server settings after each update!

This update is **introducing** a **new** mod: **DayZ-Expansion-Name-Tags**, this mod is also included inside the Bundle.

Please read this flowchart and update the required mods based on what you are using and will need:

![](https://cdn.discordapp.com/attachments/523890175563137037/892388758622707782/DayZ-Expansion-Infographic.png)

# Update 1.6.3

You can download the server setting files from this link : 

https://github.com/ExpansionModTeam/DayZ-Expansion-Settings

## Mission files

- Updated ChernarusPlus and Livonia missions (dayz 1.14)
- All the init.c missions has been simplified, it should be easier to use a expansion mission without the bundle
- Improved the template package

https://github.com/ExpansionModTeam/DayZ-Expansion-Missions/releases/

https://github.com/ExpansionModTeam/DayZ-Expansion-Missions

# Server Settings

## GeneralSettings.json

| Action | Type | Name | Description |
|--|--|--|--|
| Removed | Boolean | EnablePlayerTags | Moved to NameTagsSettings |
| Removed | Integrer | PlayerTagViewRange | Moved to NameTagsSettings |

To see the complete documentation about this file please [click on this link](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-GeneralSettings)

## MarketSettings.json

| Action | Type | Name | Description |
|--|--|--|--|
| Added | Integrer | NetworkBatchSize | How big each packets will be |
| Added | Float | MaxVehicleDistanceToTrader | The max distance before the trader won't detect your vehicle (for selling) |
| Added | Float | MaxLargeVehicleDistanceToTrader | The max distance before the trader won't detect your large vehicle (for selling) |
| Added | Array | LargeVehicles | A list of large vehicles. Used by the market vehicle spawning/selling logic |
| Renamed | Vector | Direction -> Orientation | Renamed Direction to Orientation. It should be easier to understand this part for new users. |

To see the complete documentation about this file please [click on this link](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-MarketSettings)

## NameTagsSettings.json

This new file will allow you to keep in one single place all the social links so you don't have to enter the same links over and over again everywhere.

| Action | Type | Name | Description |
|--|--|--|--|
| Added | Integer | m_Version | This setting is used to tell the mod what version each files are running with and what is needed to be updated/added/removed |
| Added | Boolean | EnablePlayerTags | If set to 1, players nametags will be enabled. Looking at a player will display his name |
| Added | Integrer | PlayerTagViewRange | The maximum distance (in meters) to see the nametags when looking at a player |
| Added | String | PlayerTagsIcon | The path of a edds icon so you can use your own icon or another expansion icon |
| Added | Boolean | ShowPlayerTagsInSafeZones | Should you allow players to see the nametags of others while inside a safezone |
| Added | Boolean | ShowPlayerTagsInTerritories | Should you allow players to see the nametags of others while inside a territory |

To see the complete documentation about this file please [click on this link](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-NameTagsSettings)

## SafeZoneSettings.json

| Action | Type | Name | Description |
|--|--|--|--|
| Added | Boolean | DisableVehicleDamageInSafeZone | If set to 1 (enabled), vehicles cannot take damages while in a safezone |
| Added | Integrer | EnableForceSZCleanup | If set to 1 (enabled) the safezones will remove items from the ground |
| Added | String | ForceSZCleanupInterval | Cleanup internval of all items in safezones (in milliseconds) |
| Added | Boolean | ItemLifetimeInSafeZone | Lifetime of the items spawning in the safezone (in seconds) |

To see the complete documentation about this file please [click on this link](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-SafeZoneSettings)

## SpawnSettings.json

**No changes required**

| Action | Type | Name | Description |
|--|--|--|--|
| Updated | Integrer -> Float | SpawnHealthValue | This setting can now support commas (0.1 for example) |
| Updated | Integrer -> Float | SpawnEnergyValue | This setting can now support commas (0.1 for example) |
| Updated | Integrer -> Float | SpawnWaterValue | This setting can now support commas (0.1 for example) |

To see the complete documentation about this file please [click on this link](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-SpawnSettings)

## VehicleSettings.json

| Action | Type | Name | Description |
|--|--|--|--|
| Added | Integrer | PlacePlayerOnGroundOnReconnectInVehicle | 0 = disabled, 1 = Always, 2 = Only on server restarts. If the player crash (or server crash). Should the player be placed on the ground ? |
| Added | Bool | RevvingOverMaxRPMRuinsEngineInstantly | If set to 1 (enabled), going beyond the max RPM (at the end of the RED) will destroy the engine of the vehicle. |
| Added | Array | VehiclesConfig | A list of vehicles config (see example bellow) |
| Added | String | VehiclesConfig -> ClassName | The classname of the vehicle (can also be the base class) |
| Added | String | VehiclesConfig -> CanPlayerAttach | Should this vehicle allow player attachement ? |
| Added | String | VehiclesConfig -> Weight | The weight of the car. Currently used to decide if a vehicle can or cannot tow |

```c
"VehiclesConfig": [
    {
        "ClassName": "OffroadHatchback",
        "CanPlayerAttach": 0,
        "Weight": 1150.0
    },
```

if a vehicle is not configured in `"VehiclesConfig"`, the game will get this data by itself from the mod it's from.

To see the complete documentation about this file please [click on this link](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-VehicleSettings)