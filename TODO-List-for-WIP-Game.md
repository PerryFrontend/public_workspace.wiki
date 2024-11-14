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
- [ ] boss needs polish during boss battle
- [x] HUD
  - [x] Show a lives counter
- [ ] Make a Management System
  - [ ] Need to add: 
    - [ ] lives counter
    - [ ] continues counter
    - [ ] weapon on screen counter
    - [x] lives counter
  - [ ] Add a continues counter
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
- [ ] Add Sounds
  - [ ] Jump
  - [ ] Player gets hit
  - [ ] Weapon Throw
  - [ ] Enemy Death sound (dust cloud explosion)
  - [ ] Weapon Throw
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
- stage select for stage two
- [x] after defeating the boss: Next, cut scene starts. the player walks off screen and fade to black
- [x] make a 3 or 5 minute game 
- [ ] add 2 hp

## Bonus:
- [ ] add an input command that displays the player's inputs for debugging
- [x] Prevent zombies from falling off stage
- [ ] make platforms going in a circle to navigate through
- [ ] to be continued screen
- [ ] button setup like in fighting games
- [ ] pause menu with an options for buttons and screen and go to title screen
- [ ] points counter 
- [ ] make metal Medusa that can't die and does a clank sound when hit with a weapon 
- [x] when boss starts, lock screen so that player can't go all the way back
- [ ] add a teaser for after defeating the boss, pick between two paths. Easy and hard stage, like Castlevania 3
- [ ] mini-boss: firebrand
  - [ ] he is sleeping
  - [ ] if hit, HE IS A HUGE PROBLEM 
  - [ ] similar to the witch
  - [ ] have him spawn between 20 different locations 
- [ ] make player have 2 health points and change clothes after getting hit 
- [ ] a potion you drink that reverses your controls 
- [ ] after godot logo, display a "made by PerryFrontend" logo
- [ ] boss stage with camera locked. After boss fight, orb falls down and web collected, player walks off and screen fades
- [ ] after defeating boss, key drops down. Main character walks forward and screen fades away 
- [ ] screen transition jumping between scenes 
- [ ] add a stage intro of arthur jumping over something with double jump🙏
- [ ] adding a whip weapon 
- [ ] adding a troll weapon that throws the weapon behind you
- [ ] picks up red wine which recovers your health fully but switches your controls
- [ ] Add a Thank you for playing screen - similar to [Here](https://youtu.be/4vhD7ABCYso?si=B_1CStdHfKTiwskL) at 21:26. Also show it when you select "go back to title screen" and add a QR code to the questionnaire"asking for their discord Id or social media contact link
- [ ] make a "go to next stage" area. Song changes as you approach it. Might need a ladder 🤔
- [ ] merge, release, and tag this version of the game

## Would Be Cool if... And if I had time...
- [ ] a tutorial like in old arcade games
- [ ] like 50 random weapons that you get when opening treasure chest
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
- [ ] Add Michael Jackson sprite from Sega Genesis
- [ ] ~Make a Game Design Document~
- [ ] Add a Stage 1 Boss Character (Michael Jackson????)
- [x] Add controller support
- [x] Menus
  - [x] Start menu
  - [ ] Pause menu
  - [x] Thanks for playing
  - [x] Game over menu
- [x] Parallax scrolling
- [ ] Allow player one Prince of Persia: Sands of Time-like per stage
- [ ] Add load/save logic which will go back to previously played stage
- [ ] When defeating an enemy, the Wilhelm Scream plays (Only in dev mode, maybe?)
- [ ] polish up the player movement 
  - [ ] when holding left and right...
  - [ ] when mashing the throwing weapons standing up and then hit crouch while standing...
  - [ ] Pause for a moment when double jumping
- [ ] Think about the philosophy for the game 🤔🤔🤔 
- [ ] if player collects vodka, adds drunk mode
- [ ] if a stage that requires light, make light sources available. Only facing direction is viewable like that one zombie game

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
