# Getting Parts (Display/Interaction entities) of an `Active Group` and `Part Selection`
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
<br>


# Filtering Parts

## Create a `Part Selection` with a group's parts, for later filtering
```yml
set {_selection} to a new part selection from {_activegroup}
```

<br>

## Setting Filters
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

## Refresh/Reset/Remove a `Part Selection`
```yaml
#Update selected parts in the selection, after manually adding/removing parts to/from a group
refresh {_selection}

#Reset all applied filters
reset {_selection}

#Remove and unregister a `Part Selection` (this makes it unusable afterwards)
remove {_selection}
```