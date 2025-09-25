# DisplayEntityUtils
**DisplayEntityUtils** is a Paper 1.20.4+ Plugin made with the intent to make manipulating display entities easier, especially when paired with models/animations created from [BDEngine](https://block-display.com). This wiki should help you get started with using this plugin and it's API.


> [!IMPORTANT]
> _Bug fixes and updates will only be made with the latest version of Minecraft in-mind. Using this plugin on older-versions of the game should be used as your own risk, as all features are not guaranteed to work. Rolling back to an older plugin version, after using a newer one may results in errors._

## Dependencies
- ### **[PacketEvents](https://modrinth.com/plugin/packetevents)**
  > **_This dependency allows for usage of packet-based display entities, and is used throughout the plugin_** 

## Getting Started
- ### **Start [here](https://github.com/PZDonny/DisplayEntityUtils/wiki/Getting-Started)**
- ### Run `/mdis` in-game to get a description for every command
- ### [Command Permissions](https://github.com/PZDonny/DisplayEntityUtils/wiki/Permissions)

## More Help?
- Explore the sidebar for help on specific topics
- Feel free to ask for help in the Discord

  [![](https://dcbadge.limes.pink/api/server/k3wtdG5fRZ)](https://discord.gg/k3wtdG5fRZ)

## Plugin API (For Developers)
[![](https://jitpack.io/v/PZDonny/DisplayEntityUtils.svg)](https://jitpack.io/#PZDonny/DisplayEntityUtils)
### API for v3.3.0+
```xml
<repositories>
  <repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
  </repository>
</repositories>

<dependency>
  <groupId>com.github.PZDonny.DisplayEntityUtils</groupId>
  <artifactId>api</artifactId>
  <version>PLUGIN-VERSION</version>
  <scope>provided</scope>
</dependency>
```

### API for versions before v3.3.0
```xml
<repositories>
  <repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
  </repository>
</repositories>

<dependency>
  <groupId>com.github.PZDonny</groupId>
  <artifactId>DisplayEntityUtils</artifactId>
  <version>PLUGIN-VERSION</version>
  <scope>provided</scope>
</dependency>
```
