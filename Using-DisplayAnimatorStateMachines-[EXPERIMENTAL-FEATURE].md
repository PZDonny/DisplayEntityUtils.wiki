# [EXPERIMENTAL] What is a DisplayAnimatorStateMachine?
**DisplayAnimatorStateMachines are useful when wanting to automatically transition between animations for a SpawnedDisplayEntityGroup, following certain conditions. For example, the entity a SpawnedDisplayEntityGroup is riding is in the air so you want to show a falling animation. When the entity is on the ground with no velocity (movement), you want to show an idle animation.**


<br>

## EXAMPLE: Creating a DisplayAnimatorStateMachine for an Animal Model

### Creating a DisplayAnimatorStateMachine
```java
//Create a new DisplayAnimatorStateMachine
DisplayAnimatorStateMachine stateMachine = new DisplayAnimatorStateMachine();

//Add SpawnedDisplayAnimations to the DisplayAnimatorStateMachine

//Animation State with the name "idle" using a SpawnedDisplayAnimation (idleAnimation) and it will loop
stateMachine.addState("idle", idleAnimation, true);

//Animation State with the name "walking" using a SpawnedDisplayAnimation (walkingAnimation) and it will loop
stateMachine.addState("walking", walkingAnimation, false);

//Animation State with the name "falling" using a SpawnedDisplayAnimation (fallingAnimation) and it will NOT loop
stateMachine.addState("falling", fallingAnimation, false);
```

### Adding conditions for each state
**In this example we'll create conditions for a SpawnedDisplayEntityGroup that is the passenger of an animal**
```java
//The task is ran in a BukkitRunanble within the state machine, so you only have to set the conditions that determine when an animation state should change
int taskTickDelay = 1;
stateMachine.setStateTransitionTask(spawnedDisplayEntityGroup -> {
    Entity vehicle = group.getVehicle();
    if (!(vehicle instanceof Animals animal)){
        return;
    }

    Vector animalVelocity = animal.getVelocity();
    if (animal.getLocation().subtract(0, 0.2, 0).getBlock().getType() == Material.AIR){ //Block below animal is air
        stateMachine.setState("falling", spawnedDisplayEntityGroup);
    }
    else{
        if (Math.abs(animalVelocity.getX()) > 0.001 || Math.abs(animalVelocity.getZ()) > 0.001){ //Animal is moving 
            stateMachine.setState("walking", spawnedDisplayEntityGroup);
        }
        else{ //Animal is NOT moving
            stateMachine.setState("idle", spawnedDisplayEntityGroup);
        }
    }
}, taskTickDelay);
```

### Adding a SpawnedDisplayEntityGroup to a DisplayAnimatorStateMachine
**A SpawnedDisplayEntityGroup can only be added to ONE DisplayAnimatorStateMachine at a time**
```java
//Make the SpawnedDisplayEntityGroup a passenger of an animal
spawnedDisplayEntityGroup.rideEntity(animal);

//Makes the SpawnedDisplayEntityGroup's yaw match the animal's body yaw, despawn after 20 ticks, 
//without pivoting interaction entities on contained in the group (if there are any), 
//and set the teleportation duration of the SpawnedDisplayEntityGroup to 2, 
//so the group smoothly looks looks in the same direction as the animal
spawnedDisplayEntityGroup.followEntityDirection(animal, FollowType.BODY, 20, false, 2);


//Add a SpawnedDisplayEntityGroup to a DisplayAnimatorStateMachine
//The group will automatically animate based on the conditions set for the state machine
stateMachine.addGroup(spawnedDisplayEntityGroup);

//SpawnedDisplayEntityGroups added to a DisplayAnimatorStateMachine 
//BEFORE the state transition task (conditions) is set, will NOT automatically switch animation states
```