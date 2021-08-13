### Please remember to update your server settings after each update!

This update is introducing new mods, please read this flowchart and update the required mods based on what you are using and will need

![](https://cdn.discordapp.com/attachments/727960923532296303/875168896301281321/Dayz_Expansion_Setups.png)

If you are using only the Vehicle Package, no new mods are required *

# Update 1.6.2

You can download the server setting files from this link : 

https://github.com/ExpansionModTeam/DayZ-Expansion-Settings

You can see all the changes in the server settings with this link: 

UNAVAILABLE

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
			},
			{
				"RuleParagraph": "1.3.",
				"RuleText": "Decisions of the team members, both the supporter and the admin are to be accepted without discussion."
			},
			{
				"RuleParagraph": "1.4.",
				"RuleText": "Provocations and toxic behavior will not be tolerated and punished! Be friendly to fellow players and your team, both in chat and in voice!"
			},
			{
				"RuleParagraph": "1.5.",
				"RuleText": "The use of external programs, scripts and cheats is not tolerated and is punished with a permanent exclusion."
			}
		]
	},
	{
		"CategoryName": "Base Raiding",
		"Rules": [
			{
				"RuleParagraph": "1.1.",
				"RuleText": "Logging in/out inside enemy bases is strictly prohibited."
			},
			{
				"RuleParagraph": "1.2.",
				"RuleText": "Gaining any type of advantage by seeing through walls in any way is strictly forbidden. If we find out you have been doing this, the ban length will be at least 7 days."
			},
			{
				"RuleParagraph": "1.3.",
				"RuleText": "Base conquering is not allowed (for example putting a new code on another base)."
			},
			{
				"RuleParagraph": "1.4.",
				"RuleText": "Ramming into bases with vehicles is not allowed."
			},
			{
				"RuleParagraph": "1.5.",
				"RuleText": "You are not allowed to use the Wicked RV to boost into bases."
			},
			{
				"RuleParagraph": "1.6.",
				"RuleText": "Glitching through a window is not allowed. If the window is big enough that you can jump through it, then it does not count as glitching. Always ask an admin if you’re uncertain about a specific window."
			},
			{
				"RuleParagraph": "1.7.",
				"RuleText": "Raiding needs to be done in a realistic way. No item stacking, floating objects, dismantling through walls or objects etc..."
			},
			{
				"RuleParagraph": "1.8.",
				"RuleText": "You are only allowed to prop climb into unsecured bases with ONE item/object OR(!) ONE player boost. Cars count as an item/object. "
			},
			{
				"RuleParagraph": "1.9.",
				"RuleText": "You are not allowed to build to get into bases. "
			},
			{
				"RuleParagraph": "1.10.",
				"RuleText": "We have a no-refund policy when it comes to Explosives. They are buggy sometimes but if you want tips feel free to make a ticket and ask an admin. "
			},
			{
				"RuleParagraph": "1.11.",
				"RuleText": "You are not allowed to use Planks or Lumber to boost. Violating this rule will result in severe punishment!"
			}
		]
	},
	{
		"CategoryName": "Basebuilding",
		"Rules": [
			{
				"RuleParagraph": "1.1.",
				"RuleText": "You are not allowed to build close to any military base minimal distances: Blue zone: 300m, Purple zone: 450m, Red zone: 700m. Distance is counted from military borders to closest base part (wall,floor…). There is a map available on the google document (check Discord)"
			},
			{
				"RuleParagraph": "1.2.",
				"RuleText": "You are not allowed to build close to spawn points - the minimum distance is 500m."
			},
			{
				"RuleParagraph": "1.3.",
				"RuleText": "You are allowed to play with anyone in a group, however you are only allowed one base within 2000 meters. There can be exceptions to this rule, e.g. if it happens unintentionally."
			},
			{
				"RuleParagraph": "1.4.",
				"RuleText": "Floating bases are not allowed. Rule 6 always applies."
			},
			{
				"RuleParagraph": "1.5.",
				"RuleText": "If you set up a trade with another player, you are not allowed to scam them. We encourage you to use our Discord to trade with other people, since if you use Global Chat in the game, it’s possible for someone else to intercept the trade."
			},
			{
				"RuleParagraph": "1.6.",
				"RuleText": "No floating bridges and overhanging sections longer than 1 floors in length. Only building the wall base isn’t enough to connect to the ground, it has to be full walls."
			},
			{
				"RuleParagraph": "1.7.",
				"RuleText": "Maximum build height is 5.5 floors. We recommend building no more than 5 floors, as it can be tricky to determine exactly how much 5.5 is, and part of the base may need to be removed. Regardless of where you build your base, the height will be counted from the ground level in ALL cases. (Buildings included.)"
			},
			{
				"RuleParagraph": "1.8.",
				"RuleText": "Road Blocking is not allowed(base bridges over roads are allowed)."
			},
			{
				"RuleParagraph": "1.9.",
				"RuleText": "No blocking of wooden pile spawns or wells."
			},
			{
				"RuleParagraph": "1.10.",
				"RuleText": "Walls must be at least a half floor length apart."
			},
			{
				"RuleParagraph": "1.11.",
				"RuleText": "Every base has to be raidable."
			},
			{
				"RuleParagraph": "1.12.",
				"RuleText": "MAX 5 “normal” cars (Gulf, Skoda, Lada, Volga, Uaz, BMW) MAX 1 Truck. MAX 1 Bus. You are required to cover your cars with tarp or camo-net. Uncovered cars will be removed by the authorities."
			},
			{
				"RuleParagraph": "1.13.",
				"RuleText": "Do not block main buildings such as police stations, hospitals (fire stations are allowed)."
			},
			{
				"RuleParagraph": "1.14.",
				"RuleText": "Be careful that people don’t steal your stuff from outside base walls, e.g. SeaChests being taken from the outside if they’re too close to the wall. Own responsibility."
			},
			{
				"RuleParagraph": "1.15.",
				"RuleText": "No stacking the same size tents into each other I.e. large tent within a large tent. You may place smaller tents within larger tents. You may place a locked gate outside of a tent."
			},
			{
				"RuleParagraph": "1.17.",
				"RuleText": "Base entrance blocking is not allowed with any object other than wall or floor. When being raided, it is illegal to block breached walls with tents, cars etc."
			}
		]
	},
	{
		"CategoryName": "General",
		"Rules": [
			{
				"RuleParagraph": "1.1.",
				"RuleText": "No Hacking, Exploiting, Duping, Loot cycling and glitching"
			},
			{
				"RuleParagraph": "1.2.",
				"RuleText": "No Ban Evasion (Any attempt to avoid ban will result in permanent ban!"
			},
			{
				"RuleParagraph": "1.3.",
				"RuleText": "No Spawn camping"
			},
			{
				"RuleParagraph": "1.4.",
				"RuleText": "No Fresh spawn killing (Don’t kill players that possess no greater weapon than a stone knife, within 100 meters of the spawn point with a gun, unless they attack first.)"
			},
			{
				"RuleParagraph": "1.5.",
				"RuleText": "You are not allowed to give detailed call outs of players/base locations in side-chat."
			},
			{
				"RuleParagraph": "1.6.",
				"RuleText": "No Advertising"
			},
			{
				"RuleParagraph": "1.7.",
				"RuleText": "No Combat-Logging. Wait at least 5 mins after interacting with another player! If you are trapped in a house, surrounded by enemies that know you are in there, wait at least 10 minutes. This does not apply to your own base."
			},
			{
				"RuleParagraph": "1.8.",
				"RuleText": "Global Chat (that blue one) English only"
			},
			{
				"RuleParagraph": "1.9.",
				"RuleText": "Personal abuse, obscene, harassing, threatening, hateful, discriminatory or defamatory remarks of any nature won't be tolerated-This includes racial, sexual, homophobic or cultural slurs, even in the context of a joke/meme."
			},
			{
				"RuleParagraph": "1.10.",
				"RuleText": "No alternative accounts! If you use an alternative account, staff reserve the right to ban you for a number of days/weeks depending on the severity of use."
			},	
			{
				"RuleParagraph": "1.11.",
				"RuleText": "Driving vehicles is at your own risk! Due to vehicles being incredibly unreliable do not expect a refund if one decides to break during use. Parking vehicles near objects or placed items can flip vehicles after restart so be careful! Also disappeared/ flipped vehicles won't be refunded."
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
| Added | Boolean | Safezone | DESCRIPTION |
| Added | Boolean | VehicleCarKey | DESCRIPTION |
| Added | Boolean | VehicleTowing | DESCRIPTION |
| Added | Boolean | VehicleLockPicking | DESCRIPTION |
| Added | Boolean | BaseBuildingRaiding | DESCRIPTION |
| Added | Boolean | CodeLockRaiding | DESCRIPTION |
| Added | Boolean | Territory | DESCRIPTION |
| Added | Boolean | Killfeed | DESCRIPTION |
| Added | Boolean | Party | DESCRIPTION |
| Added | Boolean | Chat | DESCRIPTION |
| Added | Boolean | AdminTools | DESCRIPTION |
| Added | Boolean | SpawnSelection | DESCRIPTION |
| Added | Boolean | MissionAirdrop | DESCRIPTION |
| Added | Boolean | Market | DESCRIPTION |
| Added | Boolean | ATM | DESCRIPTION |

To see the complete documentation about this file please [click on this link](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-LogsSettings)

## MapSettings.json

Do not touch this specific setting unless if you know what you are doing !

| Action | Type | Name | Description |
|--|--|--|--|
| Added | Integer | m_Version | This setting is used to tell the mod what version each files are running with and what is needed to be updated/added/removed |
| Added | Boolean | EnableHUDCompass | DESCRIPTION |
| Added | Boolean | NeedCompassItemForHUDCompass | DESCRIPTION |
| Added | Boolean | NeedGPSItemForHUDCompass | DESCRIPTION |
| Added | Integer | CompassColor | DESCRIPTION |

To see the complete documentation about this file please [click on this link](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-MapSettings)

## SpawnSettings.json

The starting gear settings have been changed so you can set also the quantity on spawned items now:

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
                "Quantity": 1,
                "Attachments": []
            },
            {
                "ClassName": "StoneKnife",
                "Quantity": 1,
                "Attachments": []
            },
            {
                "ClassName": "Apple",
                "Quantity": 1,
                "Attachments": []
            }
        ],
        "PantsGear": [],
        "BackpackGear": [
            {
                "ClassName": "SpaghettiCan",
                "Quantity": 1,
                "Attachments": []
            },
            {
                "ClassName": "BakedBeansCan",
                "Quantity": 1,
                "Attachments": []
            },
            {
                "ClassName": "Chemlight_White",
                "Quantity": 1,
                "Attachments": []
            },
            {
                "ClassName": "ExpansionGoldBar",
                "Quantity": 3,
                "Attachments": []
            }
        ],
        "VestGear": [],
        "PrimaryWeapon": {},
        "SecondaryWeapon": {}
    },
```


Do not touch this specific setting unless if you know what you are doing !

| Action | Type | Name | Description |
|--|--|--|--|
| Added | Integer | m_Version | This setting is used to tell the mod what version each files are running with and what is needed to be updated/added/removed |
| Added | Integer| SpawnHealthValue| (Max: 100) Player health with that a new player character starts |
| Added | Integer| SpawnEnergyValue| (Max: 7500) Player energy level with that a new player character starts |
| Added | Integer| SpawnWaterValue| (Max: 5000) Player water level with that a new player character starts |
