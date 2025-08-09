## Using a [Display Controller](https://github.com/PZDonny/DisplayEntityUtils/wiki/What-are-DisplayControllers%3F)
```yaml
deu make {_activegroup} ride {_entity} using controller with id "mycontrollerid"

#Ride Entity Without Display Controller
deu make {_activegroup} ride {_entity}
```

## Using Follow Properties
### Make an active group respect the looking direction of an entity
  > Syntax prefixed with `ft` is how the group will follow the entity's looking direction (Body Yaw, Head Pitch, etc.)
```yaml
make {_activegroup} follow {_entity} with ft_body
make {_activegroup} follow {_entity} with ft_pitch and flip group
make {_activegroup} follow {_entity} with ft_yaw and with teleport duration of 2
make {_activegroup} follow {_entity} with ft_pitch_and_yaw and after death despawn after 2 seconds


#Combined
make {_activegroup} follow {_entity} with ft_body and flip group and using smoothness of 2 and despawn after 1 second

#Stop following entity direction
make {_activegroup} stop following
```