### Please remember to update your server settings after each update!

This update is introducing new mods, please read this flowchart and update the required mods based on what you are using and will need

![](https://cdn.discordapp.com/attachments/523890175563137037/892388758622707782/DayZ-Expansion-Infographic.png)

If you are using only the Vehicle Package, no new mods are required *

# Update 1.6.2

You can download the server setting files from this link : 

https://github.com/ExpansionModTeam/DayZ-Expansion-Settings

You can see all the changes in the server settings with this link: 

https://github.com/ExpansionModTeam/DayZ-Expansion-Settings/commit/dc650aeda9cd5367c046fb8cd767761b199ffc73

## Mission files

Added support to Takistan, updated Deerisle to 4.5

https://github.com/ExpansionModTeam/DayZ-Expansion-Missions/releases/

https://github.com/ExpansionModTeam/DayZ-Expansion-Missions

# Server Settings

## AirdropSettings.json

This file only has one new setting and is a great moment for us to present you a new system we are implementing into our settings system. This setting will now be included by default in all our files and will allow a better transition between updates when a setting is modified, added, removed or updated.

Do not touch this specific setting unless if you know what you are doing !

| Action | Type | Name | Description |
|--|--|--|--|
| Added | Integer | m_Version | This setting is used to tell the mod what version each files are running with and what is needed to be updated/added/removed |

To see the complete documentation about this file please [click on this link](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-AirdropSettings)

## BaseBuildingSettings.json

This settings has been added with this update. This changes allow server hosters to add zones preventing players to build or on the opposite, only allow them to build in this areas.

| Action | Type | Name | Description |
|--|--|--|--|
| Added | Integer | m_Version | This setting is used to tell the mod what version each files are running with and what is needed to be updated/added/removed |
| Added | String | BuildZoneRequiredCustomMessage | The message the server will show to a player trying to build outside a buildzone if `ZonesAreNoBuildZones` is set to 0 |
| Added | Array | Zones | A list of zones. |
| Added | String | Zones => Name | The name of the zone |
| Added | Vector | Zones => Center | The position of the zone in a XYZ format |
| Added | Float | Zones => Radius | The size of this zone in meters |
| Added | Array | Zones => Items | A list of classnames whitelisted or blacklisted in this zone. |
| Added | Boolean | Zones => IsWhitelist | If set to 1, the list of items is a whitelist, meaning you can only place the listed items. If set to 0, it's a blacklist, meaning you can place all items **except** the listed items |
| Added | String | Zones => CustomMessage | Custom message for this zone if conditions are not met (optional, uses default message if not set) |
| Added | Boolean | ZonesAreNoBuildZones | If set to 1, players will not be able to build within the configured zones ("no build zones"). If set to 0, players will only be able to build within the configured zones ("build zones") |

```json
"Zones": [
    {
        "Name": "My awesome Zone",
        "Center": [
            1780.45,
            65.1,
            3452.89
        ],
        "Radius": 25.5,
        "Items": [
            "ExpansionSatchel",
            "LandMineTrap",
            "BearTrap"
        ],
        "IsWhitelist": 0,
        "CustomMessage": "My custom message when you join this zone"
    }
],
"ZonesAreNoBuildZones": 1,
```

To see the complete documentation about this file please [click on this link](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-BaseBuildingSettings)

## BookSettings.json

This file has been heavily modified. We recommend you to start from scratch for this file as we rebuilt from scratch this part of the mod to update the book to a more modern system and add new features to it as well.

| Action | Type | Name | Description |
|--|--|--|--|
| Added | Integer | m_Version | This setting is used to tell the mod what version each files are running with and what is needed to be updated/added/removed |
| Renamed | Boolean | EnableBook | now named "EnableBookMenu" |
| Added | Boolean | CreateBookmarks | If enabled (1) bookmarks will be visible on the top of the book. You can disable it by putting it to 0 |
| Added | Boolean | DisplayServerSettingsInServerInfoTab | If enabled (1) will display the server settings in the server into tab on the right page|

The rules category saw a lot of changes, here is the new system

| Action | Type | Name | Description |
|--|--|--|--|
| Updated | Array | RuleCategories | This is not a new setting, but what's inside it is new |
| Added | String | RuleCategories => CategoryName | Title of the category, for the first category can be about fairplay and the second category about basebuilding |
| Added | Array | RuleCategories => Rules | A list of rules |
| Added | String | RuleCategories => Rules => RuleParagraph | This will be displayed on the side of each rules. RuleParagraph RuleText. |
| Added | String | RuleCategories => Rules => RuleText | This is where you will write your rule. |

```json
"RuleCategories": 
[
	{
		"CategoryName": "General",
		"Rules": [
			{
				"RuleParagraph": "1.1.",
				"RuleText": "Insults, discrimination, extremist and racist statements or texts are taboo."
			},
			{
				"RuleParagraph": "1.2.",
				"RuleText": "We reserve the right to exclude people from the server who share extremist or racist ideas or who clearly disturb the server harmony."
			}
		]
	},
	{
		"CategoryName": "Memes",
		"Rules": [
			{
				"RuleParagraph": "A)",
				"RuleText": "No step on snek"
			},
			{
				"RuleParagraph": "B)",
				"RuleText": "Kiwis are forbidden"
			}
		]
	}
],
```

We have also added more options to display the server settings on the server info page.

| Action | Type | Name | Description |
|--|--|--|--|
| Added | Array | SettingCategories | A list of categories listing settings to display|
| Added | String | SettingCategories  => CategoryName | The name of the category |
| Added | String | SettingCategories  => Settings | A list of settings to display |
| Added | String | SettingCategories  => Settings => SettingTitle | The title of the setting. You can also set the "path" of a setting if a translation is already supported for this setting |
| Added | String | SettingCategories  => Settings => SettingText | You can override the text displayed with this setting |
| Added | String | SettingCategories  => Settings => SettingValue | You can override the value displayed with this setting |

```json
"SettingCategories": [
    {
        "CategoryName": "Base-Building Settings",
        "Settings": [
            {
                "SettingTitle": "Expansion.Settings.BaseBuilding.CanCraftVanillaBasebuilding",
                "SettingText": "",
                "SettingValue": ""
            },
            {
                "SettingTitle": "Expansion.Settings.BaseBuilding.CanCraftExpansionBasebuilding",
                "SettingText": "",
                "SettingValue": ""
            }
        ]
    },
    {
        "CategoryName": "Raid Settings",
        "Settings": [
            {
                "SettingTitle": "Expansion.Settings.Raid.CanRaidSafes",
                "SettingText": "",
                "SettingValue": ""
            }
        ]
    }
]
```

"ServerButtons" has been renamed to "Links" and it's config has been simplified a bit.

| Action | Name | New Name |
|--|--|--|
| Renamed | IconPath | IconName |
| Renamed | Tooltip | Name |
| Renamed | Color | IconColor |

```json
{
    "IconPath": "set:expansion_iconset image:icon_group",
    "URL": "https://exp.thurston.pw",
    "Tooltip": "Feedback",
    "Color": -1
},
```

will now be

```json
{
    "Name": "Feedback",
    "URL": "https://exp.thurston.pw/",
    "IconName": "Forums",
    "IconColor": -14473430
},
```

ServerSections also got revamped to a new system allowing more customisations.

| Action | Type | Name | Description |
|--|--|--|--|
| Added | Array | Descriptions | Contains your paragraph categories |
| Added | String | Descriptions => CategoryName | The title of your paragraph |
| Added | Array | Descriptions => Descriptions | A list of Text to allow to display more than one paragraph for a single category |
| Added | String | Descriptions => Descriptions => DescriptionText | Your text, you could describe your server, the lore, maybe a futur event maybe ? |

```json
"Descriptions": [
    {
        "CategoryName": "General Info",
        "Descriptions": [
            {
                "DescriptionText": "My Text"
            },
            {
                "DescriptionText": "My Text"
            }
        ]
    },
    {
        "CategoryName": "Mod Info",
        "Descriptions": [
            {
                "DescriptionText": "My Text"
            }
        ]
    }
],
```

And finally for the booksettings, the last major change ! And this is a new addition ! We are happy to present your the Crafting tab, a section allowing you to display all the craft you want to the eyes of your players.

| Action | Type | Name | Description |
|--|--|--|--|
| Added | Array | CraftingCategories | Contains all the craft categories |
| Added | String | CraftingCategories => CategoryName | The name of the category |
| Added | Array | CraftingCategories => Results | A list of crafted items, you need to write down their classname |

```json
"CraftingCategories": [
    {
        "CategoryName": "The three must know crafts",
        "Results": [
            "fireplace",
            "splint",
            "improvisedsuppressor"
        ]
    },
    {
        "CategoryName": "Fishing",
        "Results": [
            "bait",
            "bonebait",
            "bonehook",
            "improvisedfishingrod"
        ]
    }
]
```

If you add a crafting category with empty results (`[]`), then that will receive **all** recipes that are not already part of another category.

To see the complete documentation about this file please [click on this link](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-BookSettings)

## DebugSettings.json

Do not touch this specific setting unless if you know what you are doing !

| Action | Type | Name | Description |
|--|--|--|--|
| Added | Integer | m_Version | This setting is used to tell the mod what version each files are running with and what is needed to be updated/added/removed |

To see the complete documentation about this file please [click on this link](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-DebugSettings)

## GeneralSettings.json

| Action | Type | Name | Description |
|--|--|--|--|
| Added | Integer | m_Version | This setting is used to tell the mod what version each files are running with and what is needed to be updated/added/removed |
| Added | Integer | SystemChatColor | Chat color of the System side chat |
| Added | Integer | AdminChatColor | Chat color of the Admin side chat |
| Added | Integer | GlobalChatColor | Chat color of the Global side chat |
| Added | Integer | DirectChatColor | Chat color of the Direct (local) side chat |
| Added | Integer | TransportChatColor | Chat color of the Transport (when in a vehicle) side chat |
| Added | Integer | PartyChatColor | Chat color of the Party side chat |
| Added | Integer | TransmitterChatColor | Chat color of the Transmitter (PE announcer) side chat |

To see the complete documentation about this file please [click on this link](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-GeneralSettings)

## LogsSettings.json

| Action | Type | Name | Description |
|--|--|--|--|
| Added | Integer | m_Version | This setting is used to tell the mod what version each files are running with and what is needed to be updated/added/removed |
| Added | Boolean | Safezone | If enabled (1), getting in a safezone or leaving a safezone will be logged |
| Added | Boolean | VehicleCarKey | If enabled (1), Pairing, unlocking, locking a vehicle will be logged |
| Added | Boolean | VehicleTowing | If enabled (1), towing a vehicle will be logged |
| Added | Boolean | VehicleLockPicking | If enabled (1), trying to lockpick will be logged |
| Added | Boolean | BaseBuildingRaiding | If enabled (1), damaging a basebuilding element or a safe will be logged |
| Added | Boolean | CodeLockRaiding | If enabled (1), damaging a codelock will be logged |
| Added | Boolean | Territory | If enabled (1), creating a territory, invinting someone will be logged |
| Added | Boolean | Killfeed | If enabled (1), any deaths will be logged |
| Added | Boolean | Party | If enabled (1), creating a party and invinting someone will be logged |
| Added | Boolean | Chat | If enabled (1), any messages on the chat will be logged |
| Added | Boolean | AdminTools | If enabled (1), Any admin actions with special expansion tools will be logged (admincarkey, admin hammer, ...) |
| Added | Boolean | SpawnSelection | If enabled (1), will create a log when a player will spawn |
| Added | Boolean | MissionAirdrop | If enabled (1), will create a log about airdrops |
| Added | Boolean | Market | If enabled (1), will create logs about player transactions with the market |
| Added | Boolean | ATM | If enabled (1), will create logs about player transactions with the ATM |

To see the complete documentation about this file please [click on this link](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-LogsSettings)

## MapSettings.json

Do not touch this specific setting unless if you know what you are doing !

| Action | Type | Name | Description |
|--|--|--|--|
| Added | Integer | m_Version | This setting is used to tell the mod what version each files are running with and what is needed to be updated/added/removed |
| Added | Boolean | EnableHUDCompass | If enabled (1), the player will have a compass UI on the top of his screen |
| Added | Boolean | NeedCompassItemForHUDCompass | If enabled (1) the player will need a compass to see this UI |
| Added | Boolean | NeedGPSItemForHUDCompass |  If enabled (1) the player will need a GPS to see this UI |
| Added | Integer | CompassColor | You can enter a color code here to change the color of the compass UI for all the players on your server |

To see the complete documentation about this file please [click on this link](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-MapSettings)

## SocialMediaSettings.json

This new file will allow you to keep in one single place all the social links so you don't have to enter the same links over and over again everywhere.

| Action | Type | Name | Description |
|--|--|--|--|
| Added | Integer | m_Version | This setting is used to tell the mod what version each files are running with and what is needed to be updated/added/removed |
| Added | String | Discord | The link of your discord server |
| Added | String | Homepage | The link of your website |
| Added | String | Forums | The link of your forum |
| Added | String | YouTube | The link of your youtube channel |
| Added | String | Steam | The link of your steam page |
| Added | String | Twitter | The link of your twitter account |
| Added | String | Guilded | The link of your guilded page |

To see the complete documentation about this file please [click on this link](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-SocialMediaSettings)

## SpawnSettings.json

The starting gear settings have been changed so you can set also the quantity on spawned items now

| Action | Type | Name | Description |
|--|--|--|--|
| Added | Integer | m_Version | This setting is used to tell the mod what version each files are running with and what is needed to be updated/added/removed |
| Added | String | GearSlot (e.g. UpperGear) => ClassName | The classname you want to spawn |
| Added | Integer | GearSlot (e.g. UpperGear) => Quantity | The Quantity can be how full a bottle is, how many bullets, how many rags. It's meant for items with a quantity or a liquid. By default keep it to 1 if it doesn't have a quantity. |
| Added | Array | GearSlot (e.g. UpperGear) => Attachments | A list of classnames to spawn on the item as attachments |

```json
"StartingGear": {
        "EnableStartingGear": 1,
        "UseUpperGear": 1,
        "UsePantsGear": 0,
        "UseBackpackGear": 1,
        "UseVestGear": 0,
        "UsePrimaryWeapon": 0,
        "UseSecondaryWeapon": 0,
        "ApplyEnergySources": 1,
        "SetRandomHealth": 1,
        "UpperGear": [
            {
                "ClassName": "Rag",
                "Quantity": 4,
                "Attachments": []
            },
            {
                "ClassName": "StoneKnife",
                "Quantity": 1,
                "Attachments": []
            }
        ],
        "PantsGear": [],
        "BackpackGear": [
            {
                "ClassName": "AKM",
                "Quantity": 1,
                "Attachments": [
                    "AK_PlasticBttstck",
                    "AK_PlasticHndgrd"
                ]
            }
        ],
        "VestGear": [],
        "PrimaryWeapon": {},
        "SecondaryWeapon": {}
    },
```

And at the end of your file you will see this three new settings allowing you to choose how well feed and healthy the player will be when he will spawn.

| Action | Type | Name | Description |
|--|--|--|--|
| Added | Integer| SpawnHealthValue| (Max: 100) Player health with that a new player character starts |
| Added | Integer| SpawnEnergyValue| (Max: 7500) Player energy level with that a new player character starts |
| Added | Integer| SpawnWaterValue| (Max: 5000) Player water level with that a new player character starts |

To see the complete documentation about this file please [click on this link](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-SpawnSettings)
