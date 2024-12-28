## DisplayUtils
**DisplayUtils** is a utility class that allows for quickly manipulating display/interaction entities, that ***don't*** have to be part of a group

### Get translated location of a Display/Interaction Entity
```java
//Get the location of where the visible model of a display entity is
Location translatedDisplayLocation = DisplayUtils.getModelLocation(displayEntity);

//Get the translation vector of a Interaction entity relative to the Interaction's group
//This will return null if the Interaction entity is not in a SpawnedDisplayEntityGroup
Vector translationVector = DisplayUtils.getInteractionTranslation(interactionEntity);

```

### Pivot an Interaction Entity around a location
```java
double angleInDegrees = 45;
DisplayUtils.pivot(interactionEntity, location, angleInDegrees)
```

### Check Entity Part/Group tags
```java
//Check if this entity has the provided part tag stored
boolean hasPartTag = DisplayUtils.hasPartTag(entity, partTag);

//Check if this entity's group has the provided group tag
boolean isGroupTag = DisplayUtils.isGroupTag(entity, groupTag);
```

### Check if SpawnedDisplayEntityPart is within a loaded chunk
```java
//Transformations cannot be applied to Display Entities outside of unloaded chunks without the potential for errors to occur.

//While this is handled internally within DisplayEntityUtils, this is still good to know when using methods ouside of 
//DisplayEntityUtils that changes Display Entity transformations.

SpawnedDisplayEntityPart part = yourMethodToGetASpawnedDisplayEntityPart();
boolean isChunkLoaded = DisplayUtils.isInLoadedChunk(part);
```