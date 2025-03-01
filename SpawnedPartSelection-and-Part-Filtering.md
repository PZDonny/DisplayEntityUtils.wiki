**SpawnedPartSelection**s are a collection of parts from a SpawnedDisplayEntityGroup. These parts can be filtered down to their tag, part type, block type, or item type.

## Getting a SpawnedPartSelection
```java
SpawnedDisplayEntityGroup group = yourMethodToGetAGroup();

//Create a selection that contains ALL of the parts from a SpawnedDisplayEntityGroup
SpawnedPartSelection selection = new SpawnedPartSelection(group);

//Create a selection that contains ALL parts with the tag "myTag"
SpawnedPartSelection selection = new SpawnedPartSelection(group, "myTag");

//Create a selection using a PartFilter (discussed in the next section)
PartFilter partFilter = new PartFilter();
SpawnedPartSelection selection = new SpawnedPartSelection(group, partFilter);
```

## Filtering Parts (2.6.2+)
To filter parts, we want to use a PartFilter
```java
PartFilter partFilter = new PartFilter()

//Include a part tag to be filtered
partFilter.includePartTag("includeThisTag");

//Exclude a part tag to be filtered
//If no tag has been included in the filter, then all parts will be selected except for ones with the tag "excludeThisTag"
partFilter.excludePartTag("excludeThisTag");

//Set the part types that will be filtered (included)
partFilter.setPartTypes(PartType.BLOCK, PartType.ITEM);

//Filter Blocks
Collection<BlockType> blocks = yourMethodToGetYourBlockTypes();
boolean includeBlocksInFilter = true;
partFilter.setBlockTypes(blocks, includeBlocksInFilter);

//Filter Items
Collection<ItemType> itmes = yourMethodToGetYourItemTypes();
boolean includeItemsInFilter = false;
partFilter.setItemTypes(blocks, includeItemsInFilter);

//Now, only parts with the tag "includeThisTag", without "excludeThisTag", with the part types of BLOCK and ITEM, and with the specified blocks and
//items, will be filtered in a SpawnedPartSelection
```

## Apply a PartFilter (2.6.2+)
```java
//Apply to a selection
boolean reset = false; //Reset the filters already applied to the selection, instead of adding to it
selection.applyFilter(filter, reset)

//Create a SpawnedPartSelection from this filter
SpawnedDisplayEntityGroup group = yourMethodToGetAGroup();
SpawnedPartSelection selection = partFilter.toSpawnedPartSelection(group);
```

## Unfilter (2.6.2+)
Unfiltering removes a filter type from a selection
```java
boolean refresh = true; //Whether the parts in the selection should be updated after the filter change
selection.unfilter(FilterType.PART_TYPE, refresh);
```