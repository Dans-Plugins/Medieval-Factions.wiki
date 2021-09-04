# Download
Right now, the API is only available in v4.2.2-alpha-1, which can be downloaded [here](https://github.com/dmccoystephenson/Medieval-Factions/releases/tag/v4.2.2-alpha-1).

# Location
The location of the primary class for the API is "src/main/java/dansplugins/factionsystem/externalapi/MedievalFactionsAPI.java".

# Currently Possible
- Getting a faction by name or player.
- Getting the name of a faction.
- Getting the owner of a faction.
- Checking if a player is a member of a faction.
- Checking if a player is an officer of a faction.
- Forcing a player to leave faction chat.
- Cancelling occurrences of claiming, creating, disbanding, joining, kicking, leaving, renaming, and wars starting or ending.

# Classes
## General
- MedievalFactionsAPI
- MF_Faction

## Events
- FactionClaimEvent
- FactionCreateEvent
- FactionDisbandEvent
- FactionJoinEvent
- FactionKickEvent
- FactionLeaveEvent
- FactionRenameEvent
- FactionWarEndEvent
- FactionWarStartEvent