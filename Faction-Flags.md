# What are faction flags?
Faction flags are per-faction configuration options. They allow faction owners to customize the functionality of their factions.

# Where are faction flags found?
Faction flags can be viewed by typing /f flag list in game.

# How do I set a faction flag?
You can set a faction flag by typing /f flag set (flag) (value). Boolean flags take true or false.

# What colors are accepted as values?
The color flag takes a hex color code in the form #RRGGBB, for example #FF0000. Color names such as RED are not accepted.

# Faction Flag Descriptions
Name | Type | Default | Description | Notes
------------ | ------------- | ------------- | ------------- | ------------
alliesCanInteractWithLand | Boolean | false | When enabled, players in allied factions can interact with land claimed by the faction. | The default is set by `factions.defaults.flags.alliesCanInteractWithLand` in config.yml.
vassalageTreeCanInteractWithLand | Boolean | false | When enabled, players in factions in the faction's vassalage tree can interact with land claimed by the faction. | The default is set by `factions.defaults.flags.vassalageTreeCanInteractWithLand` in config.yml.
liegeChainCanInteractWithLand | Boolean | false | When enabled, players in the faction's liege chain (its liege, and that faction's liege, and so on) can interact with land claimed by the faction. | The default is set by `factions.defaults.flags.liegeChainCanInteractWithLand` in config.yml.
neutral | Boolean | false | When enabled, other factions cannot declare war on the faction or invoke it as an ally, and declaring independence between a neutral liege and vassal does not start a war. | Can only be set to true if `factions.allowNeutrality` is true in config.yml.
color | String (#RRGGBB) | random | The faction's colour. | The default is set by `factions.defaults.flags.color` in config.yml; "random" gives each new faction a random colour.
allowFriendlyFire | Boolean | false | When enabled, members can damage each other (including with splash potions and lingering clouds). Has no effect while `pvp.friendlyFire` is true, which allows friendly fire everywhere. | The default is set by `factions.defaults.flags.allowFriendlyFire` in config.yml.
acceptBonusPower | Boolean | true | When enabled, the faction counts any bonus power it has been given. | The default is set by `factions.defaults.flags.acceptBonusPower` in config.yml.
enableMobProtection | Boolean | false | When enabled, non-hostile mobs in the faction's territory are protected from attacks (melee and projectiles) by players who are not allowed to interact there. Hostile mobs are not protected. | The default is not in config.yml's default flags (it falls back to false).
protectVillagerTrade | Boolean | true | When enabled, villager trading in the faction's territory is restricted to players allowed to interact there (members, plus allies, vassals or lieges when the matching flags are on). | The default is set by `factions.defaults.flags.protectVillagerTrade` in config.yml.
allowMobGriefing | Boolean | true | When enabled, mobs can change blocks in the faction's territory. | The default is set by `factions.defaults.flags.allowMobGriefing` in config.yml.

A server can fix flags for every faction with `factions.forcedFlags` in config.yml; a forced flag cannot be changed with /f flag set. The color flag cannot be forced.
