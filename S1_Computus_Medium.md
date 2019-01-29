# S1_Computus_Medium
[Home](home)

### Problem Statement
From Wikipedia: (http://en.wikipedia.org/wiki/Computus (Links to an external site.)Links to an external site.)

“Computus (Latin for computation) is the calculation of the date of Easter in the Christian calendar. The name has been used for this procedure since the early Middle Ages, as it was one of the most important computations of the age.”

Your task is to write a JAVA class that can calculate the month and day of Easter when given a year in the Gregorian calendar.

IMPORTANT: You are not allowed to use Java's Calendar class in your program.  We are aware that there is a snippet of Java code in the Wikipedia article so this restriction is to eliminate blindly copy-pasting that code.

Implement the Meeus/Jones/Butcher Gregorian algorithm (https://en.wikipedia.org/wiki/Computus#Anonymous_Gregorian_algorithm (Links to an external site.)Links to an external site.) to calculate the date of Easter.  Your program should take a command-line user input of the year and output the date Easter did or will occur.

The order of the dates of Easter will repeat every 5,700,000 years.  Make a program that will calculate the dates of Easter over an entire cycle, and display the number of times Easter occurred on each calendar day.

In addition, A piece of software is only as good as the testing that has been done to validate it.  Testing even a trivial application can be extremely time consuming, and changes made to the code can easily introduce new bugs.  Therefore industry relies heavily upon automated testing.

Create an automated testing suite using JUnit 5 to test your program with the know list of Easters from a source other than your program.  Your list of known dates must contain at least 20 entries, and you MUST cite the source of your list in your documentation. 

### Developer Documentation
This program has one class called `Easter`. It will take a one argument constructor, with the argument being the year in which you want to figure out when Easter was. It then stores the values for the day and month Easter is on and they are accessible by using `getDay()` and `getMonth()`. The program by default will compute 5,700,000 years worth of Easters (because that is how long it takes before the dates repeat) and will display the amount of times each happened withing that time.

UML Diagram:

![uml_diagram](../blob/master/Exam1/S1_Computus_Medium/doc/Easter.png?raw=true)

### User Documentation
By just running the program, the program defaults to showing how many times Easter happens on each day all the way until it starts to repeat over again every 5,700,000 years. 

### Source Code
[Click here to view Source Code](../tree/master/oral_exam1/S1_Computus_Medium/src)
