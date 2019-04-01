describes the format of the game file, shows the file you designed for your Load unit test, and links to relevant source code files in your repo (unit test, GameController with load/save).


A game file can be described as follows. Each object is separated by a new line. The properties of an object are separated by commas. The first word in an object line is the object's type.  The first six lines after BEGIN describe properties of a level. 

[Unit Tests](https://github.com/cps-209-1-2019/ThreeRingBinder/blob/master/SerialzationUnitTests.cs)

[GameController](https://github.com/cps-209-1-2019/ThreeRingBinder/blob/master/Game.cs)

[Serialization Interface](https://github.com/cps-209-1-2019/ThreeRingBinder/blob/master/ISerialization.cs)

## Environment Seralization
BEGIN

LVLNUMBER

ENVIRONMENTIMAGE

REMAININGAI

REMAININGTIME

REMAININGITEMS

CURRENTSCORE

TOTALSCORE

PLAYER,XPOSITION,YPOSITION,HEALTH,INVENTORY1,INVENTORY2,INVENTORY3,INVENTORY4

AI,XPOSITION,YPOSITION,HEALTH,PATHX,PATHY

WALLS,WIDTH,LENGTH,POSX,POSY

INVENTORYITEM,NAME,IMAGE,POSX,POSY,FOUND

DECOYITEM,NAME,IMAGE,POSX,POSY,FOUND

END


## High Score Serialization 
BEGIN

HIGHSCORE

NUMSCORES

HIGHSCORE,SCORE,NAME

END