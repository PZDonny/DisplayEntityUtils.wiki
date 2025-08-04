## Cycling through parts (Select a part in your selected group)
> [!IMPORTANT]
> You should already have a group selected before proceeding
> - See [Getting Started](https://github.com/PZDonny/DisplayEntityUtils/wiki/Getting-Started)

### Part Cycling allows you to individually select a part (Display/Interaction Entity) in your selected group.
  - #### Cycle to First Part → `/mdis parts cycle first`
  - #### Cycle to Previous Part → `/mdis parts cycle prev`
  - #### Cycle to Next Part → `/mdis parts cycle next`
  - #### Cycle to Last Part → `/mdis parts cycle last`

## Filtering Selectable Parts (v2.6.2+)
### <u>**Filter by Part Tags** → `/mdis parts filtertags <part-tags>`</u>

- Example: `/mdis parts filtertags head,!eyes`
  > This only selects parts with the tag `head` and excludes parts with the tag `eyes`

### <u>**Filter by Part Types** → `/mdis parts filtertypes <part-types>`</u>
- Exclusion Example: `/mdis parts filtertypes !block,text` (Excludes Block Displays, and Text Displays)
- Inclusion Example: `/mdis parts filtertypes interaction,item,text` (Includes Interactions, Item Displays, and Text Displays)

### <u>**Filter by Block Types (For Block Displays)** → `/mdis parts filterblocks <block-ids>`</u>
- Exclusion Example: `/mdis parts filterblocks !stone`
- Inclusion Example: `/mdis parts filterblocks lever,oak_log`

### <u>**Filter by Item Types (For Item Displays)** → `/mdis parts filteritems <item-ids>`</u>
- Exclusion Example: `/mdis parts filteritems !stick,diamond_sword`
- Inclusion Example: `/mdis parts filteritems iron_chestplate`

### <u>**Reresh Filter** → `/mdis parts refresh`</u>
- This should only be done if a filter is not producing expected results

### <u>**Reset Filter** → `/mdis parts reset`</u>