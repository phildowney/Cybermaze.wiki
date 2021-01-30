# Links

[Collaboration Doc](https://docs.google.com/document/d/1YPw9mMkbeFD--F-UdAuQQ30IT71a6bHmmUDHKpESg2M/edit)

# Art

* ~~Duck Player Sprite~~
* ~~Ducking Sprite~~
* Level backgrounds
* Key sprites
* Door sprites
* Dialog or something?
* UI: ducks collected/rooms visited/keys collected?

# Code

* ~~Rebinding movement to WASD/WASD + Arrows~~
* ~~Room transition - leaving a room to the right, panning the camera between to the rooms? fade transition? cut transition? Celeste style transition?~~
* ~~Static camera~~
* load multiple rooms

## TODO

### Friday

**Adam (plan) or others**

* Using Tiled to come up with the editing plan and serialized format for laying out the rooms across the whole Map
* Writing/expanding a deserializer in C#/unityland to load that data
  * Tying it into the room/mazebuilder
    * We need a consistent UUID for maze rooms between our rooms.json and our map.json (or between the structures in a single json file, etc.)
* Can specify some attributes of the rooms, like what kind of wall each wall is (wall, locked door, open door, hidden door); background image, any special location detail attributes
* Refer to Google doc for some other requirements

### Eventually

* Create a separate Game.scene or Room.scene or something, which is just the player and no maze-building mouse interaction.
  * This scene needs to load the rooms.json and map.json, set score, place player in starting room, start any other logic
  * Can copy much of our MazeBuilder code and attributes over.

* Implement the game room layout (https://cdn.discordapp.com/attachments/803100618171482143/803796763470725130/142711782_234449738234043_1982063590907340426_n.png) in the above format/Tiled.

* When reaching a valid door, we need to transition to next room. This can either be a scene load of Room with the 'new' starting data/progress if we're doing a clean cut, or it can all be one map and we just need to shift the camera and player instantly (though this lets us camera tween too)

# Post MVP Ideas

* Juice up the game w/ particle explosions on lock deletion
* Consider randomly generating room backgrounds? 
* * Does this make replaying the game harder, landmarks will change
* Better approach to grid vs 16:9 than pillarboxing
* Parallax scrolling for the background whatchamacallits
* Ducklings to wander around in their respective rooms
* Light up tiles you walk over