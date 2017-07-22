# ExecuteWhenOnline

- `commandUtils executeWhenOnline <player> <command...>`
- `cmdUtils executeWhenOnline <player> <command...>`
- `cu executeWhenOnline <player> <command...>`

Permission: `command-utils.execute-when-online`

This module allows you to execute commands automatically when a player that is currently offline joins the server again. This may be useful for lottery-like use cases, the selected winner is offline but still has to receive his prize. This example would look like this:

`cu executeWhenOnline KitCrafty *give $p minecraft:cookie 3`

`$p` gets replaced by the target, here `KitCrafty`. The `*` makes the command to be executed by the console which has all permissions.

If the player is online when `executeWhenOnline` is executed, the give command is executed right away. So you can wrap every command targeting a player in `executeWhenOnline` to be safe that the player is online.

The commands get executed in the order they were queued.