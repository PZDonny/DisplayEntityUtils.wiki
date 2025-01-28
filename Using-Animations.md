Converting animations created from [BDEngine](https://block-display.com) is very simple! Animations can be converted into both a model and animation that can be used by this plugin.

### Make sure you have downloaded your animation from BDEngine before proceeding!

#Animation Conversion from BDEngine
## 1. Prepare Conversion
Navigate to the DisplayEntityUtils Plugin folder and place your **zipped** animation file in the _**"bdenginedatapacks"**_ folder.
<br><br>

While in-game, find an open area large enough to fit the animated model. While
> This will not have an effect on the conversion but it does allow you to see any errors that may occur during conversion.

## 2. Start Conversion
Run the command `/mdis bdengine convertanim <datapack-file> <desired-group-tag> <desired-animation-tag-prefix>`
> *Animations Datapacks created before BDEngine v1.13 (Dec. 8th 2024) must use the command `/mdis bdengine convertanimleg` instead of `/mdis bdengine convertanim`*. Those datapacks are considered legacy datapacks and the `<desired-animation-tag-prefix>` will not be a prefix for all animations within the legacy datapack, but will be the name of the single animation created. <br>
> *Format: `/mdis bdengine convertanimleg <datapack-file> <desired-group-tag> <desired-animation-tag>`*

> The desired group tag can be entered as a "-" if you do not wish to save a group along with the animation. This is useful if you're saving multiple animations for the same / an existing model. <br>
> 

Allow the conversion process to complete, then your animation and model will be saved in their respective folders in the DisplayEntityUtils plugin folder.
<br><br>
*A message will be sent in chat, with the tags of all created animations and the tag of the group, if a group was created and saved.*

## 3. Using Converted Animation (And Optionally Converted Group)

#### Select Converted Animation: `/mdis anim select <animation-tag> local`

#### Select Converted Group: `/mdis group spawn <group-tag> local`
