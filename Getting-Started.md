## <u>Spawning your model</u>
  - **Method One** | Follow the steps provided by [BDEngine](https://block-display.com/bdengine/) to spawn your model in your world. This can be done by clicking **Export to Minecraft** then entering the commands into command blocks

  - **Method Two** | [Importing models from BDEngine's Catalog (BDPlace)](https://github.com/PZDonny/DisplayEntityUtils/wiki/Importing-a-model-from-BDEngine's-Catalog-(Block-Display-Place))

## <u>Selecting your model</u>
  * Stand near the model's **true** location *(Meaning the location of the actual entity and not where the display entity is translated. Right now, this should be where it was spawned)*
  * Run the command `/mdis group selectnearest <interaction-distance>`
    * > *If you don't have any interaction entities you want to add to your model, or you don't want to add additional interactions to your group, you can set the *interaction distance* to 0*
  * If all went well, you've selected your first model! (*Or in this plugin, they're called SpawnedDisplayEntityGroups!*)

<img src="https://github.com/user-attachments/assets/0a7dac5c-204f-4a62-b0fa-3fa33780fb6c" width="50%" height="50%">

## <u>Manipulating your model / SpawnedDisplayEntityGroup</u>
  - Use subcommands within `/mdis group` to manipulate or save your model in whatever way you wish
  - Using subcommands within `/mdis parts` manipulates a part (or an individual entity within your model)
    - > See how to select and filter parts [here](https://github.com/PZDonny/DisplayEntityUtils/wiki/Selecting-Parts-and-Filtering)

## <u>Saving your model / SpawnedDisplayEntityGroup</u>
  **1)** Before saving your model/group you must first give it a group tag. This is its ID, which is unique for every model.

  **2)** Give the model its group tag with `/mdis group settag <tag>`

  **3)** Save the model to `local`, `mongodb`, or `mysql` storage with `/mdis group save <local | mongodb | mysql>`

  **4)** Your model should now be saved to its designated storage location!

<img src="https://github.com/user-attachments/assets/f0caf583-6724-431a-bc66-30dbbbe017fc" width="50%" height="50%">

  >Tagged group "sword_thing" then saved it to `local` storage
