A game file can be described as follows. The first line is always "BEGIN". The last line is always "END". The first seven (7) lines after BEGIN describe properties of the Game object where Loading and Saving takes place. The next two lines are the number of AI characters and walls. Every line thereafter is a new object in the Game.

The first word in an object line is the object's type. The properties of an object are separated by ','. A property begins with a word followed by an '!'. If a property holds a class with its own properties, the value of the property is held between '[' and ']' In a dictionary property, the key and value are separated by a ':' and Key-Value pairs are separated by ';'. Items in a list or array are also separated by ';'

Example line:

Object type,Simple Data Type Property!Value,List Property!Value 1;Value 2,Dictionary Property!Key:Value;Key:Value,Created Class Property![Created Class,Property!Value,Property!Value]

[Unit Tests](https://github.com/cps-209-1-2019/ThreeRingBinder/blob/master/SerialzationUnitTests.cs)

[GameController](https://github.com/cps-209-1-2019/ThreeRingBinder/blob/master/Game.cs)

[Serialization Interface](https://github.com/cps-209-1-2019/ThreeRingBinder/blob/master/ISerialization.cs)

## Load Unit Test File
BEGIN

CURRSCORE!200

HIGHSCORE!1500

COMPOSURE!3

TIME!400

NUMITEMS!2

STARTPOINT!0,0

ISCHEATON!TRUE

NUMAI!1

NUMWALLS!1

BUILDING,WIDTH!2700,LENGTH!7300,COLLECTION!NAME:[INVENTORYITEM,BADGE,badge.png,TRUE];NAME:[INVENTORYITEM,HAMMER,hammer.png,FALSE],[INVENTORYITEM,BOOK,book.png,TRUE]

PLAYER,HEALTH!3,DAMAGE!1,SPEED!30,INVENTORY![INVENTORYITEM,BADGE,badge.png,TRUE];[INVENTORYITEM,BOOK,book.png,TRUE]

AI,HEALTH!1,DAMAGE!1,SPEED!25

WALLS,LENGTH!50,POSX!40,POSY!40,ORIENTATION!VERTICAL

END