# GAME DESIGN DOCUMENT (GDD) TEMPLATE

## Game Name: [UNKNOWN]

### Genre: 2D Top-Down Shooter

## Game Elements:
 - Puzzle solving (potentially)
 - Shooting
 - Exploration
 - Roleplay
 - Completing missions

### Player Count:
 - Single player

## TECHNICAL SPECS

### Technical Form:
 - 2D Graphics, Characters will be 32x32pixel sprites.

### View:
Top-down view, e.g UNDERTALE, Enter The Gungeon.

### Platform:
- PC
- MAC
- LINUX
- PC-Adjacent Handheld (Steam Deck, ROG Ally)

### Language:
 - C#
 - Shaders (potentially).

## GAMEPLAY

The game takes place from the perspective of an officer of the regime watching a collection of security camera videos, Reports, and other documents. Within this "video" is the main game, where the player controls a character on the officer's screen. This media has been collated into a single video (the game) that has obvious signs of editing, like jump cuts, dialogue changes, and image/video/audio editing. The idea is to create a disjointed narrative where the player has to decipher what actually happened and what is state propaganda.

### Game Play Outline

- Settings (e.g volume, UI, keybinding & keyboard/controller settings)
- Missions that can be selected from the Missions screen.
- Reports at the start of each mission that fill in the "officer" what the main character has been up to in-between missions.
- Player controls the main character with WASD, uses the mouse to aim and "E" to interact with objects. Keybinds on controller will need to be implemented too.
- Three endings, see [Game endings](https://github.com/1911-revo/Video-Game-Team-Project/wiki/Gameplay#ending) for more info.
- When a player runs out of health, the mission will fail and they have to restart from a checkpoint.

## DESIGN DOCUMENT
**Needs to be discussed with the group.**

### Design Guidelines
**Needs to be discussed with the group.**

### Game Design Definitions
This section established the definition of the game play. Definitions should include how a player wins, loses, transitions between levels, and the main focus of the gameplay.

### Game Flowchart

Typical flowchart:

Player opens game -> Selects a mission -> While playing the mission, makes a choice that impacts the ending_value score -> Win mission -> Return to mission screen -> Repeat

#### Player Definitions
- Health
- Equipped Weapon
- Stealth

#### Player Properties

Health:
- When player health changes, the UI should update to reflect changes. This can be either done with a HP bar, or by tinting the edges of the screen red and/or making the video glitch like an old VHS.

Equipped weapon:
- By pressing 1,2 or 3, the player should be able to switch their equipped weapon. 
- Each mission comes with it's own default equipped weapons, forcing the player to adapt to a variety of weapon types.

Stealth:
 - By hiding behind objects, the player can avoid the enemy's "detection range" which is represented by a cone where the enemy is looking.
 - Potentially the player can hide within objects, if we implement this, the player's vision should be dramatically reduced, only being able to see just outside of their hiding spot.

#### Player Rewards (power-ups and pick-ups)

- Key items such as Flash Drives, documents etc can be picked up and added to a "Key Items" list. 
- Potentially a way to enhance your abilities via Serum, increasing your max health.

### User Interface (UI)
- The game will take place within a monitor window. 
- A timestamp will be placed in the upper left corner, acting as both a timer, and a device to show when edits (like cutting out footage) have been made. 
- Options to view the inventory, enter settings, and quit the game can all be placed on the monitor, replacing traditional monitor buttons.