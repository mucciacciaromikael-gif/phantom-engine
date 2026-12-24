# The Game Loop
The game loop is a `while` loop (or `requestAnimationFrame`) that measures Delta Time (`dt`).  
Delta time is generally used for fixed timesteps while variable ones will only call `requestAnimationFrame`.

## Timesteps
### Variable timestep
As fast as the screen refreshes, faster screen means faster game updating.  
Rendering should update at a variable timestep (not the game logic). When a frame drop occurs, rendering updates slower.

### Fixed timestep
Fixed interval between updates (e.g., 60 ticks per seconds (60 fps)).
The gameplay logic should update on a fixed timestep so all the math stuff doesn't slow down (and break) during a frame drop or freeze.
