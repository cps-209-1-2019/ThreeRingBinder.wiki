![Game Model](https://github.com/cps-209-1-2019/game/blob/master/uml.png)

## Items

## Inventory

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
 * Move: Will decide whether the AI is chasing or patroling

## Player
The class for the player charcter
Variables:
 * Name: The player's name
 * Inventory: A list of the items in his inventory

Methods:
 * Enteract: Will decide whether the character picks up an item or uses one based on his position on the map
 * Move: The logic for the direction and speed of the character

## WorldObject
The abstact class for anything and everything in the world.
Variables:
 * Position: the position of something on the map
 * PictureName: the name for the picture that the object is