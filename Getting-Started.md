> [!NOTE]
> ## Your BDEngine model should already be spawned!
> ### Using Command Blocks
> - Follow the steps provided by [BDEngine](https://block-display.com/bdengine/) to spawn your model in your world.  
> - Export your model using **Export to Minecraft**, then paste the generated commands into command blocks.
>
> ### [Convert Model *and* Animation from BDEngine Animation Datapack](https://github.com/PZDonny/DisplayEntityUtils/wiki/Using-Animations)
> ### [Import Models from BDEngine’s Catalog (BDPlace)](https://github.com/PZDonny/DisplayEntityUtils/wiki/Importing-a-model-from-BDEngine's-Catalog-(Block-Display-Place))


---

## **Selecting Your Model _(Nearest)_**
- Stand near the model’s **true** location  
  *(the location of the actual entity — not its translated display position; use `F3+B` to help)*.
- Run:  
  `/mdis group selectnearest <search-distance>`

<img src="https://github.com/user-attachments/assets/0a7dac5c-204f-4a62-b0fa-3fa33780fb6c" width="50%" />


---

## **Selecting when near MANY Models (3.2.0+)**
- Stand near the **true** location of the model you want to select.
- Run:  
  `/mdis group select <search-distance>`
- Use the chat prompts to choose your desired group.

<img width="854" height="401" alt="image" src="https://github.com/user-attachments/assets/98feff47-bc15-41f7-a172-0d2e51f92733" />

> Examples shown:  
> [Hang Glider](https://block-display.com/bd/2010) · [Wither Corpse](https://block-display.com/bd/76054)


---

## **Saving Your Group**
- Tag the group before saving:

  `/mdis group settag <tag>`

- Save using:

  `/mdis group save <local | mongodb | mysql>`

<img src="https://github.com/user-attachments/assets/f0caf583-6724-431a-bc66-30dbbbe017fc" width="50%" />


---

## **Spawn Your Group**
- **Non-Packet Based:**  
  `/mdis group spawn <tag> <storage>`
- **Packet-Based:**  
  `/mdis group spawn <tag> <storage> -packet`

  > Learn more about [Packet-Based Groups](https://github.com/PZDonny/DisplayEntityUtils/wiki/Using-Packet%E2%80%90Based-Groups)

---

## **Using Your Group**
- **`/mdis group`** — manipulate or save the entire model.
- **`/mdis parts`** — manipulate individual entities within the model.  
  > [Learn how to select & filter parts](https://github.com/PZDonny/DisplayEntityUtils/wiki/Selecting-Parts-and-Filtering)
  