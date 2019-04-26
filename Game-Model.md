![Game Model](https://github.com/cps-209-1-2019/game/blob/master/GameUML.PNG)

## Game
The Game class keeps track of everything needed for the game.

Properties:
 * Marcus - Holds the instance of the Player
 * CurrScore - Keeps track of the current score as player plays
 * HighScore - Keeps track of the High Score so far
 * Composure - Keeps track of the health of the Player
 * Time - Keeps track of the amount of time remaining
 * NumItems - Keeps track of the number of items in players inventory
 * IsCheatOn - Determines whether or not the cheat mode should be on
 * Difficulty - Holds difficulty level
 * CurBuilding - Holds the reference to the current Building instance
 * LevelNum - Holds the current level number
 * TotalScore - Holds the score total for all the Levels
 * CurrLevel - Holds the display for the current level.
 * isPaused - Determines if game is paused or not
 * TimeLeft - Holds the time left to display on Screen
 * 

Static Variable:
  * Environ - Holds current game objects, such as Walls, Items, and AI

Methods:
 * DecrTime - Decreases time by 1 second every second, updating both Time and TimeLeft properties
 * Play - Plays the sound from the source passed in its parameters
 * NLevel - Creates a new level based on the number in params
 * MakeItems - Instantiate InventoryItems, adding them to their respective Levels
 * CalculateScores - Caculates the score of the player.
 * MakeAIPerLevel - Adds PsiZetas to the Levels.
 * MakeAI - Instantiates the AI, adding them to the Environment.
 * SetProperty - Notify the GUI of update in Model
 * Load - Loads all data from a file to the properties.
 * Save - Saves all data from the properties into a file 

## WorldObject
The abstact class for everything in the world.            
Properties:
 * Width: Contains the Width of a WorldObject
 * Length: Contains the Length of a WorldObject
 * X: Holds the horizontal position of a WorldObject with respect to the Canvas origin
 * Y: Holds the vertical position of a WorldObject with respect the Canvas origin
 * Position: the position of something on the map
 * PictureName: the name for the picture that the object is

Methods:
 * Pos - sets the position with x and y coords.
 * SetProperty - Notifies the GUI that Model has Updated

## Building
This is the class for building where the player will be moving in. For each level that player accomplishes, he is placed in a new Building.

Properties:
 * Name - Holds the Name for the Building Instance
 * WallsCol - Holds a collection of Walls in the Building 

Static Variables:
 * LibPlans - Holds the Walls data, namely 'x', 'y', 'length', 'width', for Macey's Library.
 * FAPlans - Holds the Walls data for the Finest Artists in a similar format as the LibPlans
 * Maze - Holds the Walls data for the Menacing Maze.

Methods:
 *BuildWalls() - Creates Walls from the Walls data passed in its parameters, and adds them to the Wall collection.
 * BuildsFa() - Builds the Finest Artist Building.
 * BuildPerim() - Builds the perimeter of each Building

## Walls
This class defines a boundaries within the Building. It is the parent class of the Block class.

Properties:
 * Blocks - Holds a collection of Blocks for each Wall instance
 * Length - The length of the wall in the vertical direction
 * Width - The width of the wall in the horizontal direction respectively

Methods:
 * BuildWalls - Creates the number of Blocks in the wall

## Block
Entity of Wall that allows the visualization of the wall.

## Items
This is the parent class for all the items in the game.   
Instance Properties:
 * Name - A string identifier for the Item object
 * Image - A string image name for the Items object
 * Found - A Boolean that is set to true once the player has added the item to his inventory

## InventoryItem
This defines the Items that the player can add to his inventory.   
 Methods:
 * PickUp() - Sets the Found property of the Item to true
 * Use() - Enables player to perform an action with the object

## Binder
This is the Binder ring objects. The player must collect three of these to win the game.

## MovableCharacter
An abstract class for any character that moves        
Variables:
 * Health: the amount of damage the character can take
 * Damage: how much health an attack will take out
 * Speed: how fast the character moves

Methods:
 * Move: will be over-written
 * IsNotWall - Checks if the position MovableCharacter is moving into is occupied.

## AI
Inherits from the MovableCharacter class and will have the AI logic        
Methods:      
 * Patrol: The logic for when the AI is not around the Player
 * Chase: The logic for when the AI is around the Player
 * ChangeYFrames - Updates image of AI moving vertically
 * ChangeXFrames - Updates image of AI moving horizontally
 * Serialize: Turns an object into a string
 * Deserialize: Takes a string and turns it into an object of type T

## Player
The class for the player character        
Variables:       
 * Name: The player's name
 * Direction: Tracks Marcus's current direction
 * Inventory: A list of the items in his inventory

Methods:
 * ChangeYFrames - Updates image of Marcus moving vertically
 * Change XFrames - Updates image of Marcus moving horizontally
 * Enteract: Will decide whether the character picks up an item or uses one based on his position on the map
 * PickUp - Sets the Found property of the Item to true
 * Move: The logic for the direction and speed of the character
 * Serialize: Turns an object into a string
 * Deserialize: Takes a string and turns it into an object of type T

##Airplane
 Contains Logic for Marcus's deadly paper airplane

Properties:
 * Damage - holds the amount of damage Marcus can do with his Airplane
 * Stage - Holds how far the Airplane has been thrown
 * Destroy - Determines whether Airplane should be destroyed
 * Direction - Holds the direction Marcus throws the Airplane

Methods:
 * Update - Updates the Airplane Position as it is throw.
 * Hit - Decreases AI Health when it is hit.

## ISerialize<T>
Used for loading and saving the state of objects in text documents          
Methods:       
 * Serialize: Turns an object into a string
 * Deserialize: Takes a string and turns it into an object of type T