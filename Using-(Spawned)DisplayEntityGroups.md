## Getting saved DisplayEntityGroups

```java
//Get a DisplayEntityGroup from an InputStream
DisplayEntityGroup groupFromStream = DisplayGroupManager.retrieve(InputStream);

//Get a DisplayEntityGroup from a File
DisplayEntityGroup groupFromFile = DisplayGroupManager.retrieve(File);

//Get a DisplayEntityGroup from a storage location (LOCAL, MONGODB, or MYSQL)
DisplayEntityGroup groupFromStorage = DisplayGroupManager.retrieve(LoadMethod.LOCAL, "groupTag");

//Get a DisplayEntityGroup stored in a plugin's resources
DisplayEntityGroup groupFromResources = DisplayGroupManager.retrieveFromResources(MyPlugin.getInstance(), "groupTag")
```

## Spawning DisplayEntityGroups (Get a SpawnedDisplayEntityGroup)
```java
//After getting your DisplayEntityGroup spawn it at a specified location (respects location direction)
DisplayEntityGroup savedGroup = DisplayGroupManager.retrieve(LoadMethod.MYSQL, "groupTag");
SpawnedDisplayEntityGroup spawnedGroup = savedGroup.spawn(Location, GroupSpawnedEvent.SpawnReason.CUSTOM);

//Now the SpawnedDisplayEntityGroup can be used for animations, used as entity equipment, or in whatever way you see fit
```
## Get a spawned SpawnedDisplayEntityGroup near a location
```java
//Get a GroupResult containing the nearest SpawnedDisplayEntityGroup within 7 blocks of location
GroupResult result = DisplayGroupManager.getSpawnedGroupNearLocation(location, 7);

//Get the SpawnedDisplayEntityGroup from the group result
SpawnedDisplayEntityGroup group = result.group();

//True if this group was already loaded/registered during this play session and hasn't been unregistered since
boolean wasAlreadyLoaded = result.alreadyLoaded();
```

## Unregister a SpawnedDisplayEntityGroup
```java
//Unregister a SpawnedDisplayEntityGroup and despawn it
spawnedGroup.unregister(true);

//Unregister a SpawnedDisplayEntityGroup without despawning it
spawnedGroup.unregister(false);
```