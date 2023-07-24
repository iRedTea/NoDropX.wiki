### Getting API class instance:

```java
NoDropAPI api = NoDropX.getAPI();
```

### API class methods:
Set no drop to item

```java
setNoDrop(@NotNull ItemStack item, boolean isNoDrop);
```

Check if item is no drop item

```java
isNoDrop(@NotNull ItemStack item);
```

Get no drop item stack

```java
ItemStack getNoDrop(@NotNull Material material, int amount);
```