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
(name) | (default value) | (description) |
(name) | (default value) | (description) |
(name) | (default value) | (description) |
(name) | (default value) | (description) |
(name) | (default value) | (description) |
(name) | (default value) | (description) |

        MedievalFactions.getInstance().getConfig().addDefault("", );
        MedievalFactions.getInstance().getConfig().addDefault("", );
        MedievalFactions.getInstance().getConfig().addDefault("", );
        MedievalFactions.getInstance().getConfig().addDefault("", );
        MedievalFactions.getInstance().getConfig().addDefault("", );
        MedievalFactions.getInstance().getConfig().addDefault("nonMembersCanInteractWithDoors", false);
        MedievalFactions.getInstance().getConfig().addDefault("playersChatWithPrefixes", true);
        MedievalFactions.getInstance().getConfig().addDefault("maxClaimRadius", 3);
        MedievalFactions.getInstance().getConfig().addDefault("languageid", "en-us");
        MedievalFactions.getInstance().getConfig().addDefault("chatSharedInVassalageTrees", true);
        MedievalFactions.getInstance().getConfig().addDefault("allowAllyInteraction", false);
        MedievalFactions.getInstance().getConfig().addDefault("allowVassalageTreeInteraction", false);
        MedievalFactions.getInstance().getConfig().addDefault("factionChatColor", "gold");
        MedievalFactions.getInstance().getConfig().addDefault("territoryAlertPopUp", true);
        MedievalFactions.getInstance().getConfig().addDefault("territoryAlertColor", "white");
        MedievalFactions.getInstance().getConfig().addDefault("territoryIndicatorActionbar", true);
        MedievalFactions.getInstance().getConfig().addDefault("randomFactionAssignment", false);
        MedievalFactions.getInstance().getConfig().addDefault("allowNeutrality", false);
        MedievalFactions.getInstance().getConfig().addDefault("showPrefixesInFactionChat", false);
        MedievalFactions.getInstance().getConfig().addDefault("debugMode", false);