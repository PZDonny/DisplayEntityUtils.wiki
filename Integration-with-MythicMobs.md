With **DisplayEntityUtils**, you can give MythicMobs their own unique look using groups/models. Paired with the plugin API, you can create fully custom looking mobs without the usage of resource packs!

## Setting up the "mythicgroups.yml" file
1. After creating your mob in MythicMob's "mobs" folder you can associate a DisplayEntityGroup with a Mythic Mob.
> This is the MythicMob "ZombieKnight" we'll use for this example
>
> ![image](https://github.com/user-attachments/assets/1f1eeddc-4920-479e-94f0-f3f42b1b0101)

<br>

2. Within the "mythicgroups.yml" file of DisplayEntityUtils, copy the example template in the file.
> For this example, we'll use the [Crown](https://block-display.com/bd/23782/) model created by [Gray_Pikachu](https://block-display.com/author/8020198fd10559a3c4a51e534ae9d6de/) on BDEngine.
>
> It is a large model, but you can scale it down and save it for later, as I did.

#### Example Template
```yml
ExampleMythicMob:
  groupTag: exampleTag
  groupStorageLocation: LOCAL
  entityFollowType: BODY
  deathDespawnDelay: 20
  teleportationDuration: 2
  pivotInteractions: false
```

#### Configuration for "ZombieKnight" Mythic Mob
```yml
ZombieKnight:
  groupTag: crown
  groupStorageLocation: LOCAL
  entityFollowType: PITCH_AND_YAW
  deathDespawnDelay: 0
  teleportationDuration: 2
  pivotInteractions: false
```
#### With this we're done with the "mythicgroups.yml" file, but feel free to change these values at you see fit

## Spawning the mob
- You can now spawn your MythicMob through that plugin and your DisplayEntityGroup should be spawned along with it!

![image](https://github.com/user-attachments/assets/d3f5f5ff-2c40-450e-915a-3654948057f8)

