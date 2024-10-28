## Useful Utilities
```java
Display displayEntity = yourMethodToGetADisplayEntity();
Interaction interactionEntity = yourMethodToGetAnInteractionEntity();
Location location = yourMethodToGetALocation();

//Get the location where the translated visible part of the display entity is
Location translatedLocation = DisplayUtils.getModelLocation(displayEntity);

//Pivot an Interaction entity around a location
double angleInDegrees = 45;
DisplayUtils.pivot(interactionEntity, location, angleInDegrees)
```