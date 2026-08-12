<img width="1202" height="735" alt="image" src="https://github.com/user-attachments/assets/41ce816a-6d49-4486-8a80-3c4fbb2edd3f" />

# Navigation
You can hold the middle mouse button to pan the view.  
As an alternative, you can hold shift and the right mouse button.  
Use the mouse wheel to zoom in and out.

# Rooms
Every Silly Bird Sidequest level is split up into rectangular rooms. To make a functional level, at least one room is required.  
To create a room, hold ctrl and double-click an empty space. Hold ctrl and click an existing room to select it. The currently selected room will be highlighted.  
You can hold ctrl and drag a room to move it.

# Placing tiles
Use the menu on the right to select a foreground tile sheet. You can left click to place tiles anywhere in the level.  
Placed tiles will be attributed to the currently selected room, and the room will be resized to fit all of them.  
Use right click to erase any tiles placed in the currently selected room.  
See [this guide](https://github.com/Sawkez/Silly-Bird-Maker/wiki/Importing-Custom-Tiles) to learn how to create custom tiles.

# Placing spikes
In the menu on the right, select the Special tab near the top. Then, press the Spikes to place spikes.  
Spikes can be placed in the current room using left click. However, they are placed on a finer grid than the tiles.  
Each foreground tile is split up into 9 spike tiles. You can place a spike on each individual spike tile, excluding the center.  
Spikes can be removed using right click.  

# Room properties
When you select or move a room, its properties will appear in the menu on the left.  
There, you can set the room's preferred view rectangle. This affects how much of the room the player will see in-game with the camera zoomed in. The yellow rectangle in the middle of the room represents the view rectangle.  
In the properties menu, you can also set the amount of checkpoints in the current room.

# Player spawn
The fully-opaque image of Barnaby represents where the player will spawn when loading the level in Silly Bird Sidequest.  
You can hold ctrl and drag Barnaby to change where the player will spawn. Barnaby's position also affects which room the level loads initially.  
When you ctrl-click Barnaby, his properties will appear in the menu on the left. There, you can select which upgrades the player will have when loading the level.  
The transparent images of Barnaby are spawn points. You can add or remove spawn points using the Room Properties menu.  
When the player enters a room, the closest spawn point is selected as the current spawn point. That is where the player will respawn after dying or resetting.

# Menu
There is a menu bar at the top of the window.  
You can use the Edit menu to add an upgrade pickup (subject to change). You can use ctrl to drag the pickup and access its properties.

# Miscellaneous
You can use the delete key to delete the last object you ctrl-clicked. Not all objects can be deleted.