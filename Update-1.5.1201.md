### Please think to update your server settings after each updates !

# Update 1.5.1201

You can download the server setting files from this link : 

https://github.com/ExpansionModTeam/DayZ-Expansion-Settings

You can see all the changes in the server settings with this link: 

https://github.com/ExpansionModTeam/DayZ-Expansion-Settings/commit/977cb2b6883b3697dea799e9113a18a7f564f9b9

## Mission files

No new major changes, only some mission cleaning.

https://github.com/ExpansionModTeam/DayZ-Expansion-Missions/releases/

https://github.com/ExpansionModTeam/DayZ-Expansion-Missions

# Server Settings

## MissionSettings.json

You need to add this setting. You can a setting by hand (manualy) or by deleting/renaming the file. The server will recreate it on the next restart.

| Action | Type | Namen| Description|
|--|--|--|--|
| Added | Integrer | InitialMissionStartDelay | After a server restart, how long the mission need to wait to start. This number is **in milliseconds** |

To see the complete documentation about this file please [click on this link](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-MissionSettings)

## VehicleSettings.json

You need to add this settings. You can a setting by hand (manualy) or by deleting/renaming the file. The server will recreate it on the next restart.

| Action | Type | Namen| Description|
|--|--|--|--|
| Added | Integrer | MasterKeyPairingMode |  **-1** = infinite uses \ **0** = disabled \ **1** = limited uses before becoming a normal car key (MasterKeyUses) \ **2** = renewable with a electronicalrepairkit or a keygrinder (will also use MasterKeyUses) \ **3** = renewable with a keygrinder (will also use MasterKeyUses) |
| Added | Integrer | MasterKeyUses | Amount of times the masterkey can pair unpaired keys |
| Added | Boolean | CanPickLock | If set to 1, will allow players to lock pick vehicles |
| Added | Array | PickLockTools | What tools can lock pick vehicles |
| Added | Integrer | PickLockChancePercent | The Percentage of chance to successfully lock pick a vehicle (**from 0 to 100**) |
| Added | Integrer | PickLockTimeSeconds | How many seconds it will take to do the lock pick action |
| Added | Integrer | PickLockToolDamagePercent | How much damage the tool will take when completing the action. In percentage (**from 0 to 100**) |
| Added | Boolean | DisableVehicleDamage | If set to 1, the vehicles can't take damage from impact and won't knock out the crew (not bullet proof) |
| Added | Float | VehicleCrewDamageMultiplier | Damage multiplier for the crew. How fast they will blackout or die. 1 is default and 0 is no damage |
| Added | Float | VehicleSpeedDamageMultiplier | Damage multiplier for the speed of the car. Above 0 is weaker and below 0 is stronger. |

To see the complete documentation about this file please [click on this link](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-VehicleSettings)