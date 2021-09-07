# What are config options?
Config options allow server owners to customize the functionality of the plugin.

# Where are config options found?
Config options can be viewed by typing /mf config show [ 1 | 2 ] in game. Alternatively, they can be found in the config.yml file in the "MedievalFactions" folder located in your "plugins" folder.

# How do I set a config option?
You can set a config option by typing /mf config set (option) (value).

# Config Option Descriptions
Name | Default Value | Description | Notes
------------ | ------------- | ------------ | ------------
version | Current version | This cannot be changed in-game. |
initialMaxPowerLevel | 20 | The base max power level for players. |
initialPowerLevel | 5 | The initial power level for players. |
powerIncreaseAmount | 2 | How much power increases regularly. |
mobsSpawnInFactionTerritory | false | Controls whether or not hostile mobs spawn in faction territory. |
laddersPlaceableInEnemyFactionTerritory | true | Controls whether or not ladders are placeable in enemy territory. |
minutesBeforeInitialPowerIncrease | 30 | Number of minutes before the initial power increase. |
minutesBetweenPowerIncreases | 60 | Number of minutes between power increases. |
warsRequiredForPVP | true | Controls whether wars are required for PVP. |
factionOwnerMultiplier | 2.0 | How much should the max power of faction owners be multiplied by? |
officerPerMemberCount | 5 | How many officers you can have per number of members. |
factionOfficerMultiplier | 1.5 | How much should the max power of officers be multiplied by? |
powerDecreases | true | Controls whether or not power decreases over time. |
minutesBetweenPowerDecreases | 1440 | Number of minutes between power decreases. |
minutesBeforePowerDecrease | 20160 | Minutes before power begins to decrease. |
powerDecreaseAmount | 1 | How much power decreases by. |
factionMaxNameLength | 20 | Maximum number of characters in a faction name. |
factionMaxNumberGates | 5 | Maximum number of gates that a faction can have. |
factionMaxGateArea | 64 | Maximum gate size by area. |
surroundedChunksProtected | true | Whether or not chunks which are surrounded are protected from conquest. |
zeroPowerFactionsGetDisbanded | false | Controls whether or not powers get disbanded when they reach 0 power through a scheduled power decrease. |
vassalContributionPercentageMultiplier | 0.75 | How big should the power bonus be for lieges? |
nonMembersCanInteractWithDoors | false | Controls whether or not non-faction-members can interact with doors in claimed territory. |
playersChatWithPrefixes | true | Controls whether or not players chat with faction prefixes. |
maxClaimRadius | 3 | The maximum number a player can use with the /mf claim (number) command. |
languageid | en-us | The language ID of the translation you want to use, whether it be supported or unsupported. |
chatSharedInVassalageTrees | true | Whether or not chat is shared between the factions a faction's vassalage tree (the web of lieges and vassals) |
allowAllyInteraction | false | Whether or not allies can interact with claimed land by default. 
allowVassalageTreeInteraction | false | Whether or not factions in a vassalage tree can interact with each other's land by default. |
factionChatColor | gold | The color of faction chat by default. |
territoryAlertPopUp | true | Whether or not the territory alert pops up. |
territoryAlertColor | white | Color of the territory alert. |
territoryIndicatorActionbar | true | Whether or not the territory alert shows up in the action bar. |
randomFactionAssignment | false | When enabled, new players are randomly assigned to a faction. |
allowNeutrality | false | When enabled, factions can designate themselves as "neutral", making it impossible for them to participate in war. |
showPrefixesInFactionChat | false | Whether or not faction prefixes are shown in faction chat. |
debugMode | false | When enabled, debug messages will be printed. |