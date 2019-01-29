# S36_EditDistance_Hard
[Home](home)

### Problem Statement

The edit distance between two strings is the number of operations required to convert one string into the other. 
There are three operations than can be preformed on one string to convert it.     
1. Adding a character
2. Removing a character
3. Replacing a character

Each of these operations adds to the edit distance

Hard   
Create an efficient (iterative, not recursive) algorithm to compute the edit distance between two strings.   
Be prepared to explain all aspects of your solution (code and conceptual) in your oral exam.

Examples  
str1: 'ab'  
str2: 'abz'  
edit distance: 1 --> add 'z' to str1
  
str1: 'abc'   
str2: 'ab'   
edit distance: 1 --> remove c from str1   
      
str1: 'abc'  
str2: 'abd'  
edit distance: 1 --> replace 'c' in str1 with a 'd'  

### Developer Documentation

The edit distance between two strings is found by using an iterative solution. This uses a matrix to store the values of insert, delete, and replacing values. Once the algorithm runs the number at the bottom right of the matrix will hold the total edit distance. The `min()` method was made to make it slightly easier to get the minimum of 3 ints.

UML Diagram:

![uml_diagram](../blob/master/Exam2/S36_EditDistance_Hard/doc/EditDistance.png?raw=true)

### User Documentation

To run this program simply just pass two strings into the `editDtstance()` method. The result will print to console.

### Source Code
[Link to Source Code](../tree/master/oral_exam2/S36_EditDistance_Hard/src)