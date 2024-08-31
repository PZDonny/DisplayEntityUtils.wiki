## Creating a DisplayAnimatorStateMachine
```java
//to-do
```

## Adding conditions for each state
**In this example we'll create conditions for a SpawnedDisplayEntityGroup that is the passenger of an invisible bat**
```java
//to-do
```

## Adding a SpawnedDisplayEntityGroup to a DisplayAnimatorStateMachine
**A SpawnedDisplayEntityGroup can only be added to ONE DisplayAnimatorStateMachine at a time**
```java
//Add a SpawnedDisplayEntityGroup to a DisplayAnimatorStateMachine
//The group will automatically animate based on the conditions set for the state machine
stateMachine.addGroup(spawnedDisplayEntityGroup);

//SpawnedDisplayEntityGroups added to a DisplayAnimatorStateMachine BEFORE conditions are set will NOT automatically animate
```