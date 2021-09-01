# What are faction flags?
Faction flags are per-faction configuration options. They allow server owners to customize the functionality of their factions.

# Faction Flag Descriptions
Name | Default Value | Description | Notes
------------ | ------------- | ------------ | ------------
version | Current version | (description) |
initialMaxPowerLevel | 20 | (description) |
initialPowerLevel | 5 | (description) |
powerIncreaseAmount | 2 | (description) |
mobsSpawnInFactionTerritory | false | (description) |
laddersPlaceableInEnemyFactionTerritory | true | (description) |
minutesBeforeInitialPowerIncrease | 30 | (description) |
minutesBetweenPowerIncreases | 60 | (description) |
warsRequiredForPVP | true | (description) |
factionOwnerMultiplier | 2.0 | (description) |
officerPerMemberCount | 5 | (description) |
factionOfficerMultiplier | 1.5 | (description) |
powerDecreases | true | (description) |
minutesBetweenPowerDecreases | 1440 | (description) |
minutesBeforePowerDecrease | 20160 | (description) |
powerDecreaseAmount | 1 | (description) |
factionMaxNameLength | 20 | (description) |
factionMaxNumberGates | 5 | (description) |
factionMaxGateArea | 64 | (description) |
surroundedChunksProtected | true | (description) |
zeroPowerFactionsGetDisbanded | false | (description) |
vassalContributionPercentageMultiplier | 0.75 | (description) |
nonMembersCanInteractWithDoors | false | (description) |
playersChatWithPrefixes | true | (description) |
maxClaimRadius | 3 | (description) |
languageid | en-us | (description) |
chatSharedInVassalageTrees | true | (description) |
allowAllyInteraction | false | (description) 
allowVassalageTreeInteraction | false | (description) |
factionChatColor | gold | (description) |
territoryAlertPopUp | true | (description) |
territoryAlertColor | white | (description) |
territoryIndicatorActionbar | true | (description) |
randomFactionAssignment | false | (description) |
allowNeutrality | false | (description) |
showPrefixesInFactionChat | false | (description) |
debugMode | false | (description) |

        MedievalFactions.getInstance().getConfig().addDefault("", );
        MedievalFactions.getInstance().getConfig().addDefault("", );
        MedievalFactions.getInstance().getConfig().addDefault("", );
        MedievalFactions.getInstance().getConfig().addDefault("", );
        MedievalFactions.getInstance().getConfig().addDefault("", );