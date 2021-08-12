### Please remeber to update your server settings after each update!

# Update 1.6.0001

You can download the server setting files from this link : 

https://github.com/ExpansionModTeam/DayZ-Expansion-Settings

You can see all the changes in the server settings with this link: 

https://github.com/ExpansionModTeam/DayZ-Expansion-Settings/commit/f8156c0fa2325f95cd473318848204ec9e648c2e

## Mission files

Added support to Takistan, updated Deerisle

https://github.com/ExpansionModTeam/DayZ-Expansion-Missions/releases/

https://github.com/ExpansionModTeam/DayZ-Expansion-Missions

# Server Settings

## BaseBuildingSettings.json

This settings has been added with this update. This changes allow server hosters to add zones preventing players to build or on the opposite, only allow them to build in this areas.

| Action | Type | Name | Description |
|--|--|--|--|
| Added | String | BuildZoneRequiredCustomMessage | The message the server will display to a player try to build within a buildzone |
| Added | Array | Zones | A list of zones for the build zone. |
| Added | String | Zones => Name | The name of the zone |
| Added | Vector | Zones => Center | The postion of the zone in a XYZ format |
| Added | Float | Zones => Radius | The size of this zone in meters |
| Added | Array | Zones => Items | A list of classnames allowed to be used while in this zone. Only used if IsWhitelist is enabled (set to 1) |
| Added | Boolean | Zones => IsWhitelist | Required to be set to 1 if you wish to use the list of items. If not, set it to 0 to disable it |
| Added | String | Zones => CustomMessage | Custom message for this zone if conditions are not met (optional, uses default message if not set) |
| Added | Boolean | ZonesAreNoBuildZones | If set to 1, this zones will not allow players to build. If set to 0, this zones will allow players to build within this areas |

To see the complete documentation about this file please [click on this link](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-BaseBuildingSettings)

## BookSettings.json

This settings has been added with this update. 

| Action | Type | Name | Description |
|--|--|--|--|
| Added | Boolean | NAME | DESCRIPTION |

To see the complete documentation about this file please [click on this link](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-BookSettings)