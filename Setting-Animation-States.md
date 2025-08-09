> [!NOTE]
> ### [Robot Model and Animations](https://block-display.com/bd/38614) by [ilya25yt](https://block-display.com/author/ilya25yt)
> ### Entity → Zombie (with Invisibility)
> ### Goal → Automatically make model's animations update with the zombie's actions
> <hr>
> 
> ### [Converting Animation Datapacks](https://github.com/PZDonny/DisplayEntityUtils/wiki/Using-Animations)
> > Command Used: `/mdis bdengine convertanim robot robot robot`

<img width="288" height="205" alt="image" src="https://github.com/user-attachments/assets/2a0578a0-d6d7-465c-9158-42cb0cf61af0" />

## Applying Animation States
- ### Animation states determine what animation should be played based upon a given condition
  > Ex: The `walk` animation should play when the entity is walking
- ### Most animation states follow the same format

  <img width="419" height="94" alt="image" src="https://github.com/user-attachments/assets/c0b4e2ca-eb77-4f07-9a14-e46fe7e5b610" />

  - `animations` → A list of animations picked at random
  - `storage` → Where the animation is stored
  - `animationType` → How the animation should be played (`LINEAR` or `LOOP`)
  - `lockTransition` → Prevent switching to a different animation state until the current state's animation finishes
    > If `animationType` is `LOOP` the model can never switch to a different state without outside intervention (API/Skript/MythicMobs)
  - ### In reference to the image above, when the entity dies an animation will be picked randomly from `LOCAL` storage. It will play the animation `LINEAR` and prevent transitioning to a different animation state until its current animation is finished.

- ### _States that aren't needed can be removed_
- ### Walking State Animation with a the Robot (Invisible Zombie) chasing a Villager

  <img width="960" height="540" alt="2025-08-07_03 27 32" src="https://github.com/user-attachments/assets/e9a253d1-c33b-48e1-918c-7cc817b5b2c6" />


## Final Display Controller File
```yml
controllerID: "robot"

mythicMobs:
  mobs: ["Robot"]
  group:
    tag: "robot"
    storage: LOCAL
    packetBased: true

groupProperties:
  flip: true
  verticalOffset: -2
  visibleByDefault: true

defaultFollowProperties:
  followType: BODY
  deathDespawnDelay: 20
  teleportationDuration: 2
  pivotInteractions: false
  adjustDisplays:
    enabled: false
    yDisplayAdjustPercentage: 100
    zDisplayAdjustPercentage: 100

  stateFilter:
    states: []
    blacklist: true

partFollowProperties:
  - id: "part_follow_prop_head"
    partTags: ["head"]
    followType: PITCH_AND_YAW
    teleportationDuration: 2
    pivotInteractions: false
    adjustDisplays:
      enabled: false
      yDisplayAdjustPercentage: 100
      zDisplayAdjustPercentage: 100
    stateFilter:
      states: []
      blacklist: true

states:
  spawn:
    animations: ["robot_activate"]
    storage: LOCAL
    animationType: LINEAR
    lockTransition: true

  death:
    animations: ["robot_die"]
    storage: LOCAL
    animationType: LINEAR
    lockTransition: true

  idle:
    animations: ["robot_work"]
    storage: LOCAL
    animationType: LOOP
    lockTransition: false

  walk:
    animations: ["robot_walk"]
    storage: LOCAL
    animationType: LOOP
    lockTransition: false
```
