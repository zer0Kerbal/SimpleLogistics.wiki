# How it works:
* Vessel must be landed (sounds familiar :D)
* Each command capsule (and probe core of course) now has Logistics Module on board (switched off by default)
* As soon as module is enabled ship becomes a part of logistics network where each vessel share same resource pool
* Resources spread evenly across all resource capacitors over network with priority to less capacitive ones. That means that resource will be drained from bigger ones first, while preserving resources in smaller ones.
![How It Works](https://i.imgur.com/FygUhoD.png)
***
* Resources spread in physical range from active vessel (~2400 meters)
* Ships with no command module (debris) always become part of network
* **WARNING!!!** This does not work in background, only on active vessel and nearby ones.
* Vessel that is not the part of network may still request resources from pool
* Compatible with Community Resource Pack, so every resource is shareable as soon it is transferable

##  Requirements:
* Module Manager
* ToolbarController
* ClickThroughBlocker
