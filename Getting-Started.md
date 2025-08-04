## Spawn Your Model
- ### Using Command Blocks
  - Follow the steps provided by [BDEngine](https://block-display.com/bdengine/) to spawn your model in your world. This can be done by clicking **Export to Minecraft** then entering the commands into command blocks

- ### [Convert Model <u>and</u> Animation from BDEngine Animation Datapack](https://github.com/PZDonny/DisplayEntityUtils/wiki/Using-Animations)

- ### [Importing models from BDEngine's Catalog (BDPlace)](https://github.com/PZDonny/DisplayEntityUtils/wiki/Importing-a-model-from-BDEngine's-Catalog-(Block-Display-Place))

## Select Your Model
- ### <u>Selecting the nearest model</u>
  - Stand near the model's **true** location *(Meaning the location of the actual entity and not where the display entity is translated. Use `F3+B` to help)*
  - Run the command `/mdis group selectnearest <distance>`
    > The distance determines how far the search should be performed

  <img src="https://github.com/user-attachments/assets/0a7dac5c-204f-4a62-b0fa-3fa33780fb6c" width="50%" height="50%">

- ### <u>Selecting from many models (3.2.0+)</u>
  - Stand near the **true** location of the model you want to select
  - Run the command `/mdis group select <distance>
    > The distance determines how far the search should be performed
  - Click through the chat prompts to select your desired group

<img width="854" height="401" alt="image" src="https://github.com/user-attachments/assets/98feff47-bc15-41f7-a172-0d2e51f92733" />


  > #### Models in image
  > - [Wither Corpse](https://block-display.com/bd/76054)
  > - [Hang Glider](https://block-display.com/bd/2010) | View how to merge multi-command models [here](https://github.com/PZDonny/DisplayEntityUtils/wiki/Using-Multi‐Command-BDEngine-Models-(Group-Merging))

## Manipulating your model / SpawnedDisplayEntityGroup
  - Use subcommands within `/mdis group` to manipulate or save your model in whatever way you wish
  - Using subcommands within `/mdis parts` manipulates a part (or an individual entity within your model)
    - > See how to select and filter parts [here](https://github.com/PZDonny/DisplayEntityUtils/wiki/Selecting-Parts-and-Filtering)

## Saving your model / SpawnedDisplayEntityGroup
  - Before saving your model/group you must first give it a group tag. This is its ID, which is unique for every model.

  - Give the model its group tag with `/mdis group settag <tag>`
    > A group's tag is its unique identifier

  - Save the model to `local`, `mongodb`, or `mysql` storage with `/mdis group save <local | mongodb | mysql>`

  - Your model should now be saved to its designated storage location!

  <img src="https://github.com/user-attachments/assets/f0caf583-6724-431a-bc66-30dbbbe017fc" width="50%" height="50%">

  > Tagged group "sword_thing" then saved it to `local` storage

## Making your model / SpawnedDisplayEntityGroup Packet-Based
  - Click [here](https://github.com/PZDonny/DisplayEntityUtils/wiki/Store-Packet‐Based-Groups-in-World-Chunks) to learn how to make your selected group packet-based 