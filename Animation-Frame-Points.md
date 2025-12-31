# Test

> [!TIP]
> ### Animation Frame Points are invisible, manually placed points, used to play effects (sounds/particles), or execute custom behaviors with the API/Skript, whenever an animation frame begins.

## Know which frame to add a point to
- ### Execute `/mdis anim info` to display provide information about your selected animation
  > This animation has 11 frames with IDs ranging from `0 to 10` (0 is frame 1, 10 is frame 11)

  ![image](https://github.com/user-attachments/assets/1092884f-00f5-4ac4-97de-145477b25414)


- ### Preview your desired animation frame with packets by using `/mdis anim previewframe <frame-id>`
  > Use `/mdis anim showframe <frame-id>` **without packets** on versions below v3.0.0

## Creating a Frame Point
- ### While standing where you want to frame point to be, enter the command `/mdis anim addpoint <frame-id> <point-tag>`
  - > `frame-id` is the ID of the frame that should have the point added
  - > `point-tag` is the tag/identifier the frame point should use.

  ![image](https://github.com/user-attachments/assets/99311f78-faf3-4cdb-b324-c1b7c9ab426a)

## Selecting Frame Points
- ### Run the command `/mdis anim frameinfo <frame-id>`

  ![image](https://github.com/user-attachments/assets/4176cc4c-9546-443d-b5f0-63c1efa8f14f)

- ### Click `Click to view frame points` and **LEFT** click the point to select it

  ![image](https://github.com/user-attachments/assets/2e43b563-5563-4f47-bea6-41dbbb581a3e)

## Saving and Deleting Points
> [!CAUTION]
> ### The animation must be saved after adding/deleting all desired effects, or all changes made will be lost.
> ### Save Animation: `/mdis anim save <storage-location>`

- ### `SNEAK + RIGHT CLICK` to <u>**DELETE**</u> your selected point
  - A prompt will show in chat for you to delete the point after attempting to delete it. Click it to confirm deletion.

  ![image](https://github.com/user-attachments/assets/37964957-b747-4b39-9e14-c084c0ee4fe6)

## Animation Frame Point Effects

- ### [Adding Sounds](https://github.com/PZDonny/DisplayEntityUtils/wiki/Animation-Sounds)
- ### [Adding Particles](https://github.com/PZDonny/DisplayEntityUtils/wiki/Animation-Particles)

> [!TIP]
> ### Frame Points aren't limited to being used only for particles and sounds. The point's location can be retrieved using the API/Skript and can be used for any purpose, such as a damage field



