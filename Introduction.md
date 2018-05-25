# Introduction

This page will help you to understand the basic structure of the plugin.

### Aliases

Aliases are basically new, user-defined commands. For example, an alias can trigger the `/give` and `/say` command. This looks like this in the config:

```
"giveMeCookies" {
  commands = [
    "*give %player% minecraft:cookie 3",
    "*say %player% is hungry and just got three cookies!"
  ]
}
```