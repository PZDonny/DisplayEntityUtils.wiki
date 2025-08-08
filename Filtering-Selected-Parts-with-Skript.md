> [!IMPORTANT]
> ### You should be familiar with [Part Filtering](https://github.com/PZDonny/DisplayEntityUtils/wiki/Selecting-Parts-and-Filtering) before proceeding.<br>
> - **A `Part Selection` is a collection of parts from your group.**<br>
> - **A `Part Filter` filters those parts by type, block, item, or part tags**



### Create a `Part Selection` containing parts from a group
```yml
set {_selection} to a new spawned part selection from {_activegroup}
```

### Filtering parts included in the selection
```yml
#Filter parts by their tag (Applies to all parts in selection)
add filter to {_selection} with tag "includedTag" and without tags "excludedTag1" and "excludedTag2"

#Filter parts by blocks (Applies to Block Displays in selection)
set block filter of {_selection} with stone

#Filter parts by item (Applies to Item Displays in selection)
set item filter of {_selection} without stick and iron sword #Keeps all item displays, except ones showing sticks and iron swords

#Filter parts by their type (inclusive)
set part type filter of {_selection} to parttype_text_display

#Filter parts by their type (exclusive)
set type filter of {_selection} to exclude parttype_block_display and parttype_item_display
```

### Refresh/Reset/Remove Part Selection
```yaml
#Update selected parts in the selection if parts are manually removed/added from a spawned group
refresh {_selection}

#Reset all filters applied on a selection
reset {_selection}

#Remove and unregister a selection (this makes it unusable afterwards)
remove {_selection}
```