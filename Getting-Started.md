# Getting Started
With **DisplayEntityUtils** you can easily manipulate, save and load the models you create through [BDEngine](https://block-display.com/bdengine/).
<br>

### 1. Spawning your model
  - **Method One** | Follow the steps provided by [BDEngine](https://block-display.com/bdengine/) to spawn your model in your world. This can be done by clicking **Export to Minecraft** then entering the commands into command blocks 
> Ensure that the command block for the command(s) is used at the same location for a single model
  - **Method Two** | [Importing models from BDEngine's Catalog (BDPlace)](https://github.com/PZDonny/DisplayEntityUtils/wiki/Importing-a-model-from-BDEngine's-Catalog-(Block-Display-Place))

<hr>

### 2. Selecting your model
  * Stand near the model's **true** location *(Meaning the location of the actual entity and not where the display entity is translated)*
  * Run the command **"/mdis group selectnearest <interaction-distance>"**
    * > *If you don't have any interaction entities you want to add to your model, or you don't want to add additional interactions to your group, you can set the *interaction distance* to 0*
  * If all went well, you've selected your first model! (*Or in this plugin, they're called SpawnedDisplayEntityGroups!*)

<hr>

### 3. Manipulating your model
  - Use subcommands within **"/mdis group"** to manipulate or save your model in whatever way you wish
  - Using subcommands within **"/mdis parts"** manipulates a part (or an individual entity within your model)