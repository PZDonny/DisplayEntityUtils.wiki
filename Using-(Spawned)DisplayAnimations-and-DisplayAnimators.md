## Getting DisplayAnimations

```java
//Get a DisplayAnimation from an InputStream
DisplayAnimation animationFromStream = DisplayAnimationManager.getAnimation(InputStream);

//Get a DisplayAnimation from a File
DisplayAnimation animationFromFile = DisplayAnimationManager.getAnimation(File);

//Get a DisplayAnimation from a storage location (LOCAL, MONGODB, or MYSQL)
DisplayAnimation animationFromStorage = DisplayAnimationManager.getAnimation(LoadMethod.LOCAL, "animationTag");

//Get a DisplayAnimation stored in a plugin's resources
DisplayAnimation animationFromResources = DisplayAnimationManager.getAnimation(MyPlugin.getInstance(), animationTag");
```


## Converting into usable animations (SpawnedDisplayAnimations)
**If you want to use an animation for multiple SpawnedDisplayEntityGroups, you only have to convert a DisplayAnimation to a SpawnedDisplayAnimation ONCE and it can be used repeatedly**

```java
//After getting your saved DisplayAnimation convert it into a SpawnedDisplayAnimation
SpawnedDisplayAnimation spawnedAnimation = savedAnimation.toSpawnedDisplayAnimation();

//Now the SpawnedDisplayAnimation can applied to SpawnedDisplayEntityGroups or be used in DisplayAnimators and/or DisplayAnimatorStateMachines
```

## Applying Animations to SpawnedDisplayEntityGroups
```java
//This is a quick way to start an animation on a SpawnedDisplayEntityGroup
spawnedDisplayEntityGroup.animate(spawnedAnimation);

//Starts a looping animation on a SpawnedDisplayEntityGroup
spawnedDisplayEntityGroup.animateLooping(spawnedAnimation);

//Do this to stop animations (and don't remove it from a state machine if it is part of one)
boolean removeFromStateMachine = false;
spawnedDisplayEntityGroup.stopAnimation(removeFromStateMachine);
```

## Apply Animations with DisplayAnimators
**If you want to use a DisplayAnimator for multiple SpawnedDisplayEntityGroups, you only have create ONE instance for a single SpawnedDisplayAnimation and it can be used repeatedly**
```java
//DisplayAnimators provide more control over an animation and the type of animation to be performed (LINEAR or LOOP)

//Create a linear animator (Animates a SpawnedDisplayEntityGroup once)
DisplayAnimator linearAnimator = new DisplayAnimator(savedAnimation, DisplayAnimator.AnimationType.LINEAR)

//Start an animation on a group
linearAnimator.play(spawnedGroup)

//Start an animation at frame 6 on a group
linearAnimator.play(spawnedGroup, 5); //5 is the frame index, but it is the 6th frame of the animation

//Stop an animation on a group
linearAnimator.stop(spawnedGroup)

//Create a looping animator (Plays repeatedly after DisplayAnimator#start() and runs until DisplayAnimator#stop() is called)
DisplayAnimator loopingAnimator = new DisplayAnimator(savedAnimation, DisplayAnimator.AnimationType.LOOP)
```

## Reverse SpawnedDisplayAnimations
```java
SpawnedDisplayAnimation spawnedAnimation = yourMethodToGetASpawnedDisplayAnimation();

//Reverses the order of frames in a SpawnedDisplayAnimation
spawnedAnimation.reverse();

//Get a copy of a SpawnedDisplayAnimation with reversed frames
spawnedAnimation.getReversedAnimation();
```

## Serialize SpawnedDisplayAnimations
```java
//Convert a SpawnedDisplayAnimation into a DisplayAnimation, which is serializable
SpawnedDisplayAnimation spawnedAnimation = yourMethodToGetASpawnedDisplayAnimation();
spawnedAnimation.toDisplayAnimation();
```