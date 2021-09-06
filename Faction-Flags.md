# What are faction flags?
Faction flags are per-faction configuration options. They allow faction owners to customize the functionality of their factions.

# Where are faction flags found?
Faction flags can be viewed by typing /mf flags show in game.

# How do I set a faction flag?
You can set a faction flag by typing /mf flags set (flag) (value).

# Faction Flag Descriptions
Name | Description | Notes
------------ | ------------- | ------------
mustBeOfficerToManageLand | When enabled, a player must be an officer to claim and unclaim land. |  
mustBeOfficerToInviteOthers | When enabled, a player must be an officer to invite other players to the faction. | 
alliesCanInteractWithLand | When enabled, players in allied factions can interact with land claimed by the faction. | The default value of this faction flag is dependent on an associated config option. 
vassalageTreeCanInteractWithLand | When enabled, players in factions in the faction's vassalage tree can interact with land claimed by the faction. | The default value of this faction flag is dependent on an associated config option. 
neutral | When enabled, the faction is prevented from declaring war and protected from being declared war on. | This faction flag is only available if an associated config option is enabled.
dynmapTerritoryColor | Color of claimed land on the Dynmap. |
territoryAlertColor | Color of territory alert. |
prefixColor | Color of faction chat prefix. | This faction flag is only available if the "playersChatWithPrefixes" config option is set to true.