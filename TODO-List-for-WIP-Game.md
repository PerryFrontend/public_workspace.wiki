# Ghosts 'n Goblins Inspired Game (Knights 'n Phantoms)

<img width="694" alt="deleteme" src="https://github.com/user-attachments/assets/8e177d6b-616f-4917-984d-64c11744c577">

## What is Ghosts 'n Goblins?

- Difficult side scrolling game
- [Wikipedia](https://en.wikipedia.org/wiki/Super_Ghouls_%27n_Ghosts)
- The actual game on SNES emulator ([playable on PC  browser only](https://www.retrogames.cz/play_1059-SNES.php))

## Why make a game?

I'm mainly a frontend developer so I've never had the opportunity to learn how to develop a game. It seemed interesting so I decided to make Ghosts 'n Goblins inspired game. I'm currently [streaming my progress on twitch](twitch.tv/perry_frontend). Wish me luck!

Also, added a State machine design document for the main character using figma: https://www.figma.com/board/fgZNlvGjQ4IUodw0UtE1vd/User-Flow-Diagram?node-id=0-1&node-type=canvas&t=DrDllv49SRuGgHZD-0

# About Phase 1

- Timeline: 2 months (2024/9 to 2024/11)

## Goal for Phase 1
- To make one stage that is playable with a start and end
- It will be a protoype of the game. It will be using borrowed assets to see if I can actually make a game.

## Phase 1 TODO List for Prototype

## MUST

- [x] Add Arthur (main character) Sprite using photopea
- [x] Add player functionality
  - [x] Run
  - [x] Horizontal Jump
  - [x] Vertical Jump
  - [x] Horizontal Double Jump
  - [x] Vertical Double Jump
  - [x] Crouching
  - [x] Throw weapon
  - [x] Crouch throw weapon
- [x] Add State machine
  - [x] Player
  - [x] Enemies
  - [x] Boss
- [x] Add enemy functionality
  - [x] Attack
  - [x] Idle
  - [x] Walking / Dancing
  - [x] Flying
- [x] Add enemies
  - [x] Medusa head
  - [x] Red Armerer
  - [x] Bee that fly and chase player
  - [x] Boss 1
  - [ ] [Next time!!] ~Short enemy (for crouch attack)~
  - [x] Zombies (forever spawning)
- [x] Tilemap Stage
  - [x] design a proper stage 1
  - [x] Add pillars to jump on to test jump accuracy and game feel
- [x] HUD
  - [x] Show a lives counter
- [x] Make a Management System
  - [x] lives counter
- [x] Game logic
  - [x] If player falls to the abyss, LOSE!
  - [x] If player gets hit by enemy, LOSE!
  - [x] If weapon hits enemy, remove enemy and weapon
  - [x] If player loses all lives, display GAME OVER screen
    - [x] On GAME OVER screen, if the user selects CONTINUE?!, the game will dedut one continue and start at the beginning of stage
    - [x] On GAME OVER screen, if the user selects "Go Back to Title Screen", send user back to the title screen
- [x] Add Music
  - [x] Stage 01 Music
  - [x] Boss Music
  - [x] Title Music
  - [x] Game Over
  - [x] Lose game music
- [x] Add Sounds
  - [x] Pause sound
- [x] Add a debug mode so that I can make sure everything is going as planned
- [x] if not in debug mode, hide state names
- [x] Create a WIP Game Title
- [ ] make an elevator pitch for the game
- [ ] After 80% progress, lets make screenshots to add to Wiki
- [ ] dust cloud for defeating something
  - [ ] normal enemy
  - [ ] Boss
- [x] add spawn points for enemies on stage (might need to make a component for this?)
- [x] add check points
- [x] after defeating the boss: Next, cut scene starts. the player walks off screen and fade to black
- [x] make a 3 or 5 minute game 
- [x] Prevent zombies from falling off stage
- [x] when boss starts, lock screen so that player can't go all the way back
- [x] Add a Stage 1 Boss Character
- [x] Add controller support
- [x] Menus
  - [x] Start menu
  - [ ] Pause menu
  - [x] Thanks for playing
  - [x] Game over menu
- [x] Parallax scrolling
- [x] Add a Thank you for playing screen - similar to [Here](https://youtu.be/4vhD7ABCYso?si=B_1CStdHfKTiwskL) at 21:26. Also show it when you select "go back to title screen" and add a QR code to the questionnaire"asking for their discord Id or social media contact link

# About Phase 2

- Timeline: 2 months (2024/12 to 2025/2)

## Goal for Phase 2
- To add 10 weapons
- To polish a ton of things (example: enemies, fix known bugs, etc)
  
## Phase 2 TODO List for Prototype

## MUST
- [ ] HUD
  - [ ] fix the camera to be similar to GnG and Castlevania
  - [ ] Add 5 minute timer
- [ ] add 2 hp
  - [ ] if player gets hit, make them flash and put them in an invulnerable state
- [ ] rework the lovezone
  - [ ] there should be two types of enemy hurtboxes
    - [ ] one that kills you in one hit (hazards, falling to the abyss, etc)
    - [ ] one that takes 1 HP
- [ ] add 10 weapons
  - [ ] lance
    - slow
    - only 2 on screen at a time
  - [ ] bow
    - shoots upward
    - only two at a time
  - [ ] 
- [ ] add items which appear after defeating enemies but make them rare... I don't want people farming...
  - [ ] items DO NOT disappear (including weapons)
  - [ ] red wine
    - heals player
    - makes them drunk so it will reverse their controls
  - [ ] rare item that let's you reverse time if you die
    - [ ] icon appears in the HUD if you collect it
  - [ ] apple / food???
    - heals player
- [ ] add chests
  - [ ] when opening chest, a random weapon appears
- [ ] polish
  - [ ] make weapon not able to go through platform and walls
  - [ ] Enemy Death sound
  - [ ] after defeating boss, key drops down. Main character walks forward and screen fades away 
  - [ ] Add the "tink" sound to things that are undamagable
  - [ ] Add ladder climbing for player
  - [ ] polish up the player movement 
    - [ ] when holding left and right...
    - [ ] when mashing the throwing weapons standing up and then hit crouch while standing...
  - [ ] Pause for a moment when double jumping
- [ ] Add enemies
  - [ ] make metal Medusa that can't die and does a clank sound when hit with a weapon 
  - [ ] Add big enemy 
    - [ ] dies after 10 hits
    - [ ] charges player
- [ ] Add Sounds
  - [ ] Jump
  - [ ] Player gets hit
  - [ ] Weapon Throw
  - [ ] Enemy Death sound (dust cloud explosion)
  - [ ] Weapon Throw
- [ ] Fix known bugs important
  - [ ] TODO
  - [ ] TODO
  - [ ] TODO
- [ ] More fun platforming
- [ ] Make a debug room to test features
- [ ] add an input command that displays the player's inputs for debugging (I think I saw a godot tutorial on this on youtube)
- [ ] a tutorial like in old arcade games to show how the game mechanic work. I want to showcase:
  - [ ] Ask user do they need the tutorial? Yes or no?
  - [ ] horizontal jump
  - [ ] vertical jump
  - [ ] double horizontal jump
  - [ ] double vertical jump
  - [ ] weapons (including troll weapons)
  - [ ] About lose condition in game
- [ ] add more platforming
  - [ ] make platforms going in a circle to navigate through
  - [ ] Make falling platforms that start falling when you walk on them 
    - [ ] make it like that psylocke stage in X-Men SNES
- [ ] to be continued screen
- [ ] add a teaser for after defeating the boss, pick between two paths. Easy and hard stage, like Castlevania 3
- [ ] Add weapons
  - [ ] Make weapons pickup-able
  - [ ] add lance
  - [ ] Castlevania whip
  - [ ] Sword
  - [ ] Troll weapon 1 (Weapon that throws backwards)
  - [ ] Troll weapon 2 (Weapon that throws upward)
  - [ ] Boomerang
  - [ ] Bad weapon (similar to scythe)
  - [ ] Troll enemy spells
    - [ ] An attack spell that switches your direction inputs
- [ ] Having an Options Menu
  - [ ] Full Screen or Windowed
  - [ ] Sound / Music
- [ ] Game remembers the options you select in the Options Menu
- [ ] Make visual checkpoints
- [ ] make player have 2 health points and change clothes after getting hit 
- [ ] Make Assests with Aseprite
  - [ ] PerryFrontend logo to show after Godot logo appears
  - [ ] Game Title logo 
  - [ ] Game Icon Icon


## Bonus:
- [ ] boss stage with camera locked. After boss fight, orb falls down and web collected, player walks off and screen fades
- [ ] screen transition jumping between scenes 
- [ ] add a stage intro of arthur jumping over something with double jump🙏
- [ ] adding a whip weapon 
- [ ] adding a troll weapon that throws the weapon behind you
- [ ] make a "go to next stage" area. Song changes as you approach it. Might need a ladder 🤔
- [ ] merge, release, and tag this version of the game

## Would Be Cool if... And if I had time...
- [ ] after godot logo, display a "made by PerryFrontend" logo
- [ ] pause menu that has an options menu and a "go to title screen"
- [ ] mini-boss: firebrand
  - [ ] he is sleeping
  - [ ] if hit, HE IS A HUGE PROBLEM
  - [ ] similar to the witch from L4D
  - [ ] have him spawn between 20 different locations 
- [ ] button setup like in fighting games


## Bugs to Fix
- [ ] Pressing down while in a area2D switches the collision shapes which causes the bodyEntered function to rerun
- [ ] After cutscene, player is stuck in place
- [ ] killing 1 enemy with multiple several weapons messes up the weaponCount counter
- [ ] Getting killed by an enemy from the top of the main character locks the game
- [ ] Bee does not go STRAIGHT towards you and gets caught on ledges easily
- [ ] Pressing forward and jump at the same time does not jump forward :/
- [ ] Stage invisible walls are not aligned correctly
- [ ] 
- [ ] 

## Lore / Story stuff
- [ ] Add basic lore
- [ ] Dialogue before the start of a stage
- [ ] Arcade-style opening with cutscenes
- [ ] add a to be continued
- [ ] ~Make a Game Design Document~
- [ ] Allow player one Prince of Persia: Sands of Time-like per stage
- [ ] Add load/save logic which will go back to previously played stage
- [ ] When defeating an enemy, the Wilhelm Scream plays (Only in dev mode, maybe?)
- [ ] Think about the philosophy for the game 🤔🤔🤔 
- [ ] if player collects vodka, adds drunk mode
- [ ] if a stage that requires light, make light sources available. Only facing direction is viewable like that one zombie game

## Other 
- [ ] Version Control, releases, and tags with github

## Milestones

### 2024/9/9
Start making my game using Unreal Engine

### 2024/9/13 
Decide to switch to Godot Engine because I want to reduce gamedev struggles by working with Git (Version Control System)

### 2024/9/14 
Very low expectations first Twitch stream working on my game using godot! 1 viewer! ٩(ˊᗜˋ*)و 

### 2024/10/12 
- Completed my player state machine! Feels good to move and maneuver 
- I got 20 twitch followers! I'm slowly getting used to streaming. Thank you so much everyone for giving advice about gamedev and twitch!

### 2024/10/13
- I was able to speak with and thank the person who inspired me to start making my own game ＼(^o^)／

### 2024/10/19
- Since I don't have this to be a "forever project" that never gets done, I decided to stop dilly-dallying and set 2014/11/12 to be my due date for the complete of the prototype (v0.1.0)

### 2024/11/12
- Finally finished prototype v0.1.0 with:
  - one stage
  - enemies
  - boss
  - playtest survey

### 2024/11/13

- Went to an indie developer event where I setup my 2012 Macbook Air and a ps4 controller and had people play my prototype game
- Things I learned from people playing my game:
  - My game seems to be difficult for people who are not used to games that require slightly strict precision but it was amazing watching them learn and get better. I love that <3
  - People who play precision games pick up my game very quickly
  - Watching people play my game is the best way to get feedback. It was interesting to see how various people approach problem solving throughout the game. I can see why people become game developers.
- Sidenote: I completely overestimated how much I will get completed. Gamedev is tough but it was very rewarding seeing people play my game while also learning 
