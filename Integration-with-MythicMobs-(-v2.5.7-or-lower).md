### ❗ NOTICE ❗
If you're using version 2.6.0 or higher, refer to [this guide](https://github.com/PZDonny/DisplayEntityUtils/wiki/Create-DisplayControllers-(Animation-State-Machines-w--or-w-o-MythicMobs))

<hr>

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
#This is the tag of the DisplayEntityGroup you want to associate with your mythic mob
  groupTag: exampleTag
#This is where the group is stored (LOCAL, MONGODB, or MYSQL)
  groupStorageLocation: LOCAL
#This is how the group will respect the mythic mob's looking direction (PITCH_AND_YAW, PITCH, YAW, BODY)
  entityFollowType: BODY
#How long in ticks until the group will be removed after the mythic mob dies. A value of -1 will not despawn the group
  deathDespawnDelay: 20
#The teleportation of all display entities in the group
  teleportationDuration: 2
#If interaction entities should be pivoted while following the group's direction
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
> I used `/mm mobs spawn ZombieKnight`

![image](https://github.com/user-attachments/assets/d3f5f5ff-2c40-450e-915a-3654948057f8)

![ezgif-1-873ca90c95 (1)](https://github.com/user-attachments/assets/ee189856-3459-49b8-b75c-4c18d1b43818)
