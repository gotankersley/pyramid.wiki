#Quadtria Board Notation (QBN)
The board is serialized from the top right in the following order:

	0 -- 1 - 5 -- 6    		
	|  2 |   |  7 |    
	3 -- 4 - 8 -- 9		
	|    | X |    |
	10 -11 - 15 -16
	| 12 |   | 17 |
	13 -14 - 18 -19

The values in the serialized string are:
- EMPTY = 0
- PLAYER1 = 1
- PLAYER2 = 2

It is followed by each player's signal indicator:
- PLAYER'S HOME QUAD NOT CLEARED = 0
- PLAYER'S HOME QUAD CLEARED = 1

And finally it has the current turn:
- PLAYER1 = 1
- PLAYER2 = 2

##For example: (The initial configuration)
    11111000000000022222001
