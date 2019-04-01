A game file can be described as follows. The first line is always "BEGIN". The last line is always "END". Each object is separated by a new line. The first word in an object line is the object's type. The properties of an object are separated by ','. In a dictionary property, the key and value are separated by a ':' and Key-Value pairs are separated by ';'. The first seven (7) lines after BEGIN describe properties of the Game object where Loading and Saving takes place. 

[Unit Tests](https://github.com/cps-209-1-2019/ThreeRingBinder/blob/master/SerialzationUnitTests.cs)

[GameController](https://github.com/cps-209-1-2019/ThreeRingBinder/blob/master/Game.cs)

[Serialization Interface](https://github.com/cps-209-1-2019/ThreeRingBinder/blob/master/ISerialization.cs)

## Load Unit Test File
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