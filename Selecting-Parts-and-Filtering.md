A part selection is a collection of parts (Display and Interaction entities) in your selected group. Utilizing a filter in a part selection is a way to select only the parts you want to manipulate.

## Cycling through parts
Part Cycling allows you to individually select a part within your part selection

- Firstly, you should have a group selected
  - > See [Getting Started](https://github.com/PZDonny/DisplayEntityUtils/wiki/Getting-Started)
- To cycle through the parts use any of the following commands
  - `/mdis parts cycle first`
    > This cycles you to the first part in your selection
  - `/mdis parts cycle prev`
    > This cycles you back to a previous part
  - `/mdis parts cycle next`
    > This cycles you to the next part in your selection
  - `/mdis parts cycle last`
    > This cycles you to the last part in your selection

## Filtering (v2.6.2+)
### <ins>**Filtering Part Tags**</ins>
`/mdis parts filtertags <part-tags>`
- Example: `/mdis parts filtertags head,!eyes`
  > (This only selects parts with the tag head and excludes parts with the tag eyes)

### <ins>**Filtering Part Types**</ins>
`/mdis parts filtertypes <part-types>`
- Example 1: `/mdis parts filtertypes !block,text`
  > (This excludes Block Display and Text Display parts)
    
- Example 2: `/mdis parts filtertypes interaction,item,text`
  > (This includes ONLY Interaction, Item Display, and Text Display parts. It would be smarter to use "!block" instead)

### <ins>**Filtering Block Types (For Block Displays)**</ins>
`/mdis parts filterblocks <block-ids>`
- Example 1: `/mdis parts filterblocks !stone`
  > (This excludes stone blocks, and retains all other blocks)

- Example 2: `/mdis parts filterblocks lever,oak_log`
  > (This includes ONLY levers and oak logs. All other blocks will be excluded)

### <ins>**Filtering Item Types (For Item Displays)**</ins>
`/mdis parts filteritems <item-ids>`
- Example 1: `/mdis parts filteritems !stick,diamond_sword`
  > (This excludes sticks and diamond sword items, and retains all other items)

- Example 2: `/mdis parts filteritems iron_chestplate`
  > (This includes ONLY iron chestplates. All other items will be excluded) 