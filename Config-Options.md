# What are faction flags?
Faction flags are per-faction configuration options. They allow server owners to customize the functionality of their factions.

# Faction Flag Descriptions
Name | Description | Notes
------------ | ------------- | ------------
(name) | (description) |
(name) | (description) |
(name) | (description) |

        MedievalFactions.getInstance().getConfig().addDefault("version", MedievalFactions.getInstance().getVersion());
        MedievalFactions.getInstance().getConfig().addDefault("initialMaxPowerLevel", 20);
        MedievalFactions.getInstance().getConfig().addDefault("initialPowerLevel", 5);
        MedievalFactions.getInstance().getConfig().addDefault("powerIncreaseAmount", 2);
        MedievalFactions.getInstance().getConfig().addDefault("mobsSpawnInFactionTerritory", false);
        MedievalFactions.getInstance().getConfig().addDefault("laddersPlaceableInEnemyFactionTerritory", true);
        MedievalFactions.getInstance().getConfig().addDefault("minutesBeforeInitialPowerIncrease", 30);
        MedievalFactions.getInstance().getConfig().addDefault("minutesBetweenPowerIncreases", 60);
        MedievalFactions.getInstance().getConfig().addDefault("warsRequiredForPVP", true);
        MedievalFactions.getInstance().getConfig().addDefault("factionOwnerMultiplier", 2.0);
        MedievalFactions.getInstance().getConfig().addDefault("officerPerMemberCount", 5);
        MedievalFactions.getInstance().getConfig().addDefault("factionOfficerMultiplier", 1.5);
        MedievalFactions.getInstance().getConfig().addDefault("powerDecreases", true);
        MedievalFactions.getInstance().getConfig().addDefault("minutesBetweenPowerDecreases", 1440);
        MedievalFactions.getInstance().getConfig().addDefault("minutesBeforePowerDecrease", 20160);
        MedievalFactions.getInstance().getConfig().addDefault("powerDecreaseAmount", 1);
        MedievalFactions.getInstance().getConfig().addDefault("factionMaxNameLength", 20);
        MedievalFactions.getInstance().getConfig().addDefault("factionMaxNumberGates", 5);
        MedievalFactions.getInstance().getConfig().addDefault("factionMaxGateArea", 64);
        MedievalFactions.getInstance().getConfig().addDefault("surroundedChunksProtected", true);
        MedievalFactions.getInstance().getConfig().addDefault("zeroPowerFactionsGetDisbanded", false);
        MedievalFactions.getInstance().getConfig().addDefault("vassalContributionPercentageMultiplier", 0.75);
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