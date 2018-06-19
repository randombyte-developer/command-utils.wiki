`aliases.conf`:
```
aliases {
    backup {
        commands=[
            "*say Doing backup...",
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