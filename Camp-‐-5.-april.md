# Breakout

https://20_games_challenge.gitlab.io/games/breakout/

Andre eksempel (er også på sida^^):

- https://www.crazygames.com/game/atari-breakout
- https://store.steampowered.com/app/1714190/Breakout_Recharged/

Kan gjerne bruke 3D eller 2D (alt må vere på samme akse i 3D X/Y/Z alt etter kor ein plasserer kamera).

## Goals
* Create a game space with walls and a ceiling.
* Add a paddle that can be moved left and right via player inputs.
* Add a ball that will bounce off of the paddle, walls, and ceiling.
* Add square game objects (bricks) into the top of the game space. 
  (The original game had eight rows of 16 bricks each, though you can change the number of bricks depending on the size of the game space)
* Enable the ball to bounce off of the bricks. When the ball bounces, the brick should disappear.
  * Breaking a brick should add to the player’s score.
  * The ball’s speed should increase as bricks are broken.
* The score should be displayed, as well as a life counter. The player starts with three lives. If the player misses the ball, a life should be subtracted. When all lives are used, the game ends.

## Stretch goals
* Save the high score between play sessions and display it alongside the player score.
* Add different colors to the bricks in the rows. (The original game was black-and-white, but had a colored film on the screen, simulating colored rows of bricks)
* The paddle should get narrower once the ball reaches the ceiling.

## Andre mål
* Powerups (fleire baller, større "paddle" etc.)
* Sound effects (ball treffer paddle / blokker) og musikk
* Fancy lyseffekter
* Teksturer / normal maps / specular maps etc. på blokker / ball / paddle

## Andre tips
* Vinkel på sprett på ballen når den treff paddle (vil nok variere frå "kopi til kopi" og spel til spel)
  * Midten: ~90 grader rett opp (0 grader til høgre)
  * Venstresida: spretter mot venstre og lengre mot venstre = mot 180 graders vinkel
  * Høgresida: spretter mot høgre og lengre mot høgre = mot 0 graders vinkel
* Fysikk:
  * Godot - https://docs.godotengine.org/en/stable/tutorials/physics/physics_introduction.html
  * three.js - https://threejs-journey.com/lessons/physics#libraries

# Spel frå campen

- Kristian: https://kristian.hiim.no/breakout/ (Web / Kode)
- Stian: https://github.com/StianGronas/miles-faggruppe-grafikkspel-2024-stian/tree/main/Godot/breakout-milescamp2024 (exe / Kode)