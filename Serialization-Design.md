A game file can be described as follows. Each object is separated by a new line. The properties of an object are separated by commas. The first word in an object line is the object's type.  The first six lines after BEGIN describe properties of a level. 

[Unit Tests](https://github.com/cps-209-1-2019/ThreeRingBinder/blob/master/SerialzationUnitTests.cs)

[GameController](https://github.com/cps-209-1-2019/ThreeRingBinder/blob/master/Game.cs)

[Serialization Interface](https://github.com/cps-209-1-2019/ThreeRingBinder/blob/master/ISerialization.cs)

## Environment Seralization
BEGIN

200

1500

3

400

2

0,0

FALSE

BUILDING,WIDTH,LENGTH,NAME:ITEMS;NAME:ITEMS

PLAYER,INVENTORY1,INVENTORY2,INVENTORY3,INVENTORY4

AI

WALLS,WIDTH,LENGTH,POSX,POSY,ORIENTATION

INVENTORYITEM,NAME,IMAGE,POSX,POSY,FOUND

DECOYITEM,NAME,IMAGE,POSX,POSY,FOUND

BINDER,NAME,IMAGE,POSX,POSY,FOUND

END