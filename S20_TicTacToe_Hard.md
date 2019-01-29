# S20_TicTacToe_Hard
[Home](home)

### Problem Statement

Functionality Requirements:

For this assignment, you must make a game of 3x3 Tic-Tac-Toe.  Please see the following article for the rules of this game:  https://en.wikipedia.org/wiki/Tic-tac-toe 

Your game must allow two players to play Tic-Tac-Toe against each other. Your program must support the following combinations of players:

One human player and one computer player
Two human players
Two computer players
Your computer player can be as smart or “dumb” as you desire. After each move, the current board state must be displayed and the program must check for a winner.  If there is a winner or all places in the board are full, the program must display a status and end.

Code Structure Requirements

The game must consist of the following classes:

Board: Holds the current board configuration and ensures only valid moves are made.
Player: Parent class for both the ComputerPlayer and HumanPlayer classes
ComputerPlayer: Class representing a computer player. Inherits from the Player class.
HumanPlayer: Class representing a human player. Inherits from the Player class.
You MUST use inheritance and polymorphism to structure your program. Your user interface MUST NOT contain any player-specific code except at the point where you instantiate your ComputerPlayer/HumanPlayer objects. ComputerPlayer and HumanPlayer CANNOT print to the screen except in HumanPlayer’s makeMove method which is allowed to prompt user for input and take in that input.

### Developer Documentation

For this program, the board holds all of the functionality. It will hold the players, determine which player will go next and ask the player for their move polymorphicly, and verify the winning conditions (or tie condition). Both the Computer and Human players extend the abstract class `Player`. 

UML Diagram:

![uml_diagram](../blob/master/Exam2/S20_TicTacToe_Hard/doc/Board.png?raw=true)

### User Documentation

To play, create two players (of the `Player` type) and pass them into a new `Board` object. Then just use the method `.play()` and the board will tell you what to do next. The computer will randomly select a place to move and humans will enter into the console their moves (0-2 for the rows and columns of the board)

### Source Code
[Link to Source Code](../tree/master/Exam2/S20_TicTacToe_Hard/src)