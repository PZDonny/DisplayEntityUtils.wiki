With **DisplayControllers** you can create an association with entities and your groups/models

## What can it do?
- Groups can respect the looking direction of an entity and rotate/pivot with it
- Groups can be given AnimationStateMachines based on the actions of an entity (idling, walking, etc.)
- (OPTIONAL) DisplayControllers can be automatically associated with a MythicMob, when a mob is spawned
- (OPTIONAL) Animation can be performed directly through MythicMobs using custom mechanics


## ❗ Before starting ❗
- Before editing your controller file, you must first copy the `examplecontroller.yml` file found in the plugin's `displaycontrollers` folder and rename it to your liking.

## <u>1. Give your controller an ID</u>
Every controller you create should have its own unique ID.
> This controller's ID is `example`

![image](https://github.com/user-attachments/assets/fdb78112-e178-47e6-990a-1cbe367ec273)
<hr>

## <u>2. Set the MythicMobs that should utilize this DisplayController (Optional)</u>

![image](https://github.com/user-attachments/assets/196c7f33-3cd7-44e8-88d4-7578cb72b307)

- *If you do not want MythicMobs to use this controller, and instead want to manualy set which mobs use it, set `mythicMobs` to [] and use the controller internally with the API.*
<hr>

## <u>3. Set your group properties (OPTIONAL if using API or Skript)</u>
Determine what group should be used by its group-tag as well as where its located (`LOCAL, MYSQL, MONGODB, or NULL`. A storage type of `NULL` will call the `NullGroupLoaderEvent` and will require the group to be set with the API).

`flip` - rotate the group horizontally 180° and invert the its pitch. This is useful a group is modeled/animated backwards and you don't want to redo the animations and modeling.

`verticalOffset` - the vertical offset a group should have, from the entity's passenger position. Since the group is riding the entity, this allows for the group to be offset from that location, in its desired position.

`visibleByDefault` - determine if a group should be visible by default when spawned for a MythicMob

![image](https://github.com/user-attachments/assets/9a34dd7b-c7b7-48b7-bdcc-52dc6065717f)
<hr>

## <u>4. Set your DEFAULT follow properties (Optional)</u>

The default properties are the properties that will applied to every part within a group. 
![image](https://github.com/user-attachments/assets/50aca946-1ab4-4930-8a27-be70d62eebfa)

`entityFollowType` - determines how the group will respect an entity's looking direction. 

`deathDespawnDelay` - determines how long (in ticks) until this group should be despawned after an entity dies. Setting this value to -1 will disable despawning of the group. 

`teleportDuration` - determines the smoothness of rotation when respecting an entity's looking direction. 

`pivotInteractions` - determines whether interaction entities should be pivoted horizontally around the entity, while respecting an entity's yaw

`pivotDisplays (v2.6.3+)` - determines if an additional vertical pivot should be applied to display entities, while respecting an entity's pitch
> `yOffsetPercentage` - The Y (up/down) local translation offset multiplier

> `zOffsetPercentage` - The Z (forward/back) local translation offset multiplier

`stateFilter` - determines when this follow property should apply to a group. List the states you wish to filter in `states`, and determines if the states should blacklisted. 

`blacklist`
  - If the states **ARE (true)** blacklist, the group will **NOT** use the follow property when any one of the listed states are the active state. 
  - If the states **ARE NOT (false)** blacklist, the group will use the follow property when the any one of the listed states are the active state.
<hr>

## <u>5. Set your PART follow properties (Optional)</u>
Part follow properties use the same logic as default follow properties, but instead apply to parts with the given part tags.
![image](https://github.com/user-attachments/assets/7bd27e2e-f317-4ffb-becf-844e37c116b4)

`headProperty` - is simply just an identifier for this part follow property. This identifier can be given any name, but should be unique

`partTags` - determines the parts that will respect the part follow property

`stateFilter` works the same as in the `defaultFollowProperties`, but if a state disables the property, parts in the part follow property will fallback to the default follow properties

<hr>

## <u>6. Setting Animation States With and Without MythicMobs (Optional)</u>

#### 6.1: Config States

This is what most animation states will look like.

![image](https://github.com/user-attachments/assets/e5aaf362-a74f-452b-ab8c-101a51c01866)

`animation` - should be set to the tag of the animation that will play when this state is triggered

`storage` - determines where the animation is located (`LOCAL, MYSQL, MONGODB, or NULL`. A storage type of `NULL` will call the `NullAnimationLoaderEvent` and will require the group to be set with the API).

`animationType` - determines how the animation should be played (`LINEAR` or `LOOP`)

`lockTransition` - determines whether the state prevents switching to another state before its animation completes. If the animationType is set to `LOOP` and `lockTransition` is enabled, the state will not change without API or MythicMobs intervention.

<br><br>
**The MELEE state however, has additional parameters.**

![image](https://github.com/user-attachments/assets/65441d04-bedc-488b-8e38-0393ad4efad7)

`damageDelay` - determines how much time in ticks should pass until the damage is applied

`maxRange` - determines how close the damage victim has to be to receive the damage. This does nothing if `damageDelay` is 0


#### 6.2: MythicMobs States w/ Skills (Custom Mechanics)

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