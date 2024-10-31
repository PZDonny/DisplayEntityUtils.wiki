**Requesting a saved model from BDEngine's Catalog is ONLY recommended for models that do not have any animations!**

**Animations on models imported this way are NOT guaranteed to work correctly**

## Requesting the and Spawning model
**You must know the ID of the model you want to request, before proceeding. Refer to [this](https://github.com/PZDonny/DisplayEntityUtils/wiki/Importing-a-model-from-BDEngine's-Catalog-(Block-Display-Place)) if you do not know how to find a model's ID**

### ***This method is somewhat hacky and is subject to change in the future, with a better implementation***

```java
int modelID = 920; //The ID of the model on BDPlace (This will be the model "Bamboo Bike" by DaftCraftYT)
Location location = yourMethodToGetALocation();
try{
    //GET request the model using BDEngine's API
    BDEngineModelResult result = BDEngineUtils.requestModel(modelID);

    //Spawn the model at a location NOT as a SpawnedDisplayEntityGroup
    //This should be called in loaded chunks to ensure the model spawns correctly
    result.spawn(location);

    //Get your model as a SpawnedDisplayEntityGroup, if needed
    float searchRange = 0.001f;

    //The number of commands determine how many SpawnedDisplayEntityGroups will be created
    if (result.getCommandCount() > 1){ //Will create more than one SpawnedDisplayEntityGroup

        //Get GroupResults of SpawnedDisplayEntityGroups within 0.001 blocks of the location (Which should be just the models just spawned
        //unless theres groups at the same location)
        List<GroupResult> results = DisplayGroupManager.getSpawnedGroupsNearLocation(location, searchRange, null);

        int resultCount = results.size();
        if (resultCount == 0){ //No groups found (Should not be possible)
            return;
        }

        SpawnedDisplayEntityGroups group = results.get(0).group(); //Get first group

        //Merge all parts of other groups created from the spawning into the first group
        for (int i = 1; i < resultcount; i++){
            GroupResult result = results.get(i);
            group.merge(result.group); //Merge
        }
        
        //Other groups will be merged into a single group and the model is now functional
        //as a SpawnedDisplayEntityGroup
    }


    else{ //Only one group
        GroupResult result = DisplayGroupManager.getSpawnedGroupNearLocation(location, searchRange, null);
        if (result == null || result.alreadyLoaded()){ //Group not found or group was already created (Not the group we're looking for)
            return;
        }
        SpawnedDisplayEntityGroup group = result.group(); //Get group
    }
}
catch (IOException e) {
    //your error handling
} catch (URISyntaxException e) {
    //your error handling
} catch (InterruptedException e) {
    //your error handling
}
```