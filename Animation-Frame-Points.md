### Animation Frame Points are invisible, manually placed points, used to spawn particles, play sounds, or execute custom behaviors with the API, whenever an animation frame begins.

## <u>Selecting an Animation Frame</u>
- Before adding a Frame Point, you should know which animation frame that the point should be added to
- Doing `/mdis anim info` will provide information about your animation

  ![image](https://github.com/user-attachments/assets/1092884f-00f5-4ac4-97de-145477b25414)
    > My selected animation has 11 frames with IDs ranging from 0 to 10 (0 is frame 1, 10 is frame 11)

- Preview your desired animation frame with packets by using `/mdis anim previewframe <frame-id>`
  > Use `/mdis anim showframe <frame-id>` on versions below v3.0.0

## <u>Creating a Frame Point</u>
- Stand at the location where you want the frame point to be
  - > This is where you want your particle/sound/custom effect to be played
- Enter the command `/mdis anim addpoint <frame-id> <point-tag>`
  - > `frame-id` is the ID of the frame you want to use
  - > `point-tag` is the tag/identifier you give the frame point. Point tags must be unique within a single frame, so two points can <u>**NOT**</u> have the same tag in the same frame.

  ![image](https://github.com/user-attachments/assets/99311f78-faf3-4cdb-b324-c1b7c9ab426a)

- ❗ Don't worry about not seeing the frame point! The next section covers how to view and select these points

## <u>Selecting a Frame Point</u>
- Run the command `/mdis anim frameinfo <frame-id>`

  ![image](https://github.com/user-attachments/assets/4176cc4c-9546-443d-b5f0-63c1efa8f14f)

- Click `Click to view frame points`

  ![image](https://github.com/user-attachments/assets/2e9e92a4-a8a2-4c55-8f80-c547fb2123eb)

- Left click the point to select it

  ![image](https://github.com/user-attachments/assets/2e43b563-5563-4f47-bea6-41dbbb581a3e)

## <u>Adding Effects (Particles/Sounds)</u>
- Click [here](https://github.com/PZDonny/DisplayEntityUtils/wiki/Animation-Frame-Point-Effects) to learn how to add effects to your frame point
<br><br><br>

## <u>Saving, Playing Effects and Deleting Points</u>
- The animation must be saved after adding all desired effect, or all additions/changes made will be lost.
  - > Save animation: `/mdis anim save <storage-location>`
- To play the effects added to your point, simply right click it
  - > A point does not need to be selected (left clicked) to play its effects
  - > The effects will also play when the animation is played

![image](https://github.com/user-attachments/assets/06394248-3e82-4515-ab82-d25c93d0dd60)
  > This is the result of me adding a `DUST_PLUME` particle, and the `BLOCK_ANVIL_LAND` sound

- While sneaking/crouching, right click the point to <u>**DELETE**</u> it
  - A prompt will show in chat for you to delete the point after attempting to delete it. Click it to confirm

  ![image](https://github.com/user-attachments/assets/37964957-b747-4b39-9e14-c084c0ee4fe6)



