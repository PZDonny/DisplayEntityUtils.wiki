# Plugin Config Settings (FPS and Server performance)

## `autoCulling` (Plugin Config | FPS Performance)
- ### **Allows for the player's client to hide Display Entities when they are not visible to the player**

- ### `heightCullingAdder` and `widthCullingAdder`
  - These are fixed values that will be added to the calculated culling bounds, increasing the bounds by the set value

  <br>

  <img width="857" height="195" alt="image" src="https://github.com/user-attachments/assets/ef730dbb-be68-404a-a4a5-34bc2673b778" />



## `cacheAnimations` (Plugin Config | Server Performance) → Quick Retrieval of animations useful
- When an animation is initially retrieved from its storage location, it is then stored in memory. This allows for quicker retrieval of animations, especially if the animation is stored on a database like `MYSQL` or `MONGODB`. 

> [!TIP]
> If memory usage increases heavily due to this setting, considering disabling this feature and instead store animations locally. 

![image](https://github.com/user-attachments/assets/929914e8-f6e4-4c72-8bac-3385c59922f9)


## `entity-tracking-range` (`spigot.yml` | FPS performance)

If you choose to not use packet-based groups, consider decreasing the `entity-tracking-range` value in your server's `spigot.yml` file. This can be beneficial for performance if the number of individual display entities exceeds several thousands.

![image](https://github.com/user-attachments/assets/cb453c63-e2d6-4d12-bca9-ac4bea85a567)

<sub>From [spigotmc.org](https://www.spigotmc.org/wiki/spigot-configuration/)</sub>