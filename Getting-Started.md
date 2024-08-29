# Getting Started

With DisplayEntityUtils you can easily manipulate, save and load the models you create through [BDEngine](https://block-display.com/bdengine/).

<br><br>
## Spawning and selecting your model *(SpawnedDisplayEntityGroup)*
1. Follow the steps provided by [BDEngine](https://block-display.com/bdengine/) to spawn your model in your world. This can be done by click **Export to Minecraft** then entering the commands into command blocks.
> Automatic conversion of .bdengine files may come at a later time, but for now this is the way to manipulate models with this plugin

2. Standing near the model's **true** location *(Meaning the location of the actual entity and not where the display entity is translated)*, run the command */mdis group selectnearest <interaction-distance>*. If all went well, you've selected your first SpawnedDisplayEntityGroup!
> For now, you can input 0 for the interaction distance

3. Use subcommands within */mdis group* to manipulate or save your model in whatever way you wish