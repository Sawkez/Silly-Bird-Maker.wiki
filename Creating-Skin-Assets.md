To create a skin, you must create a sprite sheet corresponding to each of the player's animations:
- duck.png - plays when the player crouches.
- fly.png - plays when the player dives.
- idle.png - plays when the player is standing and doing nothing.
- jump.png
- ledge_flip.png - plays when the player is grabbing a ledge and holds the direction away from it.
- ledge_unflip.png - plays when the player is grabbing a ledge and holding away from it, then stops holding away from it.  
Note: the first frame of ledge_flip and the first frame of ledge_unflip are used for the player grabbing the ledge idly and should be the same.
- run.png
- slow_run.png - plays when the player is running slowly (just started running or is about to stop)  
Note: slow_run and run should have the same frame count and fps so the transition between them is smooth.
- slide.png
- wallrun.png
- twerk_down.png - plays when the player is twerking and crouches.
- twerk_up.png - plays when the player is twerking and uncrouches.

Creating these sprite sheets requires direct control over the color palette.  
To create them, we will use [LibreSprite](https://libresprite.github.io/#!/), which is a free alternative to Aseprite. This process is basically the same for Aseprite.  

To start, create a new sprite. Set width and height to 16, color mode to indexed, and background to transparent.

<img width="280" height="396" alt="image" src="https://github.com/user-attachments/assets/f57f074d-742b-4749-aeba-7476d4fbc734" />

Look at the color palette menu on the left of the window. Click and drag the little ```||``` at the bottom to resize the color palette until it has exactly 11 colors.  
Select a color in the palette and press the "Edit Color" button (or F4) to open a menu where you can change it.  
<img width="138" height="201" alt="image" src="https://github.com/user-attachments/assets/16ea561f-d036-44ad-aa88-e83c2d8c458e" />

Note: In Aseprite, you need to Lock the palette instead and use the color selector in the bottom left corner.  

Make sure the first color (closest to the top left corner) has the A value (transparency) set to 0. This will be your transparent background color. The rest of the colors must be opaque, but can otherwise be anything you want.  

Begin drawing your character on the canvas in the middle of the window. Do not draw the scarf, as that is overlayed by the game (we will get to that), and the player does not always have it. Once you are finished, click the New Frame button at the bottom right corner to create a new frame and continue animating.
<img width="349" height="238" alt="image" src="https://github.com/user-attachments/assets/edf8a69a-828d-47d0-bb33-446c57379720" />

The maximum amount of frames you can have is 4096.

Once you have finished the animation, go to the menu at the top of the window and click File -> Export Sprite Sheet.  
Under Sheet Type, select By Rows. Under # of Columns, select a number corresponding to your frame count on the following table:  

|Frame Count |# of Columns|
|:----------:|:----------:|
|1           |1           |
|2 to 4      |2           |
|5 to 16     |4           |
|17 to 64    |8           |
|65 to 256   |16          |
|257 to 1024 |32          |
|1025 to 4096|64          |

(This allows the sprites to be packed efficiently for the PSP, and is what the game expects)  
Then, click the Select File button and tell it to save the file as your-project/skins/your-skin/animation.png, where animation is the corresponding animation from the list above.  
<img width="470" height="473" alt="image" src="https://github.com/user-attachments/assets/59fd34c3-6fa7-4854-a688-e64062677569" />

Now, we will create the scarf data. This can be done in any image editor that supports transparency and layers.  
Open the sprite sheet you just exported from LibreSprite and create a new layer. On this layer, draw the scarf in grayscale. This color will be multiplied by the scarf color in-game, so if the scarf color is red, the white areas will become red, the gray ones darker red, and the black areas will remain black. Once you are done, hide the underlying scarfless layer and save the sprite sheet to your-project/skins/your-skin/scarf/animation.png  

Finally, we will create the scarf pin data. Simply create a new layer and, for each frame of animation, place a single white pixel in the spot where you want the scarf to be pinned for that frame. Export this layer to your-project/skins/your-skin/pin/animation.png

Repeat this process for every animation in the list.  

Optionally, you may also provide a your-project/skins/your-skin/scarf.png texture which will be stretched across the actual physical scarf. The left edge of this texture corresponds to the base of the scarf, the right edge - to its tip. Like the scarf overlay sprites, it needs to be grayscale.  

Once you are finished, see [Skin Editor](https://github.com/Sawkez/Silly-Bird-Maker/wiki/Skin-Editor) for instructions on how to import these assets into your mod.