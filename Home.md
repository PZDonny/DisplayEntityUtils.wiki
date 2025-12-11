# **DisplayEntityUtils**

**DisplayEntityUtils** is a Paper 1.20.4+ plugin designed to make manipulating display entities easier—especially when paired with models and animations created with [BDEngine](https://block-display.com).  
This wiki provides everything you need to get started with the plugin and its API.

> [!IMPORTANT]  
> Bug fixes and updates are only guaranteed for the latest version of Minecraft.  
> Using this plugin on older versions is **at your own risk**, as not all features are guaranteed to work.  
> Rolling back to an older plugin version **after using a newer one may result in errors**.

---

## **Dependencies**

- ### **[PacketEvents](https://modrinth.com/plugin/packetevents)**
  > _PacketEvents is required for packet-based display entities and is used throughout the plugin._

---

## **Getting Started**
- Start **[here](https://github.com/PZDonny/DisplayEntityUtils/wiki/Getting-Started)**.
- Run `/mdis` in-game to view descriptions for all commands.
- View **[Command Permissions](https://github.com/PZDonny/DisplayEntityUtils/wiki/Permissions)**.

---

## **More Help?**
- Explore the sidebar for guides on specific topics.
- Join the Discord for support:

[![](https://dcbadge.limes.pink/api/server/k3wtdG5fRZ)](https://discord.gg/k3wtdG5fRZ)

---

## **Plugin API (For Developers)**  
[![](https://jitpack.io/v/PZDonny/DisplayEntityUtils.svg)](https://jitpack.io/#PZDonny/DisplayEntityUtils)

### **API for v3.3.0+**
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