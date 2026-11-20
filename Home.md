# Battleship Test
Welcome to the Battleship-Test wiki!

## Features

## Methods and Classes
### MainGame
The main game is where most of the program is run. its methods are:

**Output Components**
* mainMenu() : Prints main menu screen
* printBoard(char[][] array) : Prints game board
* gameStart() : Allows player to prepare their board and generates computer-opponent's board, before initializing turns

**Processing & Input Components**
* boardGeneration() : Generates computer-opponent's board - _used by gameStart()_
* shipPlacementMenu() : Cycles through each ship, allow user to choose placement orientation - _used by gameStart()_
* verticalShipPlacement() : Places ships from bottom-top - _used by shipPlacementMenu()_
* horizontalShipPlacement() : Places ships from left-right - _used by shipPlacementMenu()_
* mainMenuLogic() : Reads user input for main menu choices - _used by mainMenu()_
* targetSpace(char[][] board) : Allows user and computer to target each other's ships