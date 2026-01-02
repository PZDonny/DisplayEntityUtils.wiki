## Select an individual entity
### Selecting Non-Displays
- Use `/deu parts select -target` to select non-display entities (Interaction, Mannequin) while looking at them

### Selecting Displays
- Select Display entities that are not associated with a group/model
- Command: `/deu parts select <distance>`
  > ![](images/overview/select-entity.png)
  >
  > `/deu parts select 10`
  > Shows a block display (crying obsidian), item display (stick), and 2 text displays

<br>
<br>

- Left Clicking an entity displays its information, while right clicking selects it
  > ![](images/overview/select-entity-info.png)
  >
  > Left clicked block display (outlined yellow), showing its information and a clickable text to add it to a player's selected group

<hr>

## Cycling through group parts (Select a part in your selected group)
> [!IMPORTANT]
> ### You should already have a group selected before proceeding. See [Getting Started](Overview-Getting-Started)

### Part Cycling allows you to individually select a part (entity) in your selected group.
  - ### Cycle to First Part → `/deu parts cycle first`
  - ### Cycle to Previous Part → `/deu parts cycle prev`
  - ### Cycle to Next Part → `/deu parts cycle next`
  - ### Cycle to Last Part → `/deu parts cycle last`

<br>

## Filtering Selectable Parts (v2.6.2+)
- ### **Filter by <u>Part Tags</u>** → `/deu parts filtertags <part-tags>`

  - **Example:** `/deu parts filtertags head,!eyes`
    > This only selects parts with the tag `head` and excludes parts with the tag `eyes`

- ### **Filter by <u>Part Types</u>** → `/deu parts filtertypes <part-types>`
  - **Exclusion Example:** `/deu parts filtertypes !block,text` (Excludes Block Displays, and Text Displays)
  - **Inclusion Example:** `/deu parts filtertypes interaction,item,text` (Includes Interactions, Item Displays, and Text Displays)

- ### **Filter by <u>Block Types (For Block Displays)</u>** → `/deu parts filterblocks <block-ids>`
  - **Exclusion Example:** `/deu parts filterblocks !stone`
  - **Inclusion Example:** `/deu parts filterblocks lever,oak_log`

- ### **Filter by <u>Item Types (For Item Displays)</u>** → `/deu parts filteritems <item-ids>`
  - **Exclusion Example:** `/deu parts filteritems !stick,diamond_sword`
  - **Inclusion Example:** `/deu parts filteritems iron_chestplate`

- ### **Reresh Filter** → `/deu parts refresh`
  - This should only be done if a filter is not producing expected results

- ### **Reset Filter** → `/deu parts reset`