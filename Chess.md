# How to use

## Menu
In this section you should choose the gamemode.  
You can either choose (Player vs Computer) to play with the level 0 computer or (Player vs Player) to play with another person on the same device.

## vs Computer
Computer has only one difficulty which is level 0. It means that the computer will always play a random legal move, without calculating anything.  
You can choose your color before starting the game in this gamemode.

## vs Player
You can play with another person on the same device. Players will make their moves respectively.

## UI
The program has a poor UI and it only uses the command line as its user interface. The chess board is shown by underscores_ and pipes|. The board also has numbers and letters to identify the ranks and files.  
The pieces are described by two characters as the first one being the color of the piece (lowercase) and the second one showing the type of the piece (uppercase). 
For example white`s Pawn is wP and black`s Knight is bN. Empty squares are shown by spaces.

## Move Format
To make a move, first you should type the position of the piece you want to move, then you should type the position which your piece wants to go to (e.g. "e2e4"). For castling you should just type the normal moves like "0-0" and "0-0-0" for short and long castling respectively. To promote a pawn, simply type the move like it`s a normal move and then type the piece you want to bring into the game (e.g. "f7f8Q" to promote to a Queen).  
I`ll put a short piece of a game and its translation for this program:

Normal moves:  
1. e4 e5  
2. Nf3 Nc6  
3. Bc4 Bc5  
4. 0-0 Bb6

What you should enter in the program:  
1. e2e4 e7e5  
2. g1f3 b8c6  
3. f1c4 f8c5  
4. 0-0 c5b6

