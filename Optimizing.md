As the number of Display Entities, and potentially the number of tasks increase, it can take a toll on server performance. Follow the tips below at your leisure as ways to improve both client and server performance.

# 1. Config Settings (FPS and Server performance)
Config options that can greatly improve performance are the `autoCulling` and `cacheAnimations` settings

### `autoCulling`
**Culling allows for the player's client to hide Display Entities when they are not visible to the player (i.e: behind walls)**

This option accepts three values:
1. `NONE` -> No culling will be performed on Display Entities
2. `LOCAL` -> Display Entities will be culled based on their scale size. (Maximum value between X and Z scale will be it's width culling value, Y scale will be its height value)
3. `LARGEST` -> The Display Entity with the largest culling value will have its culling value applied to all other displays within a group

`LOCAL` will attempt to cull entities as perfectly as possible, and should be tested before trying to use `LARGEST`

`LARGEST` is the safest option, but may potentially bring about much larger culling values than intended.

![image](https://github.com/user-attachments/assets/b5060e47-63ad-464c-9e1e-0c915b8b5c35)

<br>
<hr>
<br>

### `heightCullingAdder` and `widthCullingAdder`

The `heightCullingAdder` and `widthCullingAdder` are additional config options that can improve the effectiveness of `autoCulling`. The values set here take the culling value determined by your `autoCulling` option and adds the value set to the cullingAdder to it. 

These values have no functionality if `autoCulling` is set to `NONE`

> *If `LOCAL` determines a width of 1 and height of 2, and the `heightCullingAdder` is 0.5 and the `widthCullingAdder` is 0.25, The width will become 1.5 and the height will become 2.25*

![image](https://github.com/user-attachments/assets/5a7280c1-7a26-4729-89d9-2c8416f58cb0)

<br>
<hr>
<br>

### `cacheAnimations`
Setting `cacheAnimation` to true will allow for quick retrieval of animations. This is especially useful when needing to get animations from a storage location like `MYSQL` or `MONGODB`. 

The animations are initially retrieved from their storage location, then kept in memory and retrieved from memory any time they are needed after that. If memory usage increases heavily due to this setting, considering disabling this feature and instead store animations locally. 

![image](https://github.com/user-attachments/assets/929914e8-f6e4-4c72-8bac-3385c59922f9)


<br>
<hr>
<br>

# 2. `entity-tracking-range` (Server (and potentially FPS) performance)

Consider decreasing the `entity-tracking-range` value in your server's `spigot.yml` file. This may be beneficial for performance if the number of individual display entities exceeds several thousands.

![image](https://github.com/user-attachments/assets/cb453c63-e2d6-4d12-bca9-ac4bea85a567)

<sub>From [spigotmc.org](https://www.spigotmc.org/wiki/spigot-configuration/)</sub>


