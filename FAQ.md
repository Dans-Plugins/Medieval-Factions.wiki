# Medieval Factions FAQ

## Medieval Factions 11 features
These answers cover features added in 11.0.0. The full, maintained FAQ is in the repository: [FAQ.md](https://github.com/Dans-Plugins/Medieval-Factions/blob/main/FAQ.md).

### Does a rivalry do anything? Do I need one before declaring war?
A rivalry (`/f rival <faction>`) is for show only. It is listed under "Rivals" in `/f info` and both factions are told, but it does not change war, PvP, territory protection or power. You do **not** need a rivalry to declare war. A rivalry is one-sided, cannot be named against a mutual ally, and needs the same role permission as declaring war (`DECLARE_WAR`). `factions.minimumRivalryHours` sets how long a rivalry must last before `/f unrival` can end it. [More](https://github.com/Dans-Plugins/Medieval-Factions/blob/main/FAQ.md#rivalry)

### Can players respawn at their faction home?
Yes. Set `factions.respawnAtFactionHome: true`. Players who die respawn at their faction home. A bed or respawn anchor still takes priority, leaving the End is not affected, and players whose faction has no home respawn as usual. [More](https://github.com/Dans-Plugins/Medieval-Factions/blob/main/FAQ.md#faction-home-and-respawning)

### Can dying be the only way to reach the faction home?
Yes. Turn on `factions.respawnAtFactionHome`, then take away the `mf.home` permission in your permissions plugin (for example, negate it in LuckPerms). `/f home` is then refused, but the respawn does not check `mf.home`, so players still respawn at home. Use `mf.home` rather than the `GO_HOME` role permission, since each faction's owner controls its own role permissions. [More](https://github.com/Dans-Plugins/Medieval-Factions/blob/main/FAQ.md#can-dying-be-the-only-way-to-reach-the-faction-home)

### Do locked areas replace block locks?
No. Block locks (`/f lock`) protect single blocks and still work. Locked areas (`/f area`) protect a whole box of blocks: inside it, only the players and roles you list may place, break or use blocks. A player listed on a locked chest inside an area can still open that chest. [More](https://github.com/Dans-Plugins/Medieval-Factions/blob/main/FAQ.md#do-locked-areas-replace-block-locks)

### How do I set up a locked area? Do the corners snap to chunks?
Stand on one corner and run `/f area pos1`, then stand on the opposite corner and run `/f area pos2`, then `/f area create <name>`. Corners are the exact blocks you stand on and do not snap to chunk borders. Height counts: the area covers only the Y levels between the two corners, so include the floor and ceiling. Every chunk the area touches must be claimed by your faction. [More](https://github.com/Dans-Plugins/Medieval-Factions/blob/main/FAQ.md#do-area-corners-snap-to-chunk-boundaries)

### Can different areas let in different roles? Can I have more than one?
Yes to both. Each area has its own access list: `/f area add <area> <player>` or `/f area add <area> role <role>`, and `remove` the same way. A faction can have as many areas as it needs, each with its own name. Roles with the `MANAGE_LOCKED_AREAS` permission (by default, any role that can claim land) are never refused. [More](https://github.com/Dans-Plugins/Medieval-Factions/blob/main/FAQ.md#can-different-areas-let-in-different-roles)

### How do I remove a locked area I no longer need?
`/f area delete <name>`. `/f area list` shows every area with its corners and who has access. [More](https://github.com/Dans-Plugins/Medieval-Factions/blob/main/FAQ.md#how-do-i-remove-a-locked-area-i-no-longer-need)

---

## Other common questions
The answers below were checked against Medieval Factions 11. For anything not covered here, see the [repository FAQ](https://github.com/Dans-Plugins/Medieval-Factions/blob/main/FAQ.md), the [Commands Reference](https://github.com/Dans-Plugins/Medieval-Factions/blob/main/COMMANDS.md) and the [Configuration Guide](https://github.com/Dans-Plugins/Medieval-Factions/blob/main/CONFIG.md).

## What is this?
Medieval Factions is a system of mechanics that allows for the simulation of sovereign nations. Players can create nations, claim territory, engage in warfare or politics, write laws or hold dueling tournaments, and generally are able to attempt to recreate society somewhat.

## What is a faction?
In this plugin, a faction is considered a **feudal nation** and a nation is considered a **diplomatic, lawful group** of players. Factions are feudal because they can be vassals or lieges, they are diplomatic because they can have allies and enemies, and they are lawful because they can have laws.

## How do I transfer ownership of my faction to another player?
Use `/f role set <player> Owner` to give them the Owner role, then set your own role to something else the same way (`/f role set <your name> <role>`). Setting a role needs the `SET_MEMBER_ROLE` faction permission for both the role the player holds now and the new role.

## How do I claim land? How do I claim more?
Use `/f claim`. With `factions.limitLand` on (the default), a faction can only claim as many chunks as its total power allows, and a role needs the `CLAIM` permission (by default only the Owner has it). To get more power, see the next question.

## How do I get more power?
Power is gained by staying online (it rises on each scheduled power update, up to `players.maxPower`) and by killing other players (`players.powerGainedOnKill`). It is lost by dying, by being offline for a long time and by inactivity. The limits and rates are the `players.*` options in `config.yml`.

## How do I conquer land from another faction?
Only during a war, and only when the owner's power is no more than the number of chunks it would still hold afterwards. A faction's power can be lowered by killing its members. Then claim the chunk with `/f claim`. See the "Claiming land" notes in the [User Guide](https://github.com/Dans-Plugins/Medieval-Factions/blob/main/USER_GUIDE.md).

## How do I remove a faction?
A faction's owner can use `/f disband` once they are the only member left. Admins with `mf.disband.others` can use `/f disband <faction name>` to remove any faction.

## Why isn't the force command working?
There is no separate force command. Admin overrides are `mf.force.*` permissions on the normal commands, which then accept a faction name, for example `/f set name <faction> <new name>`. See [COMMANDS.md](https://github.com/Dans-Plugins/Medieval-Factions/blob/main/COMMANDS.md).

## Does MF have economic mechanics?
The base plugin has none. The [Currencies](https://github.com/Dans-Plugins/Currencies) add-on adds them (use Currencies 3.0.0 or later).

## Where are config options found, and how do I change one?
In `plugins/MedievalFactions/config.yml`. Edit the file and restart the server. There is no in-game config command. Every option is described in [CONFIG.md](https://github.com/Dans-Plugins/Medieval-Factions/blob/main/CONFIG.md).

## How do I change the language of the plugin?
Set the `language` option in `config.yml` (for example `en-US`, `en-GB`, `fr-FR`, `de-DE` or `pt-BR`) and restart.

## How do I use a translation that isn't supported?
Start the server once so that the `lang` folder is created in `plugins/MedievalFactions`. Copy `lang_en_US.properties` to `lang_<language>_<COUNTRY>.properties` (for example `lang_es_ES.properties`), translate the values and set `language` to the matching tag (`es-ES`). Missing keys fall back to the built-in files.

## What are faction flags?
Faction flags are per-faction options. They allow server owners to customize the functionality of their factions. See [Faction Flags](Faction-Flags).

## How do I see and set faction flags?
`/f flag list` shows the flags and their values, and `/f flag set <flag> <value>` changes one.

## Does Medieval Factions involve chat formatting?
Yes: faction prefixes and faction chat (`/f chat`). Prefixes can be turned off with `chat.enableDefaultChatFormatting: false` in `config.yml`.

## How do I use the Dynmap features?
Install [Dynmap](https://www.spigotmc.org/resources/dynmap.274/). Claims then show on the map automatically (`dynmap.enableDynmapIntegration` in `config.yml`). The `dynmap.*` options choose what is shown in a territory's pop-up (members, vassals, allies, power and so on).

### Aternos Users
As far as I know, Aternos does not offer Dynmap. Please let me know if this changes.

## Can you disable faction protections?
There is no single on/off switch. Protections follow the faction flags and the `wilderness.*` options. Setting `factions.allowBuildingEverywhere: true` lets anyone place and break blocks anywhere. See [CONFIG.md](https://github.com/Dans-Plugins/Medieval-Factions/blob/main/CONFIG.md#factionsallowbuildingeverywhere).

## How do I change the color of my territory on the Dynmap?
Set the `color` faction flag to a hex color: `/f flag set color #ff8800`.

## How do you make another faction your vassal?
Offer vassalization with `/f vassalize <faction>` (also `/f vassalage offer <faction>`).

## What happens when a faction declares independence from their liege?
When a faction declares independence (`/f declareindependence`), it is breaking its contract with its liege. Immediately afterwards they are at war with their prior liege, who can then call on its allies to join the war.
