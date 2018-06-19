This creates a backup command alias, which calls itself after 10m again. The alias has to be put into `execute-on-server-startup.conf` to make it start when the server boots up.

`aliases.conf`:
```
aliases {
    backup {
        commands=[
            "*say Doing backup...",
            "*backupPlugin startBackup"
            "*cu execute delayed 10m backup"
        ]
        permission="admin.backup"
    }
}
```

`execute-on-server-startup.conf`
```
commands=[
    "*backup"
]
```