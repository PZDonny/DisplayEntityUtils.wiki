> [!TIP]
> ### Animation Frame Points are invisible, manually placed points, used to spawn particles, play sounds, or execute custom behaviors with the API/Skript, whenever an animation frame begins.

## Know which frame to add a point to
- ### Execute `/mdis anim info` to display provide information about your selected animation
  > This animation has 11 frames with IDs ranging from `0 to 10` (0 is frame 1, 10 is frame 11)

  ![image](https://github.com/user-attachments/assets/1092884f-00f5-4ac4-97de-145477b25414)


- ### Preview your desired animation frame with packets by using `/mdis anim previewframe <frame-id>`
  > Use `/mdis anim showframe <frame-id>` on versions below v3.0.0

## Creating a Frame Point
- ### While standing where you want to frame point to be, enter the command `/mdis anim addpoint <frame-id> <point-tag>`
  - > `frame-id` is the ID of the frame you want to use
  - > `point-tag` is the tag/identifier you give the frame point. Point tags must be unique within a single frame. For example two points in frame 3 <u>**NOT**</u> have the same tag in that same frame. Two different points in two different frames can have the same tag

  ![image](https://github.com/user-attachments/assets/99311f78-faf3-4cdb-b324-c1b7c9ab426a)

## Seeing and Selecting Frame Points
- ### Run the command `/mdis anim frameinfo <frame-id>`

  ![image](https://github.com/user-attachments/assets/4176cc4c-9546-443d-b5f0-63c1efa8f14f)

- ### Click `Click to view frame points` and **LEFT** click the point to select it

  ![image](https://github.com/user-attachments/assets/2e9e92a4-a8a2-4c55-8f80-c547fb2123eb)
  ![image](https://github.com/user-attachments/assets/2e43b563-5563-4f47-bea6-41dbbb581a3e)

## Adding Effects (Particles/Sounds)
- ### Click [here](https://github.com/PZDonny/DisplayEntityUtils/wiki/Animation-Frame-Point-Effects) to learn how to add effects to your frame point
<br>

> [!TIP]
> ### Frame Points aren't limited to being used only for particles and sounds. The point's location can be retrieved using the API/Skript and can be used for any purpose, such as a damage field

## Saving, Playing Effects and Deleting Points
> [!CAUTION]
> ### The animation must be saved after adding/deleting all desired effects, or all changes made will be lost.
> ### Save Animation: `/mdis anim save <storage-location>`

- ### To play the effects added to your point, simply right click it
  - > A point does not need to be selected (left clicked) to play its effects
  - > The effects will also play when the animation is played

  ![image](https://github.com/user-attachments/assets/06394248-3e82-4515-ab82-d25c93d0dd60)
    > This is the result of me adding a `DUST_PLUME` particle, and the `BLOCK_ANVIL_LAND` sound

- ### `SNEAK + RIGHT CLICK` to <u>**DELETE**</u> your selected point
  - A prompt will show in chat for you to delete the point after attempting to delete it. Click it to confirm deletion.

  ![image](https://github.com/user-attachments/assets/37964957-b747-4b39-9e14-c084c0ee4fe6)



