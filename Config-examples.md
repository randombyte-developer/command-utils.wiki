Just try them out and learn. If you need help, contact me at [my discord](https://discord.gg/ZHZ9Z8T).

If you want to use a `"`  quote in other quotes, you have to 'escape' it using a `\` backslash: `\"`

### Evaluating wealth

```
aliases {
  "wealth {0}" {
    commands=[
      "*cu execute if \"*cu has money {0} 12\" \"internal_wealth_1 {0}\"",
      "*cu execute if not \"*cu has money {0} 12\" \"*say {0} is broke!\""
    ]
    permission=""
  }
  "internal_wealth_1 {0}" {
    commands=[
      "*say {0} has a little money",
      "*cu execute if \"*cu has money {0} 25\" \"*say and even a bit more!\""
    ]
    permission=admin
  }
}

```