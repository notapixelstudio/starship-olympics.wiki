Instance a **Field** scene into a Battlefield node to create a special zone. Fields should be used whenever we need a pass-through zone with special behaviors. If you want a solid area, use a [[Wall|Walls]] instead.

To give fields a shape, provide a suitable _GShape_ node as a child and configure it.

Fields can be of various types.

# Water
Thrusters are disabled or have reduced power when in water.

![water field](https://github.com/notapixelstudio/superstarfighter/blob/master/docs/wiki/water.png)

# Trigger
A trigger zone makes bombs detonate when they enter it or are created inside it.

![trigger field](https://github.com/notapixelstudio/superstarfighter/blob/master/docs/wiki/trigger.png)

# Hostile
A hostile field kills ships inside it, and also trigger bombs.

![hostile field](https://github.com/notapixelstudio/superstarfighter/blob/master/docs/wiki/hostile_field.png)
