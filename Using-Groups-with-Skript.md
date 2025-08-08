## Getting Active Groups (Models)
```yaml
# Get the selected spawnedgroup of a player
set {_playerSelectedGroup} to player's selected spawned-group

#Get the nearest spawnedgroup from a location
set {_nearestGroup} to nearest spawnedgroup within 4 blocks of {_location}

#Get nearest spawnedgroups from a location
set {_nearestGroups::*} to all all spawnedgroups within 6 blocks of {_location}

#Get a savedgroup from storage
#VALID STORAGE: local, mongo, or mysql
set {_savedGroup} to saved group tagged "mygroup" from local storage

#Create a spawned group from a saved group
set {_spawnedgroup} to {_savedgroup} spawned at {_location}

#Create a spawned group from a saved group (with spawn settings)
set {_settings} to new group spawn settings
set {_settings}'s to visible by default #Makes the group visible by default (This is already the default setting property)
set {_settings}'s interactions to visible by default #Makes the group's interactions hidden by default
set {_settings}'s billboard to center for parts with tag "pivotpart"

set {_spawnedgroup} to {_savedgroup} spawned at {_location} with {_settings}

#Create a packed based group from a saved group
set {_packetgroup} to packet based {_savedgroup} spawned at {_location}
```

## Getting Active Parts (Display/Interaction entities of a group)
```yaml
#Get parts of a group
set {_parts::*} to {_group}'s parts

#Get parts of a spawned selection
set {_parts::*} to {_selection}'s parts

## Get SPAWNED part from a Display/Interaction entity that is in a group
set {_spawnedpart} to {_display}'s spawned part

## Get the entity of a SPAWNED part
set {_entity} to {_spawnedpart}'s entity
```

## Manipulating an Active Group/Selection/Part
```yaml
# {_active} refers to an active group, active part selection, or active part

#Glowing
deu make {_active} glow
deu make {_active} glow for 35 ticks
deu make {_active} unglow
deu make {_active} glow for {_player}
deu make {_active} glow for {_player} for 10 ticks

#Glow Color
set {_active}'s deu glow color to red
set {_color} to {_active}'s deu glow color #Applies to active groups and parts

#Billboard
deu set {_active}'s billboard to vertical
deu set {_active}'s billboard to center for parts with tag "pivotpart" #Applies to active groups and selections

#Change Direction (Pitch/Yaw)
deu set {_active}'s pitch to -90
deu set {_active}'s yaw to 35
deu set {_active}'s yaw with interaction pivot to 35 #Applies to active groups and selections or Interaction parts

#Show/Hide
deu show {_active} to player
deu hide {_active} from player

#Get/Set Spawned Group Tag
set {_groupTag} to {_spawnedgroup}'s tag
set {_spawnedgroup}'s tag to "newTag"

#Teleport Active Group
deu teleport {_activegroup} to {_location}

#Get Active Group's Location
set {_location} to {_activegroup}'s true location

```

## Unregistering an Active Group
```yaml
#Unregister an active-group
unregister {_activegroup}

#Unregister a spawned-group, and despawn. This is not required for packet-based groups
unregister {_spawnedgroup} and despawn

#Unregister a spawned-group, and despawn with forced chunk loading. This is not required for packet-based groups
unregister {_spawnedgroup} and despawn with forced chunk loading
```