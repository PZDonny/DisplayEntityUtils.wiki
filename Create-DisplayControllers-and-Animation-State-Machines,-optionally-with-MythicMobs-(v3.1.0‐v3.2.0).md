With **DisplayControllers** you can create an association with entities and your groups/models

## What can it do?
- Make groups respect the looking direction of an entity, performing rotations/pivots
- Supply groups with an Animation State Machine, changing animations with the entity's actions (idling, walking, etc.)
- _(OPTIONAL)_ DisplayControllers can be automatically paired with a MythicMob, when pawned
- _(OPTIONAL)_ Animation can be performed directly through MythicMobs using custom mechanics

<hr>

> [!IMPORTANT]
> #### Before editing your controller file, you must first copy the [`examplecontroller.yml`](https://github.com/PZDonny/DisplayEntityUtils/blob/master/src/main/resources/examplecontroller.yml) file found in the plugin's `displaycontrollers` folder and rename it to your liking.

## Setting basic information
- Give your controller it's own _**UNIQUE**_ ID.
   > ID's must be unique between controllers
- Set the Mythic Mobs that should be used on your controller (Optional)
   > The image below uses the MythicMobs `MyMob` and `MyOtherMob`

   > If you do not wish to use MythicMobs, set `mobs` to `[]`
- Set the information needed to determine what group should be used (Optional)
   > This includes the group's tag and storage location

   > A storage type of `NULL` will call the `NullGroupLoaderEvent` and will require the group to be set with the API.

- Set the other properties, determining the group's orientation and visibility
   > `flip` - rotate the group horizontally 180° and invert its pitch. This is useful a group is modeled/animated backwards and you don't want to redo the animations and modeling

   > `verticalOffset` - the vertical offset a group should have, from the entity's passenger position. Since the group is riding the entity, this allows for the group to be offset from that location to a desired position

   > `visibleByDefault` - determines if a group should be visible by default when spawned for a MythicMob

   > `packetBased` - determines if a group should be packet-based

<img width="660" height="272" alt="image" src="https://github.com/user-attachments/assets/eff2ecd6-5cb8-4453-8b9c-951ea842d927" />


## Setting DEFAULT follow properties

The default properties are the properties that will applied to every part within a group. 
<img width="848" height="717" alt="image" src="https://github.com/user-attachments/assets/ab5fbb89-18ed-4c72-8fd9-afad4e58a7ee" />

- `followType` - determines how the group will respect an entity's looking direction.

   > Valid follow types are `PITCH_AND_YAW`, `PITCH`, `YAW`, `BODY`, `NONE (disables)`

- `deathDespawnDelay` - determines how long (in ticks) until this group should be despawned after an entity dies. Setting this value to -1 will disable despawning of the group. 

- `teleportationDuration` - determines the smoothness of rotation when respecting an entity's looking direction. 

- `pivotInteractions` - determines whether interaction entities should be pivoted horizontally around the entity, while respecting an entity's yaw

- `adjustDisplays` - determines if an additional vertical pivot should be applied to display entities, while respecting an entity's pitch
   > `yDisplayAdjustPercentage` - The Y (up/down) local translation offset multiplier

   > `zDisplayAdjustPercentage` - The Z (forward/back) local translation offset multiplier

- `stateFilter` - determines when this follow property should apply to a group. List the states you wish to filter in `states`, and determines if the states should blacklisted. 

- `blacklist`
  > If the states **ARE (true)** blacklist, the group will **NOT** use the follow property when any one of the listed states are the active state. 

  > If the states **ARE NOT (false)** blacklist, the group will use the follow property when the any one of the listed states are the active state.

## Set your PART follow properties (Optional)
Part follow properties use the same logic as default follow properties, but instead apply to parts with the given part tags.
<img width="761" height="291" alt="image" src="https://github.com/user-attachments/assets/9a6fcc32-2397-4d35-8818-fd019ce6733a" />

- `id` - the _**UNIQUE**_ identifier for a part follow property
  > The part properties in the same file must have unique ids

- `partTags` - determines the parts that will respect the part follow property, as long as the part contains the part tag

`stateFilter` works the same as in the `defaultFollowProperties`, but if a state disables the part property, parts in the part follow property will fallback to the default follow properties


## Setting Animation States With and Without MythicMobs (Optional)

### <u>Config States</u>

This is what most animation states will look like.

<img width="703" height="122" alt="image" src="https://github.com/user-attachments/assets/9cafebfe-3ba8-4d93-80fa-1e3baf27447d" />

- `animations` - the tags of the animations that will be selected at random and played when this state is triggered

- `storage` - determines where the animation is located (`LOCAL, MYSQL, MONGODB, or NULL`. A storage type of `NULL` will call the `NullAnimationLoaderEvent` and will require the group to be set with the API).

- `animationType` - determines how the animation should be played (`LINEAR` or `LOOP`)

- `lockTransition` - determines whether the state prevents switching to another state before its animation completes. If the animationType is set to `LOOP` and `lockTransition` is enabled, the state will not change without API or MythicMobs intervention.

<br><br>
**The MELEE state however, has additional parameters.**

<img width="676" height="232" alt="image" src="https://github.com/user-attachments/assets/00898e01-3a53-471e-a1df-e2e85cb53c8e" />

- `damageDelay` - determines how much time in ticks should pass until the damage is applied

- `maxRange` - determines how close the damage victim has to be to receive the damage. This does nothing if `damageDelay` is 0


### <u>MythicMobs States w/ Skills (Custom Mechanics)</u>

Within MythicMobs, you can apply mechanics to a skill to trigger, switch, or stop animations/states.


```yml
Skills:
  # Play an animation when this skill is triggered
  # By default, all animations played through this mechanic have `lockTransition` enabled by default, as well as override the `lockTransition` set by other states, playing regardless.
  - deuanimate{id=controller-id;anim=animation-tag;t=animation-type;s=storage-location} @self

  # Switch to a different animation state by its id when this skill is triggered (v2.6.1+)
  - deustate{id=controller-id;newState="state-id} @self

  # Stop an animation / Unset the current animation state (v2.6.1+)
  - deustop @self

  # Hide the group/model attached to a MythicMob from a player (v2.7.3+)
  # (Any type of player targeter can be used, this just uses @PIR for this example)
  - deuhide @PIR{r=12}

  # Reveal the group/model attached to a MythicMob to a player (v2.7.3+)
  # (Any type of player targeter can be used, this just uses @PIR for this example)
  - deushow @PIR{r=12}
```