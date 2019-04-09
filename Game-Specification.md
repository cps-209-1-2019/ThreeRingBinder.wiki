# Legend of the Three Ring Binder Specification
This document holds the design for the game
## Artwork
The user controls the player named Marcus.
![](https://github.com/cps-209-1-2019/ThreeRingBinder/blob/master/GameSprites/Marcus.png)

The Psi Zeta Bullfrog members will be controlled by artificial intelligence. They attack Marcus when he approaches them.


![](https://github.com/cps-209-1-2019/ThreeRingBinder/blob/master/GameSprites/PsiZeta.png)

The player must collect the three binder rings to win the game.
![](https://github.com/cps-209-1-2019/ThreeRingBinder/blob/master/GameSprites/binderRingSilver.png)


To attack and shame a Psi Zeta member, Marcus throws a paper airplane at him. The airplane will move at 20 pixels per second.
![](https://github.com/cps-209-1-2019/ThreeRingBinder/blob/master/GameSprites/paperAirplane.png)

## Sounds
The sounds are of a paper airplane hitting, scarf hitting, and some background music.   
[Where they are stored.](https://github.com/cps-209-1-2019/ThreeRingBinder/tree/master/Sounds)   
## Story
At Bill John’s University, a legend has passed the ears of every student, professor, and staff member who has set foot on the campus. The legend tells of a binder that gives its owner the ability to perfectly recall any knowledge put into it. Recently, a student has discovered what may be the first piece of the binder. After all, when you went from being a C student to an A student after picking up a clip ring you needed for some Heritage of Peoples notecards, you realized that the legend may be true after all. Using a clue derived from the ring, you begin your search for the other two rings and the binder itself. But you must hurry and be careful because the Gamma Psi Zeta Bullfrogs have heard of your discovery and they want it for themselves. Be on the lookout for their trademark aqua-orange scarf.

In Legend of the Three Ring Binder, a time-based adventure game, you will search three buildings to find an item and a location reveal a piece of the binder. You have been given a riddle that cryptically explains where you can find the piece. But you’re against the clock. You still need time to study, and Psi Zeta members are looking for the piece as well.

## Gameplay
Gameplay begins with pressing “New Game,” selecting a difficulty and entering a name. The world is presented in a top-down view. Players can move the character up, down, left, and right. When the character "moves," the sprite stays in the center of the screen and the environment moves behind the character sprite. Certain objects can be picked and added to the inventory. The player has a riddle that hints to the location of an item to collect and a place to use that item. When the correct item is used in the correct place, the piece is revealed.

Psi Zeta members roam the buildings and will try to stop you. To do this, they will whip their scarves at you, causing you to lose your composure. Lose it all, and you will be shamed and have to restart the level. You can defend yourself using your paper airplane throwing skills. You have developed special "inked" paper airplanes that you can throw at Psi Zeta members to instead shame them. They do not want to get ink on their fabulous clothing.

The difficulty is divided into Easy, Medium, and Hard. The difficulty increases by increasing the number of inked paper airplanes you must hit a Psi Zeta member with to shame them and decreasing the time to finish the level.

## Player Controls

| Keys | Actions |
|---|---|
| Arrow Keys | Move Marcus |
| C | Throw Airplane |
| X | Pick up object |
| Z | Check for binder ring |
| Escape | Pause Game

## Object Interaction
When the player presses 'X' when the character is within 10 pixels of an object, the object disappears from the game floor and is added to the object inventory. To switch between the item in the inventory that is currently in use, the player presses the number keys (1, 2, 3, and 4) If a fifth object is added to the inventory, the fourth object is pushed off to create room. When the player uses the correct object within 250 pixels of the location that holds the binder ring, the ring will appear, and the level will be completed.

## Scoring
The basic algorithm for a player's score is as follows:

(Psi Zetas shamed * 200) + (remaining time * 15)

The starting time allowed depends on the difficulty level.

## Difficulty Levels
The difficulty levels for this game are as follows:
### Easy: 
360 second time limit.

1 paper airplane hit shames Psi Zeta members.
### Medium:
280 second time limit.

2 paper airplane hits necessary to shame Psi Zeta members.
### Hard:
150 second time limit.

3 paper airplane hits necessary to shame Psi Zeta members.

## Cheat Mode
The cheat mode modifies the game in three ways:
* The player is now Dr. Schaub.
* The player cannot be defeated by Psi Zeta members.
* The answers to the riddles are revealed underneath the riddle.

## Artificial Intelligence
The AI in this game consists of the Psi Zeta Chi Bullfrogs.
Each Psi Zeta member patrols a predetermined path. However, when the player comes within
200 pixels of a member, the Bullfrog abandons its patrol path and chases the player. Psi Zeta members
have a slightly slower speed than that of the player. When within 30 pixels of the player,
a Bullfrog attacks the player by whipping a scarf. After three seconds, if the player is still within
30 pixels, the Bullfrog attacks again.

## Health 
The player starts the game with four lives, depicted on the screen as hearts. Every time the player
is attacked by a Psi Zeta member, the player loses a life.

## End of Game
The player loses the game either by losing all of his lives or running out of time.

The player wins the game by collecting the full three-ring binder.

At the end of the game, a window will be displayed telling whether or not the player won the
game and the points earned. The window will also have a button to allow the user to restart the
game.

## Technical Specifications
This game will be able to be played on a Windows machine.

## Title Screen
When the game is started, this window will appear. The user can choose the difficulty level with a slider.
A start button will be displayed near the center of the window. Other buttons will include a button that links to the instructions window, a button to access the list of high scores, and a button to turn on cheat mode (default off).

## Game Screen
This window is where the actual gameplay is hosted. The player will be the center of the screen. Time tracker will be at the top left. A score tracker will be displayed at the top center of the screen. A health tracker will be at the top right of the screen. The player's inventory items will be displayed at the bottom left of the screen.

## Pause Screen
This window is displayed when the escape key is pressed. It has buttons for "Save Game," "Save and Quit," and "Help."
A label with the current riddle will also be displayed.

## Help Screen
This window is displayed when the user clicks the "Help" button in the Pause screen. This screen gives basic information on the game controls.

## High Score List Screen
This screen will utilize the HighScore class to display the current high scores and the player names.

## New High Score Screen
This screen will be displayed at the end of the game if a new high score is achieved. It will provide a link to the high score list and an entry box to save the new score with the user's name.