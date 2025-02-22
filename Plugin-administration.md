# Plugin administration

## Usage

Download the latest build [here](https://github.com/jamailun/UltimateSpellSystem/releases/latest), and put it in your `plugins/` folder.

Once your server restarted, the bukkit command `/pl` should display `UltimateSpellSystem` in green.

## Permissions

The permissions are really basic : to be allowed to manage spells, the permission `uss.admin` is required _(OP by default)_.

## Commands

All commands are under the `/uss` shortcut. Here's a list of sub-commands :

- `/uss reload` : Reload the configuration and the spells folder definition.
- `/uss list` : List all spells loaded by the plugin Spell Manager.
- `/uss purge` : Purge all spell-entities, summons and tasks running by the plugin.
- `/uss <enable | disable> <spell_id>` : Enable or disable a specific spell. Transient.
- `/uss cast <spell_id>` : Cast a spell on yourself. Use it to debug your spells.
- `/uss debug <spell_id>` : Print the AST of a spell.
- `/uss bind <spell_id> [one-time-usage]` : Bind a spell to your selected item in hand. It will modify its NBT to allow other players to cast it. The `one-time-usage` is a boolean. If set to `true`, the item will destroy after one usage.
- `/uss unbind <spell_id>` : Unbind the spell in the item currently in hand.
- `/uss bind-check <spell_id>` : Test if an item is bound to a spell.
