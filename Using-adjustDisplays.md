> [!WARNING]
> - **DO NOT** perform `adjustDisplays` testing on players. Use mobs (preferably a Zombie) **ONLY**
> - The groups/controllers can be used on players outside of testing

> [!NOTE]
> ### [Cap Model](https://block-display.com/bd/8609) by [Yegor_Mechanic](https://block-display.com/author/yegor_mechanic)
> ### Entity → Zombie
> ### Goal → Keep the hat visibly attached to, and aligned with, the zombie's head<hr>
> ### Requirement: A follow property (default or part) with its `followType` set to `PITCH_AND_YAW` or `PITCH`

<img width="242" height="175" alt="image" src="https://github.com/user-attachments/assets/7a7fa8a6-1618-4b2f-ab7f-79ab373e95ca" />

## `adjustDisplays` *DISABLED*
- Using `/mdis group ride -target <controller-id>` we can view how the group will look without any adjustments

- Zombie at 0 pitch
> <img width="195" height="223" alt="image" src="https://github.com/user-attachments/assets/ea6d41d5-834c-431e-9c65-24a6cbc48e01" />

- Zombie at 45 pitch
> <img width="148" height="230" alt="image" src="https://github.com/user-attachments/assets/2a109cad-c6bb-4352-8494-5639dfb8f726" />

- ### When the zombie's pitch changes, the cap does not move to a desirable position and isn't properly positioned on the zombie's head

## *ENABLING* `adjustDisplays`
<img width="215" height="399" alt="image" src="https://github.com/user-attachments/assets/cb147234-467a-4d5c-b8b0-6fc7256f0c17" />

- ### Both adjustment percentages determine how strong the adjustment should deviate from the default behavior
  - The `yDisplayAdjustPercentage` determines the local vertical offset percentage (How far the cap from the top of the zombie's head)
  - The `zDisplayAdjustPercentage` determines the local horizontal offset percentage (How far forward/backward the cap is)
  - This system is in place due to the varying shapes and sizes of models and there isn't a way to always know what values should be input.
  - It takes trial and error to find the best fitting values

> [!CAUTION]
> - The group must be dismounted with `/mdis group safedismount` before reloading your controller
> - Place the group back on the entity with `/mdis group ride -target <controller-id>`


- ### Trying different values on `zDisplayAdjustPercentage`
  - The `yDisplayAdjustPercentage` appears fine so it can stay at `100`. 

  - Only the `zDisplayAdjustPercentage`'s value will be changed

  - A value of `50` increases the problem at `pitch 45` so instead a number above `100` should be used

    <img width="149" height="275" alt="image" src="https://github.com/user-attachments/assets/067317d3-3661-4063-8373-8974be598ead" />

  - A value of `150` lessens the issue at `pitch 45` and seems perfect at `pitch 90`

    <img width="132" height="218" alt="image" src="https://github.com/user-attachments/assets/6ff6915f-28d9-4a49-8a84-4d9425841e1e" />
    <img width="139" height="203" alt="image" src="https://github.com/user-attachments/assets/1be88865-d6f5-440c-9ba2-c6f4947a8f6d" />

  - A value of `162.5` isn't too bad for both `pitch 45` and `pitch 90`

    <img width="103" height="182" alt="image" src="https://github.com/user-attachments/assets/38f41bea-586f-4ce3-81cd-acfec778fb0f" />
    <img width="117" height="171" alt="image" src="https://github.com/user-attachments/assets/601a3c35-c592-481c-8780-f828c498a267" />

  - A value of `175` is almost perfect at `pitch 45` but doesn't look too good at `pitch 90`.

    <img width="123" height="206" alt="image" src="https://github.com/user-attachments/assets/f8db4067-547d-4f31-996b-4c492a7224a3" />
    <img width="107" height="178" alt="image" src="https://github.com/user-attachments/assets/25075879-8214-4da6-94f4-2a6b81fea7dc" />

  - ### A value of `162.5` seems like the best choice.

## `groupProperties` and `defaultFollowProperties` used for this example
```yml
groupProperties:
  flip: false
  verticalOffset: -0.5
  visibleByDefault: true

defaultFollowProperties:
  followType: PITCH_AND_YAW

  deathDespawnDelay: 0

  teleportationDuration: 2

  pivotInteractions: false

  adjustDisplays:
    enabled: true
    yDisplayAdjustPercentage: 100
    zDisplayAdjustPercentage: 162.5

  stateFilter:
    states: []
    blacklist: true
```




  



