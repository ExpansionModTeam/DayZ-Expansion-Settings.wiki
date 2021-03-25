### Please think to update your server settings after each updates !

# Update 1.5.1223

You can download the server setting files from this link : 

https://github.com/ExpansionModTeam/DayZ-Expansion-Settings

You can see all the changes in the server settings with this link: 

https://github.com/ExpansionModTeam/DayZ-Expansion-Settings/commit/f8156c0fa2325f95cd473318848204ec9e648c2e

## Mission files

Updated Namalsk mission files.

https://github.com/ExpansionModTeam/DayZ-Expansion-Missions/releases/

https://github.com/ExpansionModTeam/DayZ-Expansion-Missions

# Server Settings

## RaidSettings.json

You need to add this settings. You can a setting by hand (manualy) or by deleting/renaming the file. The server will recreate it on the next restart.

| Action | Type | Name | Description |
|--|--|--|--|
| Added | Array | SafeRaidTools| List of tools allowed for raiding safes |
| Added | Integrer | SafeRaidToolTimeSeconds | Time needed to raid safe with tool |
| Added | Integrer | SafeRaidToolCycles | Number of cycles needed to raid safe |
| Added | Integrer | SafeRaidToolDamagePercent | Total damage dealt to tool over time (100 = tool will be in ruined state after all cycles finished) |
| Added | Boolean | CanRaidBarbedWire | If enabled, make barbed wire raidable |
| Added | Array | BarbedWireRaidTools | List of tools allowed for raiding barbed wire |
| Added | Integrer | BarbedWireRaidToolTimeSeconds | Time needed to raid barbed wire with tool |
| Added | Integrer | BarbedWireRaidToolCycles | Number of cycles needed to raid barbed wire |
| Added | Integrer | BarbedWireRaidToolDamagePercent | Total damage dealt to tool over time (100 = tool will be in ruined state after all cycles finished) |
| Added | Boolean | CanRaidLocksOnWalls | If enabled, make locks (both vanilla and Expansion) raidable on walls |
| Added | Boolean | CanRaidLocksOnFences | If enabled, make locks (both vanilla and Expansion) raidable on fences |
| Added | Boolean | CanRaidLocksOnTents | If enabled, make locks (both vanilla and Expansion) raidable on tents |
| Added | Array | LockRaidTools | List of tools allowed for raiding locks |
| Added | Integrer| LockOnWallRaidToolTimeSeconds | Time needed to raid lock on wall with tool |
| Added | Integrer| LockOnFenceRaidToolTimeSeconds | Time needed to raid lock on fence with tool |
| Added | Integrer| LockOnTentRaidToolTimeSeconds | Time needed to raid lock on tent with tool |
| Added | Integrer| LockRaidToolCycles | Number of cycles needed to raid lock |
| Added | Integrer | LockRaidToolDamagePercent | Total damage dealt to tool over time (100 = tool will be in ruined state after all cycles finished) |

To see the complete documentation about this file please [click on this link](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-RaidSettings)

## BaseBuildingSettings.json

You need to add this setting. You can add a setting by hand (manualy) or by deleting/renaming the file. The server will recreate it on the next restart.

| Action | Type | Name | Description |
|--|--|--|--|
| Added | Integrer | CanAttachCodelock | 0 = only on expansion basebuilding / 1 = also on tents (and exp) / 2 = also on fence (and exp) / 3 = also on tents and fence (and exp) |
| Added | Boolean | RememberCode | Should the player rememeber the code of the codelock even if he disconnect from the server |

To see the complete documentation about this file please [click on this link](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-BaseBuildingSettings)