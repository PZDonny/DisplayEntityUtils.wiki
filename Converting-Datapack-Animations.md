Converting animations created from [https://block-display.com](https://block-display.com) is very simple! Animations can be converted into both a model and animation that can be used by this plugin.

## Conversion Process
1. Navigate to the DisplayEntityUtils Plugin folder and place your zipped animation file in the _**"bdenginedatapacks"**_ folder
> This folder should have been automatically created after plugin installation

2. While in-game find an open area large enough to fit the animated model, this will not have an effect on the conversion but it does allow you to see any errors that may occur during conversion.

3. Run the command "/mdis datapack convertanim \<datapack-file> \<desired-group-tag> \<desired-animation-tag>".
> The desired group file name can be entered as a "-" if you do not wish to save a group file. This is useful if you're saving multiple animations for the same model.
> Do not enter the command with brackets \<>.

4. Allow the conversion process to complete, then your animation and model will be saved in their respective folders in the DisplayEntityUtils plugin folder.

5. You can spawn your group by doing "/mdis group spawn \<group-tag> local"

6. You can select your animation by doing "/mdis anim select \<animation-tag> local"