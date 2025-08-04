> [!TIP]
> Use `F3+G` to view chunk borders

## Converting to a Packet-Based Group
> [!NOTE]
> You must have a group selected to do this

- Run `/mdis group topacket -confirm -keep`
  > - Add the parameter `-confirm` to confirm conversion
  > - Add the parameter `-keep` to keep the spawned group as well as the packet group
  > - Parameter order matters

  <img width="648" height="380" alt="image" src="https://github.com/user-attachments/assets/d084deb2-0ef4-4566-95f2-455e640f6d1d" />

## Removing a Packet-Based Group
- Run `/mdis group markpacketgroups`
  > This will create selectable points at every packet-based group in your current chunk
- Left Click a point to view information about its group
- `SHIFT + Right-Click` to **delete** the group

  <img width="665" height="373" alt="image" src="https://github.com/user-attachments/assets/b3c7cf02-b98b-4e4a-a353-096e0f12c9cd" />

- Run `/mdis hidepoints` to hide the points

## Showing/Hiding a Packet Based Group for yourself
- `/mdis group hidepacketgroups` → Hide all packet-based groups in your current chunk
- `/mdis group showpacketgroups` → Reveal your current chunk's hidden packet-based groups

