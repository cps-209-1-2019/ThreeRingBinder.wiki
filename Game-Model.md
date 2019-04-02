![Game Model](https://github.com/cps-209-1-2019/game/blob/master/GameUML.PNG)

## Game
The Game class keeps track of everything needed for the game.

Properties:
 * CurrScore - Keeps track of the current score as player plays
 * HighScore - Keeps track of the High Score so far
 * Composure - Keeps track of the health of the Player
 * Time - Keeps track of the amount of time remaining
 * NumItems - Keeps track of the number of items in players inventory
 * StartPoint - Keeps track of where the player starts and will be used to calculate where everything is positioned on the map
 * IsCheatOn - Determines whether or not the cheat mode should be on
 * Difficulty - Holds difficulty level

Methods:
 * Load - Loads all data from a file to the properties.
 * Save - Saves all data from the properties into a file 
## WorldObject
The abstact class for everything in the world.            
Variables:
 * Position: the position of something on the map
 * PictureName: the name for the picture that the object is

## Building
This is the class for building where the player will be moving in. For each level that player accomplishes, he is placed in a new Building.

Properties:
 * Width - the Width of the Building; it increases as the levels progress
 * Length - the Length of the Building; it also increases as the level progress  
They define the Boundaries of the Building.
 * Collection - A dictionary of the all the items available in the building. The name of the item is the key and the Item object itself is the value.

Methods:
 * AddItem(Items item) - Adds the Item object in its params to the Collection
 * RmvItem(Items item) - Removes an item object from the Collection of items in the Building
 * Move(int[] Pos) - Moves the map with respect to the player position

## Walls
This class defines a boundaries within the Building. It is the parent class of the Block class.

Properties:
 * Length - The number of blocks the wall has
 * Position - Takes two arguments an x and y coordinate respectively
 * Orientation - Provides the direction of the wall, 1 = Horizontal, 2 = Vertical 

Methods:
 * Build - Creates the Number of Blocks in the wall

## Block
Inherits the wall class and allows the wall to detect that player is near.

Methods:
 * Detect() - Detects whether the player is close or not

## Items
This is the parent class for all the items in the game.   
Instance Properties:
 * Name - A string identifier for the Item object
 * Image - A string image name for the Items object
 * Found - A Boolean that is set to true once the player has added the item to his inventory

Methods:
 * Show() - Returns the Image string for the GUI to display

## InventoryItem
This defines the Items that the player can add to his inventory.   
 Methods:
 * PickUp() - Sets the Found property of the Item to true
 * Use() - Enables player to perform an action with the object
 
## DecoyItem
These are the Items the Player cannot add to his Inventory. If he tries to pick them up he loses composure.
Properties:
 * Strength - the amount of composure the object can take from the player
Methods: 
 * DecrHealth() - Decreases the health of the player by its strength.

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
 * Attack: will apply the damage to health and go through the animation

## AI
Inherits from the MovableCharacter class and will have the AI logic        
Methods:      
 * Patrol: The logic for when the AI is not around the Player
 * Chase: The logic for when the AI is around the Player
 * Move: Will decide whether the AI is chasing or patrolling
 * Serialize: Turns an object into a string
 * Deserialize: Takes a string and turns it into an object of type T

## Player
The class for the player character        
Variables:       
 * Name: The player's name
 * Inventory: A list of the items in his inventory

Methods:
 * Enteract: Will decide whether the character picks up an item or uses one based on his position on the map
 * Move: The logic for the direction and speed of the character
 * Serialize: Turns an object into a string
 * Deserialize: Takes a string and turns it into an object of type T

## ISerialize<T>
Used for loading and saving the state of objects in text documents          
Methods:       
 * Serialize: Turns an object into a string
 * Deserialize: Takes a string and turns it into an object of type T