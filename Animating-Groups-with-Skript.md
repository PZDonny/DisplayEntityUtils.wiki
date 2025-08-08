> [!IMPORTANT]
> ### You should be familiar with [Animations](https://github.com/PZDonny/DisplayEntityUtils/wiki/Using-Animations) and [Frame Points](https://github.com/PZDonny/DisplayEntityUtils/wiki/Animation-Frame-Points) before continuing

## Getting Animations
```yaml
#Get a saved animation from storage
#VALID STORAGE: local, mongo, or mysql
set {_savedanim} to saved animation tagged "myanimation" from local storage

#Create a spawned-animation from a saved-animation
#spawned-animations are what can be applied to a group
set {_spawnedanim} to {_savedanim} as spawned animation

#Get a cached spawned-animation (or optionally fallback from storage)
set {_cachedanim} to cached spawned anim "myanimation"
set {_cachedanim} to cached spawned anim "myanimation" or fallback with local storage
```

## Play Animation Frames
```yaml
#Play an animation frame on a active group
play frame with id 2 on {_activegroup} from {_spawnedanimation}

#Play an animation frame on a active group (With manually changed duration and delay)
play frame with id 2 on {_activegroup} from {_spawnedanimation} with duration 5 seconds and delay 0 ticks
```

## Using Animators
### Animators are used to control the playing state of an animation on a group/model

```yaml
#Create a linear animator
set {_animator} to linear animator using {_spawnedanimation}

#Create a looping animator (Must manually be stopped)
set {_animator} to looping animator using {_spawnedanimation}

#Play an animation on an active group
play animation on {_activegroup} using {_animator}
play animation on {_activegroup} using {_animator} starting at frame 3

#Play an animation on an active group for a player
play animation on {_activegroup} using {_animator} for {_player}
play animation on {_activegroup} using {_animator} starting at frame 7 for {_player}
```

## Stopping Animations/Animators
```yaml
stop all animations on {_activegroup}

stop animation on {_activegroup} from {_animator} #Stop a specific animator's animations

stop packet animation on {_activegroup} from {_animator} for {_player}

stop all packet animations on {_animator} for {_player}
```

## Animation Events
#### For animations played with packets, do \"`on packet`\" instead of \"`on`\"
```yaml
#-------Animation Starts-------
# Called when an animation starts
on animation start:

# Called when an animation loop starts
on animation loop start:

# Called when an animation frame starts
on animation frame start:
#------------------------------

#--------Animation Ends--------
# Called when an animation ends. This is not called for LOOPING animations
on animation end:

# Called when an animation frame ends:
on animation frame end:
#------------------------------
```

## Using Frame Points
### Frame points can only be retrieved from the `on animation frame start` or `on animation frame end` events
```yaml
on animation frame start:
    #Get the id of the frame involved in the event
    set {_frameId} to the frame id

    #Get the group involved in the event
    set {_group} to event-group

    #Get the frame involved in the event
    set {_frame} to event-spawnedframe
    
    #Get every frame point stored on this frame
    set {_framePoints::*} to {_frame}'s frame points

    #Get a single frame point with a given tag from a frame
    set {_point} to frame point with tag "mypoint" from {_frame}

    #Get the location where the point represents
    set {_loc} to {_point}'s location relative to {_group}
```