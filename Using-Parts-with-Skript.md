> [!IMPORTANT]
> ### You should be familiar with [Part Filtering](https://github.com/PZDonny/DisplayEntityUtils/wiki/Selecting-Parts-and-Filtering).<br>
> - **A `Part Selection` is a collection of parts from your group.**<br>
> - **A `Part Filter` filters those parts by type, block, item, or part tags**

## Getting Active Parts (Display/Interaction entities) of an `Active Group` and `Part Selection`
```yaml
#Get parts of a group
set {_parts::*} to {_group}'s parts

#Get parts of a selection
set {_parts::*} to {_selection}'s parts

## Get SPAWNED part from a Display/Interaction entity that is in a group
set {_spawnedpart} to {_display}'s spawned part

## Get the entity of a SPAWNED part
set {_entity} to {_spawnedpart}'s spawned part entity
```


## Create a `Part Selection` containing parts from a group
```yml
set {_selection} to a new part selection from {_activegroup}
```

## Filtering the Selection's Parts
```yml
#Filter parts by their tag (Applies to all parts in selection)
add filter to {_selection} with tag "includedTag" and without tags "excludedTag1" and "excludedTag2"

#Filter parts by blocks (Applies to Block Displays in selection)
set block filter of {_selection} with stone
set block filter of {_selection} with tag contents of minecraft tag "impermeable" #Keep only glass in the filter

#Filter parts by item (Applies to Item Displays in selection)
set item filter of {_selection} without stick and iron sword #Keeps all item displays, except ones showing sticks and iron swords
set item filter of {_selection} with tag contents of minecraft tag "swords" #Keep only swords in the filter

#Filter parts by their type (inclusive)
set part type filter of {_selection} to parttype_text_display

#Filter parts by their type (exclusive)
set type filter of {_selection} to exclude parttype_block_display and parttype_item_display
```

## Refresh/Reset/Remove Part Selection
```yaml
#Update selected parts in the selection if parts are manually removed/added from a spawned group
refresh {_selection}

#Reset all filters applied on a selection
reset {_selection}

#Remove and unregister a selection (this makes it unusable afterwards)
remove {_selection}
```