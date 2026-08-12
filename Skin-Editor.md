<img width="1202" height="735" alt="image" src="https://github.com/user-attachments/assets/d6d174ff-f9d6-4506-8225-1fd62d458c88" />

You can create custom skins for use in Silly Bird Sidequest using the Skin Editor.  
Follow [this guide](https://github.com/Sawkez/Silly-Bird-Maker/wiki/Creating-Skin-Assets) to create all the necessary assets.  

You must use Edit -> Reload images in the menu bar at the top of the window every time you change any of the sprites to see the changes.  

# Preview
The left column is the Preview. At the top of the preview, you can see your animation. Below that, you can see the scarf.  
At the bottom of the Preview Column are some options. There you can choose which animation to display, whether to display the scarf and its pin position.  
The little square is the scarf's pin position. This is where the scarf's base will be positioned in-game.

# Color Palette
At the top of the center column is the color palette editor. Click any of the colors to change the corresponding color in the palette.  
This defines the skin's default color palette, though the player will be able to change it once in-game.  
You may use Edit -> Import palette from texture to load the actual colors you used in the sprite.  

# Scarf Properties
At the bottom of the center column is the scarf editor, with the following options:  
- Segment length: determines the length of each physically simulated segment of the scarf. There are 10 segments, so the scarf's actual length is 10 times the length of the segment.
- Base and tip thickness: these determine the thickness along the scarf. If the base thickness is higher than the tip thickness, for example, the scarf will be thicker the closer it is to the player.
- Weight: determines how much the scarf is affected by wind (0% - fully affected; 100% - not affected).
- Charged scarf color: determines the scarf color when the player's dash is available.
- Discharged scarf color: determines the scarf color when the player's dash is not available.
  
# Skin Properties
At the top of the right column are the skin properties. Here, you can disable twerking.  
The "Run footstep frames" and "Slow run footstep frames" text fields specify at which frames of the run and slow run animations the footstep sound will be played, separated by commas.

# Animation Properties
At the bottom of the right column are the animation properties. Here, you can configure each individual animation - set its speed in Frames Per Second (FPS), the amount of frames in the animation, and whether it loops or holds the last frame upon finishing.