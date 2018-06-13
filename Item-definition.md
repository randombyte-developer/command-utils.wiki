If CommandUtils lets you specify an item, there are two ways how to do it:

1. Use the normal fully qualified item names:

```
minecraft:cookie
minecraft:stone

pixelmon:master_ball
```

2. Use a [ByteItems](https://ore.spongepowered.org/RandomByte/ByteItems) definition. You have to install ByteItems first.

Save an item using `/byteItems save <id>` and re-use it in the CommandUtils context. You can read more on the [ByteItems wiki](https://github.com/randombyte-developer/byte-items/wiki).

```
byte-items:test1
byte-items:vote-reward
```
