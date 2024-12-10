Converting animations created from [BDEngine](https://block-display.com) is very simple! Animations can be converted into both a model and animation that can be used by this plugin.

### Make sure you have downloaded your animation from BDEngine before proceeding!

## 1. Prepare Conversion
Navigate to the DisplayEntityUtils Plugin folder and place your **zipped** animation file in the _**"bdenginedatapacks"**_ folder.
<br><br>

While in-game, find an open area large enough to fit the animated model.
> This will not have an effect on the conversion but it does allow you to see any errors that may occur during conversion.

## 2. Start Conversion
Run the command `/mdis bdengine convertanim <datapack-file> <desired-group-tag> <desired-animation-tag>`
> *Animations Datapacks created before BDEngine v1.13 (Dec. 8th 2024) must use the command `/mdis bdengine convertanimleg` instead of `/mdis bdengine convertanim`*

> The desired group tag can be entered as a "-" if you do not wish to save a group along with the animation. This is useful if you're saving multiple animations for the same model. <br>

Allow the conversion process to complete, then your animation and model will be saved in their respective folders in the DisplayEntityUtils plugin folder.

## 3. Using Converted Animation (And Optionally Converted Group)
Select your converted animation by doing `/mdis anim select <animation-tag> local`

Spawn your converted group by doing `/mdis group spawn <group-tag> local`
