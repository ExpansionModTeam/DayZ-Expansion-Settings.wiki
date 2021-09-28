### Please remember to update your server settings after each update!

This update is introducing new mods, please read this flowchart and update the required mods based on what you are using and will need

![](https://i.imgur.com/vjpDMIV.jpg)

New mod: DayZ-Expansion-NameTags, this mod is also included inside the Bundle

# Update 1.6.3

You can download the server setting files from this link : 

https://github.com/ExpansionModTeam/DayZ-Expansion-Settings

You can see all the changes in the server settings with this link: 

https://github.com/ExpansionModTeam/DayZ-Expansion-Settings/commit/dc650aeda9cd5367c046fb8cd767761b199ffc73

## Mission files

- Updated ChernarusPlus and Livonia missions (dayz 1.14)
- All the init.c missions has been simplified, it should be easier to use a expansion mission without the bundle
- Improved the template package

https://github.com/ExpansionModTeam/DayZ-Expansion-Missions/releases/

https://github.com/ExpansionModTeam/DayZ-Expansion-Missions

# Server Settings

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