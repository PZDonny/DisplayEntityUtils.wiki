> [!NOTE]
> ### A DisplayController is a system that make your group perform actions based on the actions of an entity
> - **Smoothly Respect Entity Looking Direction**
> - **Animation States based on entity actions (Idle, Walk, Death, etc...)**
> - **Spawn a config defined group to ride a spawned MythicMob**


### [Example Display Controller File](https://github.com/PZDonny/DisplayEntityUtils/blob/master/src/main/resources/examplecontroller.yml)


## Make a Display Controller
- Copy the `plugins/DisplayEntityUtils/displaycontrollers/examplecontroller.yml` file and paste it with a new name
- At the top of the file, give your controller a unique ID

  <img width="334" height="43" alt="image" src="https://github.com/user-attachments/assets/f835d755-d512-408c-8980-a1b26403fd32" />

## Setting MythicMobs
- In `mobs`, list the identifiers for each MythicMob that should utilize the controller
- `group` determines what group should be spawned riding the newly spawned MythicMob, while also choosing if the group should be packet-based

  <img width="698" height="258" alt="image" src="https://github.com/user-attachments/assets/ff72e26b-531c-4b19-b752-486ac29831ca" />


## Setting Controller File Properties
### Explore the other Wiki Pages for information on different sections of the controller file