# ExecuteWhenOnline

This module allows you to execute commands automatically when a player that is currently offline joins the server again. This may be useful for lottery-like use cases, the selected winner is offline but still has to receive his prize. This example would look like this:

`cu executeWhenOnline KitCrafty *give KitCrafty minecraft:cookie 3`

If the player is online when `executeWhenOnline` is executed, the give command is executed right away. So you can wrap every command targeting a player in `executeWhenOnline` to be safe that the player is online.

The commands get executed in the order they were queued.