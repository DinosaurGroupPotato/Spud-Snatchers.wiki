<![UML Design Document](https://cloud.githubusercontent.com/assets/26416770/24573620/ad1bf378-1653-11e7-85b3-67ddaded40bf.JPG)

# Main Page

Contains the "View" portion of the code.

## Methods
* LoadEnvoronment: Loads a level into the game.
* MainPage: Constructor for the class.
* PageLoaded: Called when the page is first loaded.

# Game Controller 

Creates an instance of the Game Platform class and controls game play. Responsible for View side of Model-View.

### Instance Variables

* GamePlatform: The stage the player and enemies appear on.
* MainCharacter: The player's character.
* Enemies: List of enemies the player encounters.
* Potatoes: List of potatoes to be collected by player.
* CourseObjects: List of Walls, Platforms, and Damaging Objects on stage.

### Methods
* AddToObjects: Adds a object to the list of model objects.
* Deserialize: Loads the game from a game save file.
* DisplayEnvironment: Displays the world.
* DisplayHighscores: Shows the highscore list.
* LevelProgressA
* Serialize: Saves the game state to a file.
* UpdateScores: Adds a new score to the high score list.

# Game Platform

Maintains the state of the game and tracks object locations and actions.

### Instance Variables

* player: the player character as an object

### Methods
*  Setup: initializes the game objects

# Character

## Homer

Description Sentence

### Instance Variables

* 

### Methods
*  

## Enemy

Description Sentence

### Instance Variables

* 

### Methods
*  

# Obstacle

Description Sentence

### Instance Variables

* 

### Methods
*  

## Wall

Description Sentence

### Instance Variables

* 

### Methods
*  

## Platform Obstacle

Description Sentence

### Instance Variables

* 

### Methods
*  

## Damaging Obstacle

Description Sentence

### Instance Variables

* 

### Methods
*  

# High Score

Displays a list of player names, their times, and point scores for the 8 top-scoring players.

### Instance Variables

* 

### Methods
*  
