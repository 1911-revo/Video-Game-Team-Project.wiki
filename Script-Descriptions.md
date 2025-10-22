## Mission

### Completion Screen
- Outlines the completion screen after a mission has been completed.

### Mission loader
- Holds all missions' mission data scriptable objects to be loaded into the mission selection screen.

## Dialogue + Cutscenes

### Cutscene Manager
- Defines all the different types of cutscenes within the game.
- Polymorphic, so uses a custom editor script for creating in game cutscenes.

### Dialogue
- Controls how dialogue is displayed, called by the dialogue manager.

### Dialogue manager
- Manages dialogue choices and starting/ending dialogue.

## Enemy

###Enemy State
- The current state the enemy is in, is it searching for the player? chasing? etc

### Field Of View
- Defines the enemies sight cone, if the player is within this cone, the enemy can see you.

### Waypoint Manager
- Defines how waypoints are setup for enemies. Enemies will travel between waypoints on a set path while in their patrolling state.

## Manager

### SaveGame
- Saves necessary game stats upon level completion to the default path. 

### teleportPlayer
- Sets the player's location and the camera to a transform, ideally used with the trigger system for "teleporting" in and out of inside/outside settings.

### Trigger
- Trigger system, calls functions in other scripts.

### WeaponController
- Defines how weapons are switched as well as recoil.

### Loader
- Loads from savedata when continuing a previous game.

### InventorySystem
- Defines how the inventory panel works and how items are displayed within it.

### HealthManager
- Defines player health + death & respawn mechanics.

### CameraControl
- Follows the player, uses the cursor as an offset for a more dynamic camera.

### NPCDialogue
- Triggers dialogue when interacted with, contains systems for two different ways of encoding dialogue, node-based is highly reccomended.
- Also has deprecated functions for simpler NPC dialogue.

## Player Specific

### Detect Interactions
- Identifies the closest object with the "collectable" tag to the player.

### PlayerController
- Player controls, speed, etc.

