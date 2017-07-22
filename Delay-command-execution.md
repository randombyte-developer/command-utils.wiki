# Delay command execution

- `commandUtils delay <duration> <command...>`
- `cmdUtils delay <duration> <command...>`
- `cu delay <duration> <command...>`

Permission: `command-utils.delay`

`duration` is specified [like described here](https://github.com/randombyte-developer/kosp/blob/master/InstructionsForPluginUsers.md#durations-).

Example: `cu delay 2s say This was delayed by 2 seconds!`

Note: This does not persist between server restarts! So delays of `1d` or more are not recommended.