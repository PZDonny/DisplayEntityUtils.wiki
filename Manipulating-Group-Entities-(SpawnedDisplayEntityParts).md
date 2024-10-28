**SpawnedDisplayEntityParts** are every individual entity within a **SpawnedDisplayEntityGroup**

Parts come in 4 types
- ``BLOCK`` *(Block Display)*
- ``ITEM`` *(Item Display)*
- ``TEXT`` *(Text Display)*
- ``INTERACTION`` *(Interaction Entity)*

## Getting the Parts of a SpawnedDisplayEntityGroup
```java
SpawnedDisplayEntityGroup group = yourMethodToGetAGroup();

//Get all SpawnedDisplayEntityParts within a group in the order they were added
SequencedCollection<SpawnedDisplayEntityPart> sequencedParts = group.getSpawnedParts();

//Get a list of parts by their part type, in this case this will get all Item Display parts
SpawnedDisplayEntityPart.PartType itemType = SpawnedDisplayEntityPart.PartType.ITEM;
List<SpawnedDisplayEntityPart> typeParts = group.getSpawnedParts(type);

//Get a list of all display entity parts (BLOCK, ITEM, TEXT)
List<SpawnedDisplayEntityPart> displayEntityParts = group.getSpawnedDisplayParts();

//Get a list of all parts with a specified part tag (a unique identifier that can be applied to multiple parts)
List<SpawnedDisplayEntityPart> taggedParts = getSpawnedParts("tag");

//Get a list of all parts containing at least one of the part tags in a given collection
List<SpawnedDisplayEntityPart> multipleTaggedParts = getSpawnedParts(List.of("tag1", "tag2"));
```

## Add/Remove a part to/from a group
```java
SpawnedDisplayEntityPart part = yourMethodToGetAPart();

//This removes a part from a group, still as a valid SpawnedDisplayEntityPart that can be readded later
part.removeFromGroup();

//This essentially deletes a SpawnedDisplayEntityPart that becomes invalid for later use, with the option of killing the actual part's entity
boolean killEntity = true;
part.remove(killEntity);

SpawnedDisplayEntityGroup group = yourMethodToGetAGroup();
//This re-adds a part to a group, however it also changes the part's uuid used for animations and identifying parts.
part.setGroup(group);

//This does the same thing as above
group.addSpawnedDisplayEntityPart(part);
```

## Translate Parts (Display and Interactions)
```java
SpawnedDisplayEntityPart part = yourMethodToGetAPart();

//Translate a part in a direction



```


