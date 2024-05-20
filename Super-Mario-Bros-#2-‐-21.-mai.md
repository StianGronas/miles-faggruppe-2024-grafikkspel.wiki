Super Mario Bros is one of the most iconic and well-known games of all time. Nintendo released the game on the NES in 1985. The game and the console helped revitalize the US video game market after the crash of 1983. There are now more than 20 games in the Super Mario series.

Fun fact: Super Mario Bros has been optimized by speedrunners. If you spend multiple years practicing, then you might be able to beat the game in only 4 minutes and 54 seconds! Re-creating the game is probably less work…

[Lenke til verdensrekorden.](https://www.youtube.com/watch?v=Khu9BB2g4Ks)

Du kan spele spelet på:
- NES
- Nintendo Switch Online
- Wii / Wii U / 3DS - Virtual Console (via homebrew)
- Eller emulator ;)

### For 3D (Godot / Three.js):
- Husk å "låse" alt til 1 akse i origo eks. z = 0 og kun plasserer objekt i x/y
- Eit alternativ er også å gjere det 3D / "isometrisk" og lage noko som liknar på Super Mario 3D Land (3DS) / Super Mario 3D World (Wii U / Switch)
  - https://www.youtube.com/watch?v=QlniEA5o2Kw
  - https://www.youtube.com/watch?v=OPAQA_P_RQY
  - https://www.youtube.com/watch?v=9mNWNYelWq0

### Tutorial Godot:
- Denne er veldig bra og "løyser" mange av deloppgåvene her: https://www.youtube.com/watch?v=LOhfqjmasi0
  - **Kan også bli brukt av dei som bruker ThreeJS for å få inspirasjon til generelle konsept**
- Sjå også GDScript tutorial frå samme skapar her: https://youtu.be/e1zJS31tr88?si=bERMRUfP95spdeFH

### Goal:
* Create a 2D character controller. Mario should be able to walk, run, and jump.
  * **Godot:**
    * CharacterBody for Mario
    * Når ein lager script kan ein bruke `Basic Movement` template som inkluderer eit lite eksempel på bevegelse / hopp, bruk gjerne dette og utvid
    * YT Tutorial -> Player 1.0 og Player 2.0
  * **Three.js:**
    * Bruke [Raycaster](https://threejs.org/docs/#api/en/core/Raycaster) til å sjekke om ein treffer eit objekt og ikkje la y posisjon (om y er opp) gå under objektet?
      * Alltid plassere raycaster på posisjon til mario, la den peike ned (eks. negativ y) 
      * Noko gammal kode frå eit prosjekt her, denne lar ikkje y-fart bli negativ om den er over eit objekt: https://github.com/hvl578007/DAT155_Innlevering_6/blob/master/js/Spel.js#L266
    * Bruke noko fysikk-bibliotek? https://threejs-journey.com/lessons/physics#libraries
  * **Generelt:**
    * Lage enkel state machine / bruke flagg for å spesifisere om Mario går, spring eller hopper. Sjå meir her: https://gameprogrammingpatterns.com/state.html
    * La kamera følge Mario -> putt kamera under Mario noden i scene-grafen
* Create a single level. You can make world 1-1, or design your own level. The level should be made up of textured tiles. There will also be some special elements:
  * Add “question mark” boxes. These will contain coins or power ups.
  * Add warp pipes. Mario should be able to enter these by pressing the “down” button. He will exit a pipe somewhere else on the map.
    * Kan eks. "jukse" og flytte Mario til ein annan del av scenen. Eks. om hovedverden begynner i x = 0, kan denne vere i eks. x = -1000
  * At the end of the level should be a castle and a flagpole. Touching the flagpole will end the level.
    * Godot -> get_tree().reload_current_scene() evt. timer først + tekst
    * Kan loade ny scene om ein kjem så langt også
    * Tutorial -> Dying 1.0
  * [Kart over world 1-1](https://nesmaps.com/maps/SuperMarioBrothers/SuperMarioBrosMap1-1.png)
  * **Godot:**
    * 3D - GridMap: https://docs.godotengine.org/en/stable/tutorials/3d/using_gridmaps.html
    * 2D - TileMap: https://docs.godotengine.org/en/stable/tutorials/2d/using_tilemaps.html
    * Evt. StaticBody for alt
    * Raycaster for å sjekke kva ein treff
    * Bruke [move_and_collide()](https://docs.godotengine.org/en/stable/tutorials/physics/physics_introduction.html#move-and-collide) for å sjekke kva ein traff (NB! kan vere litt vanskeleg å bruke / ikkje alltid "korrekt objekt" som treff)
    * Area2D/3D på objektet, leggje til Signal som kjører kode når eitt objekt er inni området. Kan bli brukt for coins f. eks. eller andre pickups. Kan også bli brukt til blokker (Area stikker ut under den solide blokka).
    * Vil anbefale tutorialen på starten -> Worldbuilding 1.0 og 2.0 / Pickups / Platforms
  * **Three.js:**
    * Bruke objekt som Raycaster vil "treffe" (trur den kan treffe alt i scenen?)
    * Noko fysikkbibliotek?
  * **Assets:**
    * 3D platformer kit: https://kenney.nl/assets/platformer-kit
    * 2D platformer kit (er fleire): https://kenney.nl/assets/pixel-platformer
    * Andre assets: https://kenney.nl/assets

* Add enemies to the level. Goombas will walk in a straight line and turn around when they hit something. Jumping on a Goomba will squash it. Koopas will retreat into their shell when stomped on. The shell will move when hit again.
  * **Godot**
    * Raycast til å sjå om den treff ein vegg, ein som peiker mot venstre -> skal ha retning høgre ved treff | peiker mot høgre -> retning venstre ved treff.
    * Tutorial -> Enemy
* Add power ups. A mushroom will cause Mario to increase in size. Feel free to add stars or fire flowers as well.
  * Godot -> Area2D/3D på noden -> signal som kjører kode for å endre property i karakteren?
  * ThreeJS -> Raycast / Fysikkbibliotek?
* Make your own sprites, sound effects, and music. Pay special attention to the artwork for repeating tiles, pattern should look good when repeated.
  * Tutorial -> Audio (Godot)
  * ThreeJS -> Sjå på Audio klassene: https://threejs.org/docs/#api/en/audio/Audio
* Add a life counter and level timer. Mario will die if the timer reaches zero before he finds the level exit.
  * Godot -> Timer + Signal ved timout
  * Godot -> Label / UI element: https://threejs.org/docs/#api/en/audio/Audio
  * Sjå også Tutorial -> Text / Score
  * ThreeJS -> sjå f. eks. Creating Text: https://threejs.org/docs/#manual/en/introduction/Creating-text

### Stretch goal:
* Make all of the background art for the level.
* Make an animated sequence at the end of the level. Touching the flagpole should cause the flag to drop before Mario walks into the castle, exiting the level.
* Make some more levels. Re-make an entire world, or design your own levels.



### Eksempel:
- Sjekk [20 games challenge](https://20_games_challenge.gitlab.io/games/mario/) under *Showcase*


### Andre tips:
- Kenney har starterkode for ein 3D platformer i GDScript https://kenney.nl/starter-kits