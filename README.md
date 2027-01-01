### GRAVITATIONAL SIMULATION GAME
Gravitational simulation game based on Newton's law (F = GMm/r²). Includes features for generating random map, non-colliding planets, camera follow, fun setting options, zoom and calculating orbits using vectors.
<img width="1748" height="915" alt="image" src="https://github.com/user-attachments/assets/35324dde-3a6f-495c-920b-6c8a39d8a67e" />
<img width="1748" height="912" alt="image" src="https://github.com/user-attachments/assets/28756301-7155-4671-aacf-113592723cf0" />


## HOW THIS WAS MADE
this project was made with pygame and physics

## play?
-**Control**:  Click, see your object, drag, then release
-**Zoom**:  Use mousewheel to zoom in and out the scene
-**Setting option**:  Click the square at the top-right corner to pause game and change the setting and click again to return to the game
-**Change option**:  Click the circle next to each options to turn on or off it
-**Resetmap**: press N
-**Pause to redrage**: press P

## setting options
-**collide**:  turn on and off the collision between object and planets
-**reaction force**:  turn on and off reaction force when object hit planet (only effective when turn on the collide)
-**reverse**:  reverse the direction of the gravitational force
-**anti gravity**:  turn on and off the gravitational force affect on the object
-**camera follow**:  turn on and off the camera follow the object
-**visible**:  turn on and off the collision between object and planets
-**planet rotate**:  turn on and off the planets rotate round a center (quite chaos and fun, I suggest you give it a test)

## rules
- **Drag range is limited** — you can't slingshot infinitely far (until you change the setting)
- **You can re-aim while the star is flying with P.** To test some new paths?
- **Press N anytime** to see will next map can satisfy you
- **Zoom in and out is a viewing mode** - you can only zoom when the project stand still and can only drag to move when the size of the screen is normal

## aim?
No winning or losing, just pure chaos. Your goal is to view interesting trajectories by gravity

## camera follow
The camera smoothly tracks the star as it moves through space.

## planet
Each planet exerts a gravitational pull on the star following Newton's law of universal gravitation:
(F = GMm/r²)
- The **faint outer circle** around each planet visualizes its mass (bigger circle = stronger gravitational force), if you can't see it just because the planet is bigger than the mass very much
- There are planets **not currently visible on screen** affect the star.
- If the object touches a planet, it **stops at the planet's edge** and now you can drag it again

## open universe
object can fly far beyond the original screen boundaries and still encounter new planets

## friendly reminder
If the star flies to somewhere with no planet, **don't close the game!**, the gravity will take it back for you

## map render
Each map is generated with:
- planets with **random** positions, sizes, and masses
- **Non-overlapping planet** algorithm to keep planets from stacking

## science
Simulate **Newtonian orbital mechanics** in real time:
- Gravitational force is calculated using vector math (`pygame.math.Vector2`)
- Velocity is integrated each frame based on the sum of all gravitational forces


## heres how to run the project
1. Choose a release

2. Download the exe file

3. Open the exe file

and enjoy

## AI DISCLOSURE
I used it to scale the number of each planet and speed
