# Ghosts 'n Goblins Inspired Game (超魔界村)

<img width="694" alt="deleteme" src="https://github.com/user-attachments/assets/8e177d6b-616f-4917-984d-64c11744c577">

## What is Ghosts 'n Goblins?

- Difficult side scrolling game
- [Wikipedia](https://en.wikipedia.org/wiki/Super_Ghouls_%27n_Ghosts)
- The actual game on SNES emulator ([playable on PC  browser only](https://www.retrogames.cz/play_1059-SNES.php))

## Why make a game?

I'm mainly a frontend developer so I've never had the opportunity to learn how to develop a game. It seemed interesting so I decided to make Ghosts 'n Goblins inspired game. I'm currently [streaming my progress on twitch](twitch.tv/perry_frontend). Wish me luck!

Also, added a State machine design document for the main character using figma: https://www.figma.com/board/fgZNlvGjQ4IUodw0UtE1vd/User-Flow-Diagram?node-id=0-1&node-type=canvas&t=DrDllv49SRuGgHZD-0

## Goal

- To make one stage that is playable with a start and end

# TODO (Current Progress)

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
- [ ] Tilemap Stage
  - [ ] design a proper stage 1
  - [ ] Add pillars to jump on to test jump accuracy and game feel
- [ ] HUD
  - [ ] Show a lives counter
- [ ] Make a Management System
  - [ ] Need to add: 
    - [ ] lives counter
    - [ ] continues counter
    - [ ] weapon on screen counter
    - [ ] lives counter
  - [ ] Add a continues counter
- [ ] Game logic
  - [x] If player falls to the abyss, LOSE!
  - [x] If player gets hit by enemy, LOSE!
  - [x] If weapon hits enemy, remove enemy and weapon
  - [ ] If player loses all lives, display GAME OVER screen
    - On GAME OVER screen, if the user selects CONTINUE?!, the game will dedut one continue and start at the beginning of stage
    - On GAME OVER screen, if the user selects "Go Back to Title Screen", send user back to the title screen
- [ ] Add Music
  - [x] Stage 01 Music
  - [ ] Boss Music
  - [x] Title Music
  - [x] Game Over
  - [x] Lose game music
- [ ] Add Sounds
  - [ ] Jump
  - [ ] Player gets hit
  - [ ] Weapon Throw
  - [ ] Enemy Death sound (dust cloud explosion)
  - [ ] Weapon Throw
  - [x] Pause sound
- [ ] Add a debug mode so that I can make sure everything is going as planned
- [ ] Create a WIP Game Title and an elevator pitch for the game
- [ ] After 80% progress, lets make screenshots!
- [ ] dust cloud for defeating something
  - [ ] normal enemy
  - [ ] Boss
- [ ] add spawn points for enemies on stage (might need to make a component for this?)
- [ ] Prevent zombies from falling off stage


## Would Be Cool if... And if I had time...
- [ ] add stage select and a to be continued
- [ ] Add basic lore
- [ ] Dialogue before the start of a stage
- [ ] Arcade-style opening with cutscenes
- [ ] Add weapons
  - [ ] Make weapons pickup-able
  - [ ] add lance
  - [ ] Castlevania whip
  - [ ] Sword
  - [ ] Troll weapon 1 (Weapon that throws backwards)
  - [ ] Troll weapon 2
  - [ ] Troll enemy spells
    - [ ] An attack spell that switches your direction inputs
- [ ] Make a WIP game name
- [x] Add State machine
- [ ] Add controller support
- [ ] Add Michael Jackson sprite from Sega Genesis
- [ ] Make a Game Design Document
- [ ] Add a Stage 1 Boss Character (Michael Jackson????)
- [ ] Menus
  - [ ] Start menu
  - [ ] Pause menu
- [ ] Parallax scrolling
- [ ] Allow player one Prince of Persia: Sands of Time-like per stage
- [ ] Add load/save logic which will go back to previously played stage
- [ ] When defeating an enemy, the Wilhelm Scream plays (Only in dev mode, maybe?)
- [ ] polish up the player movement 
  - [ ] when holding left and right...
  - [ ] when mashing the throwing weapons standing up and then hit crouch while standing...
  - [ ] Pause for a moment when double jumping

## Other 
- Version Control, releases, and tags with github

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