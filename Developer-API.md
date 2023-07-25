### Adding depencencies:
Gradle

```groovy
repositories {
    maven { url 'https://jitpack.io' }
}
dependencies {
    compileOnly 'com.github.iRedTea:NoDropX:VERSION'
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