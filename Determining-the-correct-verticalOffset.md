> [!NOTE]
> ### Model → 2 Goat Horns
> ### Entity → Zombie
> ### Goal → Make horns appear on the sides of the zombie's head
<img width="245" height="204" alt="image" src="https://github.com/user-attachments/assets/82650370-6c10-444a-aa38-70ec18d8aa8a" />


## Does your `DisplayController` require vertical offset?
- When groups are used in `DisplayControllers`, they are mounted on top of an entity
- Using `/mdis group ride -target` we can view how the group will look without any offset
  > This is true as long as a `controller-id` is not specified in the command

- If your group is not in its desired location, you need to use utilize `verticalOffset`

- ### **Result of** `/mdis group ride <-target | player-name | entity-uuid>`

  <img width="177" height="302" alt="image" src="https://github.com/user-attachments/assets/0ae66641-ea84-47ba-a469-188d8bdff0ef" />

  >  In this situation, the group is riding the zombie! But it was modeled too high, so a **negative** `verticalOffset` needs to be applied to the `DisplayController`


## Testing vertical offsets
- In your `DisplayController` change the `groupProperties.verticalOffset` property to an appropriate value. _This process may include trial and error._
  > Since the goat horns were too high, a negative value will be used to offset the model.
  <img width="661" height="256" alt="image" src="https://github.com/user-attachments/assets/308e0298-c594-4b98-9071-c8920fe55cf9" />

> [!CAUTION]
> - Before applying these changes your group should be dismounted with `/mdis group dismount`
> - You must save your `DisplayController` file and run `/mdis reload controllers` after to preview these changes in game!<br>
> - Execute `/mdis group ride <-target | player-name | entity-uuid> <your-controller-id>` to see your `DisplayController` changes


- ### Result of `/mdis group ride -target zombie_controller`
  > `zombie_controller` is the `controllerID` of my `DisplayController`
<img width="368" height="521" alt="image" src="https://github.com/user-attachments/assets/291905d3-a0a5-4e3c-ac12-8f2c94a5c6aa" />
