![Game Model](https://github.com/cps-209-1-2019/game/blob/master/GameUML.PNG)

## WorldObject
The abstact class for everything in the world.            
Variables:
 * Position: the position of something on the map
 * PictureName: the name for the picture that the object is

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