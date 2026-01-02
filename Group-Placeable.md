> [!TIP]
> ### Placeable Groups are groups assigned to items of a block type. When the block is placed, the group assigned to the block-item is spawned where the block is placed.


## Create a Placeable Group
- While holding an block item, run `/deu place set <group-tag>`
- Now when that block is placed, a group will be spawned at the place location
  > ![](images/group/placeable-placed.png)

- Placeable groups can be broken by clicking the barrier block created at its location

## Placeable Group Properties
- Placeable group properties can be changed with other `/deu place ...` commands
- Below lists some that will be used commonly

### Place Permission
- Set the permission a player should have to place the group
- Command: `/deu place setpermission <permission>`
  > ![](images/group/placeable-perm.png)

### Respect Player Facing
- Respect the direction a player is facing when placing the block, adjusting the group's yaw
- Command: `/deu place toggleplayerfacing`


### Respect Block Facing
- Respect the block face a block is placed on
- Command: `/deu place toggleblockface`
  > ![](images/group/placeable-block-face.png)

### Place/Break Sounds
- Play a sound when the block is placed/broken
- Command: `/deu place addsound <place | break> <sound> <volume> <pitch>`


## Unset a Placeable Group
Command: `/deu place unset`