<![UML Design Document](https://cloud.githubusercontent.com/assets/26416770/24574141/4493a4c8-165c-11e7-87ec-15ead11e2e4b.JPG)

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
* LevelProgressAdvance: Move to the newt level.
* Serialize: Saves the game state to a file.
* UpdateScores: Adds a new score to the high score list.

# Game Platform

Maintains the state of the game and tracks object locations and actions.

### Instance Variables

* player: the player character as an object

### Methods
*  Setup: initializes the game objects

# Character

The parent class that Homer and Enemy inherit from

### Instance Variables

* LocationX: To be defined by children classes
* LocationY: To be defined by children classes

### Methods
*  Jump: To be defined by children classes
*  Walk: To be defined by children classes


## Homer

The player's character, Ida Homer

### Instance Variables

* LocationX: The x coordinate of the player.
* LocationY: The y coordinate of the player.

### Methods
*  Jump: Moves the player up and down.
*  Walk: Moves the player left and right.
*  Attack: Deals damage to enemies.
*  Grab: Collects collectible objects.

## Enemy

The dastardly opponents of Ida Homer. Can hurt the player

### Instance Variables
* LocationX: The x coordinate of this enemy.
* LocationY: The y coordinate of this enemy.

### Methods
*  Jump: Moves the enemy up and down.
*  Walk: Moves the enemy left and right.

# Obstacle

Base class for the various obstacles in the game.

### Instance Variables

* LocationX: The x location of the obstacle center
* LocationY: The y location of the obstacle center

### Methods
*  GetLocation: returns the location of the obstacle.

## Wall

An obstacle that the player cannot walk through.

### Instance Variables

* LocationX: The x location of the obstacle center
* LocationY: The y location of the obstacle center

### Methods
*  GetLocation: returns the location of the obstacle.

## Platform Obstacle

An obstacle that the player can stand on.

### Instance Variables

* LocationX: The x location of the obstacle center
* LocationY: The y location of the obstacle center

### Methods
*  GetLocation: returns the location of the obstacle.

## Damaging Obstacle

An obstacle that damages the player when he gets too close.

### Instance Variables

* LocationX: The x location of the obstacle center
* LocationY: The y location of the obstacle center

### Methods
*  GetLocation: returns the location of the obstacle.

# High Score

Displays a list of player names, their times, and point scores for the 8 top-scoring players.

### Instance Variables

* PlayerName: Stores player name to be added to High Score List
* Time: Stores time player completed game in to be added to High Score List
* Score: Stores score player achieved to be added to High Score List

### Methods
* HighScoreList: Populates list of previous high scores onto High Score List
* HighScoreEntry: Changes PlayerName, Time, and Score to the values to be added to the High Score List
* AddEntry: Adds new high score to list, removes lowest entry from list if list exceeds 8 entries
* Reset: Removes all high scores from list and replaces with default entries; used for cheat mode to guarantee high score