### Adding depencencies
Gradle

```groovy
repositories {
    maven { url 'https://jitpack.io' }
}
dependencies {
    compileOnly 'com.github.iRedTea:NoDropX:1.0.1-SNAPSHOT'
}

```

Maven

```xml
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>


<dependency>
    <groupId>com.github.iRedTea</groupId>
    <artifactId>NoDropX</artifactId>
    <version>VERSION</version>
    <scope>provided</scope>
</dependency>
```

### Getting API class instance

```java
NoDropAPI api = NoDropX.getAPI();
```

### API class methods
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

Returns the slot numbers that no drop item with this material saves at death

```java
getCapacitySlots(Material material);
```

Set AllNoDrop status to item

```java
setAllNoDrop(@NotNull ItemStack item, boolean isAllNoDrop);
```

Check if item AllNoDrop

```java
isAllNoDrop(@NotNull ItemStack item);
```

Get allnodrop item stack

```java
ItemStack getAllNoDrop(@NotNull Material material, int amount);
```

### Events
[PlayerChangeNoDropEvent.java](https://github.com/iRedTea/NoDropX/blob/main/src/main/java/me/redtea/nodropx/api/event/PlayerChangeNoDropEvent.java) calls when no drop status of item changes by player<br>
[NoDropItemDropOnDeathEvent.java](https://github.com/iRedTea/NoDropX/blob/main/src/main/java/me/redtea/nodropx/api/event/NoDropItemDropOnDeathEvent.java) calls when player dies with no drop item in inventory<br>
[NoDropItemThrownEvent.java](https://github.com/iRedTea/NoDropX/blob/main/src/main/java/me/redtea/nodropx/api/event/NoDropItemThrownEvent.java) calls when player thrown out from inventory no drop item<br>

### StorageManipulator methods

Returns StorageManipulator of player

```java
api.getStorageManipulator(UUID);
```

Adds no drop item to player storage

```java
add(@NotNull ItemStack item);
```

Remove no drop item to player storage

```java
remove(@NotNull ItemStack item);
```

return items in storage

```java
all();
```