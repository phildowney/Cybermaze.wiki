# Links

[Collaboration Doc](https://docs.google.com/document/d/1YPw9mMkbeFD--F-UdAuQQ30IT71a6bHmmUDHKpESg2M/edit)

# Art

* Duck Player Sprite
* Ducking Sprite
* Level backgrounds
* Key sprites
* Door sprites
* Dialog or something?
* UI: ducks collected/rooms visited/keys collected?

# Code

* Rebinding movement to WASD/WASD + Arrows
* Room transition - leaving a room to the right, panning the camera between to the rooms? fade transition? cut transition? Celeste style transition?
* Static camera
* load multiple rooms

## TODO

### Friday

**Adam (plan) or others**

* Using Tiled to come up with the editing plan and serialized format for laying out the rooms across the whole Map
* Writing/expanding a deserializer in C#/unityland to load that data
  * Tying it into the room/mazebuilder
    * We need a consistent UUID for maze rooms between our rooms.json and our map.json (or between the structures in a single json file, etc.)

# Post MVP Ideas

* Juice up the game w/ particle explosions on lock deletion
* Consider randomly generating room backgrounds? 
* * Does this make replaying the game harder, landmarks will change
* Better approach to grid vs 16:9 than pillarboxing
* Parallax scrolling for the background whatchamacallits