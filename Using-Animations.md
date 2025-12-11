> [!NOTE]
> ### **DisplayEntityUtils** can animate Display Entity Models/Groups!  
> You can easily create animations with [BDEngine](https://block-display.com) and convert them to a usable format for the plugin, converting both the model and animation.

---

## Placing the Animation ZIP File
- ### Navigate to the **DisplayEntityUtils** plugin folder and place your **zipped** animation file in the **`bdenginedatapacks`** folder.

- ### While in-game, find an open area large enough to fit the animated model.
  > This does not affect the conversion itself, but allows you to see any potential errors during the process.

---

## Start Conversion
- Run:  
  `/mdis bdengine convertanim <datapack-file> <desired-group-tag> <desired-animation-tag-prefix>`
  > Enter `-` for the group tag if you do not want the group saved with the converted animation(s).

- Allow the conversion to finish.  
  Your animation(s) and model will be saved to their respective folders in the **DisplayEntityUtils** plugin directory.  
  _A chat message will list all created animation tags and the group tag (if a group was saved)._

---

## _Converting Legacy Datapacks_ (Before BDEngine v1.13)
- *Datapacks created before BDEngine v1.13 (Dec. 8th, 2024) must use:*  
  `/mdis bdengine convertanimleg`  
  instead of  
  `/mdis bdengine convertanim`.

- Legacy datapacks produce **one** animation, so `<desired-animation-tag-prefix>` becomes the **exact tag** of the single animation created.

- **Command Format:**  
  `/mdis bdengine convertanimleg <datapack-file> <desired-group-tag> <desired-animation-tag>`

- As with normal conversion, the group tag may be `-` if you do not wish to save a group along with the animation.  
  This is useful when converting multiple animations for an already existing model.

---

# Using Animations

Below are several common animation commands:

### View Animation Commands _(By Page)_:
- `/mdis anim help [page-number]`

### Select Group _(Sometimes required depending on the animation command)_:
- `/mdis group spawn <group-tag> local`

### Select Animation:
- `/mdis anim select <animation-tag> local`

### Save Animation _(Required after making changes)_:
- `/mdis anim save <storage-location>`

### Animation Information:
- `/mdis anim info`

### Play Animation _(Optional loop / optional packet mode)_:
- `/mdis anim play [-loop] [-packet]`
  > `-packet` available in **`v3.3.4+`**

### Stop Animation:
- `/mdis anim stop`

### Toggle Scale Respect _(Respect group's scale multiplier)_:
- `/mdis anim togglescalerespect`

### Toggle Texture Changes _(Player Head Texture Change, Block/Item Display Type, Text Display Text)_:
- `/mdis anim toggledatachanges`