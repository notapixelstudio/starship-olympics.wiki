Instance a **Wall** scene into a Battlefield node to create a wall. Walls should be used whenever we need a solid area that cannot be passed through. If you want a pass-through area, use a [[Field|Fields]] instead.

![wall options](https://github.com/notapixelstudio/superstarfighter/blob/master/docs/wiki/wall_options.png)

A wall can be either normal or _hollow_. Hollow walls may only be used as containers for the whole level. _Offset_ and _elongation_ can be used to thicken and enlarge the outer collision shapes.

![solid wall](https://github.com/notapixelstudio/superstarfighter/blob/master/docs/wiki/solid_wall.png)
![hollow wall](https://github.com/notapixelstudio/superstarfighter/blob/master/docs/wiki/hollow_wall.png)

A wall can be _solid_ (stuff bounces when colliding) or _hostile_ (if they touch it, ships are killed and bombs are triggered).

![hostile wall](https://github.com/notapixelstudio/superstarfighter/blob/master/docs/wiki/hostile_wall.png)

To give the wall a shape, provide a suitable _GShape_ node as a child and configure it.

![wall shape](https://github.com/notapixelstudio/superstarfighter/blob/master/docs/wiki/wall_shape.png)
