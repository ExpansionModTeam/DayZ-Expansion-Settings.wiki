### Please remeber to update your server settings after each update!

# Update 1.5.1234

You can download the server setting files from this link : 

https://github.com/ExpansionModTeam/DayZ-Expansion-Settings

You can see all the changes in the server settings with this link: 

https://github.com/ExpansionModTeam/DayZ-Expansion-Settings/commit/d8ced0b1385fbcff2900f9a38b9216fcf83b8e4a

## Mission files

File cleaning, fixed some minor typos

https://github.com/ExpansionModTeam/DayZ-Expansion-Missions/releases/

https://github.com/ExpansionModTeam/DayZ-Expansion-Missions

# Server Settings

## MapSettings.json

You need to add this settings. You can add this setting by hand (manualy) or by deleting/renaming the file. The server will recreate it on the next restart.

| Action | Type | Name | Description |
|--|--|--|--|
| Added | Bool | NeedGPSItemForCreateMarker | If enabled, the player can create markers when the player has a GPS on him. |

To see the complete documentation about this file please [click on this link](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-MapSettings)

## BaseBuildingSettings.json

No changes needed, this setting already exist. However you now have more choices available !

| Action | Type | Name | Description |
|--|--|--|--|
| Changed | Integrer | CanRaidLocksOnWalls | 0 = Disabled / 1 = make locks (both vanilla and Expansion) raidable on walls / 2 = only doors / 3 = only gates |

To see the complete documentation about this file please [click on this link](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-BaseBuildingSettings)