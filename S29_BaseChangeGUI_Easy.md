# S29_BaseChangeGUI_Medium
[Home](home)

### Problem Statement

Build a basic GUI that will convert from:

Convert between hex and binary: hex <-> binary  
Convert between decimal and octal: decimal <-> octal

### Developer Documentation

The class used is `Converter` which has 4 static methods, `binaryToHex()`, `hexToBinary()`, `decToOct()`, and `octToHex()`. These all take in a string of a number in their respective bases and return a string of the resulting conversion. The main method handles all of the setup and usage of the GUI. For input validation I used a try/catch block to try and convert each number, and if a `NumberFormatException` is thrown, then I know that it is not a valid input. 

UML Diagram:

![uml_diagram](../blob/master/Exam1/S29_BaseChangeGUI_Easy/doc/Converter.png?raw=true)

### User Documentation

When the program runs, you will be prompted with a message box to input your current number and then the base that the number is in. If it is a binary number (base 2) then it will convert to octal (base 8) with no other inputs and vice versa. The same is true for decimal (base 10) to hex (base 16). If none of these bases are provided then the program will prompt you with an unsupported base message and you will have to re-run the program.

### Source Code
[Link to Source Code](../tree/master/Exam1/S29_BaseChangeGUI_Easy/src/)
