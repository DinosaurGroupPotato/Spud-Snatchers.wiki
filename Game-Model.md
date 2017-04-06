<![UML Design Document](https://cloud.githubusercontent.com/assets/26416770/24574141/4493a4c8-165c-11e7-87ec-15ead11e2e4b.JPG)

# Main Page

* Contains the "View" portion of the code.

# About Page

* The about page.

# EndScreen

* The screen at the end of the game.

# GamePage

* The in-game screen

# Help

* The help screen

# HighScore screen

* The screen that displays the high scores

## Methods
* LoadEnvironment: Loads a level into the game.
* MainPage: Constructor for the class.
* PageLoaded: Called when the page is first loaded.
* StartGameButton_Click: Navigates to GamePage.




# Game Controller 

Creates an instance of the Game Platform class and controls game play. 

### Instance Variables

* Level: The stage the player and enemies appear on.
* levelProgress: How many levels have been completed.
* score: The player's current score.
* GameOver: Boolean as to the game being completed in one way or another.

### Methods
* Deserialize: Loads the game from a game save file.
* DisplayEnvironment: Displays the world.
* DisplayHighscores: Shows the high score list.
* LevelProgressAdvance: Move to the newt level.
* LevelSerialize: Saves the player's level progress separately from the Serialize method
* Serialize: Saves the game state to a file.
* UpdateScores: Adds a new score to the high score list.
* IncreaseScore: Adds 20 points to the score.

# Level

Maintains the state of the game and tracks object locations and actions.

### Instance Variables

* player: the player character as an object
* enemies: List of enemies the player encounters.
* potatoes: List of potatoes to be collected by player.
* obstacles: List of obstacles,whether they are walls or damaging.


### Methods
* Setup: initializes the game objects
* GetPotatoes: returns the potatoes list.
* GetEnemies: returns the enemies list.
* GetHomer: returns the player variable
* GetObstacles: returns the obstacles list.
* PlaceObjects: places everything from platforms to potatoes on the model side of the game.
* PlaceEnemies: places enemies on the model side of the game.
* PlaceHomer: places Homer on the model side of the game.
* ReturnPlayerPosition: returns one of the positions of the player (either x or y)

# KeyboardState

### Enum

* KeyState: states if a key is up or down.

### Instance Variables

* KeyState W: State of the W key.
* KeyState A: State of the A key.
* KeyState S: State of the S key.
* KeyState D: State of the D key.
* KeyState Up: State of the Up key.
* KeyState Left: State of the Left key.
* KeyState Down: State of the Down key.
* KeyState Right: State of the Right key.
* KeyState E: State of the E key.
* KeyState Space: State of the Space key.

### Methods

# Character

The parent class that Homer and Enemy inherit from

### Instance Variables

* positionX: To be defined by children classes
* positionY: To be defined by children classes

### Methods
* GetLocation: returns the current position of a character object.

## Homer

The player's character, Ida Homer

### Instance Variables
* None

### Methods
* Jump: Moves the player up and down.
* Walk: Moves the player left and right.
* Serialize: Saves homer's data.
* De-serialize: Loads homer's data.

## Enemy

The dastardly opponents of Ida Homer. Can hurt the player

### Instance Variables
* None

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
* none

### Methods
*  none

## Platform Obstacle

An obstacle that the player can stand on.

### Instance Variables
* none

### Methods
* none

## Damaging Obstacle

An obstacle that damages the player when he gets too close.

### Instance Variables
* none

### Methods
* none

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