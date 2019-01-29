# 18-20_MazeTraversal_Hard
[Home](home)

### Problem Statement


![18-20](../blob/master/Exam2/18-20_MazeTraversal_Hard/doc/18-20.png?raw=true)


### Developer Documentation

The Maze class holds most of the logic and manipulations for the maze, the Point class was made to make it easier to navigate within the maze. Within the maze there are functions to move up, down, left, and right. The maze traversal is made using the algorithms described in the problem statement. The `mazeTraversal()` method will call each of the move functions to get the character in that space and move to it (if it was not visited before or a wall)

UML Diagram:

![uml_diagram](../blob/master/Exam2/18-20_MazeTraversal_Hard/doc/Maze.png?raw=true)

### User Documentation

This program was made to provide a solution to a 12x12 maze that is provided by you. To pass a maze into the function define a 12x12 array of characters. Pass this into the `mazeTraversal()` method to solve the maze and `printMaze()` to solve the maze. The peramaters for the `mazeTraversal()` function are `12x12Maze, StartingRow(0-11), StartingColumn(0-11)`

### Source Code
[Link to Source Code](../tree/master/Exam2/18-20_MazeTraversal_Hard/src)