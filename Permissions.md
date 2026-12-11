# Permissions
Medieval Factions 11 has well over a hundred permission nodes, so this page no longer lists them one by one. Use these instead:

* [COMMANDS.md](https://github.com/Dans-Plugins/Medieval-Factions/blob/main/COMMANDS.md) lists every command with its permission node and default, and has a section on permission groups (player, admin and force permissions).
* [plugin.yml](https://github.com/Dans-Plugins/Medieval-Factions/blob/main/src/main/resources/plugin.yml) is the full list of nodes, with descriptions and defaults.

In short:
* Most nodes (for example `mf.create`, `mf.claim`, `mf.invite`) default to `true`, so every player has them.
* Admin nodes default to `op`: `mf.admin`, `mf.bypass`, `mf.disband.others`, `mf.power.set`, `mf.approve`, `mf.relationship.view`/`add`/`remove`, and the `mf.force.*` nodes.
* `mf.admin` includes `mf.force.*`, `mf.bypass`, `mf.relationship.view`/`add`/`remove`, `mf.power.set`, `mf.power.fixed`, `mf.admin.create`, `mf.admin.setleader`, `mf.approve`, `mf.migrate`, `mf.addons` and `mf.updatenotice`.
* Inside a faction, what each member can do is also controlled by faction role permissions (`/f role setpermission`), separately from these server permissions.
