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


## Getting SpawnedDisplayAnimations (Conversion from DisplayAnimation or get from cache)
**If you want to use an animation for multiple SpawnedDisplayEntityGroups, you only have to convert a DisplayAnimation to a SpawnedDisplayAnimation ONCE and it can be used repeatedly**

```java
//After getting your saved DisplayAnimation convert it into a SpawnedDisplayAnimation
SpawnedDisplayAnimation spawnedAnimation = savedAnimation.toSpawnedDisplayAnimation();

//Get a SpawnedDisplayAnimation from cache or storage (cache prioritized)
SpawnedDisplayAnimation cacheOrStorage = DisplayAnimationManager.getSpawnedDisplayAnimation("animationTag", LoadMethod.LOCAL);

//Get a SpawnedDisplayAnimation ONLY if cached
SpawnedDisplayAnimation cachedOnlyAnimation = DisplayAnimationManager.getCachedAnimation("animationTag");


//Now the SpawnedDisplayAnimation can applied to SpawnedDisplayEntityGroups or be used in DisplayAnimators and/or DisplayAnimatorStateMachines
```

## Applying Animations to SpawnedDisplayEntityGroups
```java
//This is a quick way to start an animation on a SpawnedDisplayEntityGroup
spawnedDisplayEntityGroup.animate(spawnedAnimation);

//Starts a looping animation on a SpawnedDisplayEntityGroup
spawnedDisplayEntityGroup.animateLooping(spawnedAnimation);

//Both #animate() and #animateLooping() return a DisplayAnimator (discussed further in the next section)
//DisplayAnimators are the object that actually control the animation
DisplayAnimator displayAnimator = spawnedDisplayEntityGroup.animate(spawnedAnimation);

//Display an animation frame on a group
//Frame 6
int frameID = 5; //5 is the frame ID (index), but it is the 6th frame of the animation
boolean showAsync = false;
SpawnedDisplayAnimationFrame frame = spawnedAnimation.getFrames().get(frameID);
spawnedDisplayEntityGroup.setToFrame(spawnedAnimation, frame, showAsync)

//Stop animation (2.6.1 or earlier)
boolean removeFromStateMachine = false;
spawnedDisplayEntityGroup.stopAnimation(removeFromStateMachine);

//Stop ALL Animations (2.6.2 or later)
spawnedDisplayEntityGroup.stopAnimations(removeFromStateMachine);

//Stop Single Animation (2.6.2 or later)
//This stops the animation being controlled by a DisplayAnimator
spawnedDisplayEntityGroup.stopAnimation(displayAnimator);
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
linearAnimator.play(spawnedGroup, 5); //5 is the frame ID (index), but it is the 6th frame of the animation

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