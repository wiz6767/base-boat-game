# base-boat-game
the base game that is moddifiable it is a game made with love2d fraamework and can be changed to have any wrap to make it different

<img width="810" height="634" alt="yeppy" src="https://github.com/user-attachments/assets/3047ad10-98d5-4362-a08a-36fd0249f20c" />

this is what it should look like without changes


=== BOAT GAME DOCUMENTATION ===

1. GRAPHICS
- All images are made at 50x50 pixels and enlarged to 100x100 with nearest-neighbor scaling for visibility.
- Further enlargements in-game are handled dynamically via Lua.

2. DISPLAY
- Recommended resolution: 800x600. 
- Note: conf.lua is hardcoded to 800x600 unless modified. Changing resolution may make the game look weird or wonky.

3. CONTROLS
- Right (D) : Moves the ship right.
- Left (A)  : Moves the ship left.
- Down (S)  : Moves the ship down.
- Up (W)    : Moves the ship up.
- E : Increases max speed.
- Q : Decreases max speed.
- Note: The ship accelerates up to the max speed; it does not reach it instantly.

4. ENGINE INFO
- Written purely in .lua for the Love2D framework. No other engines/frameworks will work.

5. VARIABLES
- speed      : How fast the movement is currently.
- maxSpeed   : The maximum speed the entity can move.
- x          : The X coordinate where the player is located (used for hitboxes).
- y          : The Y coordinate where the player is located (used for hitboxes).
- playerImage: The sprite loaded for the player.
- accel      : The speed which the main character/object will accelerate
- decell     : The speed of which the boat slows down

6.LASTLY
- keep it fun
