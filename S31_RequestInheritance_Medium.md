# S31_RequestInheritance_Medium
[Home](home)

### Problem Statement

YOUR COMPUTER HAS CRASHED AND YOU HAVE LOST YOUR REQUEST INHERITANCE HIERARCHY!!!!!!! 
All that remains of this catastrophe is your Server class, a DataGenerator class and some old output. 
Back in the pre-crash days, your server would take in a variety of requests and print diagnostic information about each request. 
Your mission, should you choose to accept, would be to reverse engineer an inheritance hierarchy that will model different kinds of requests with minimal code repetition.   

### Developer Documentation

Each class in this project handles a different type of request to the server. Each class has a `toString()` method to allow for easy printing of the children, it will print out the super's to string method and then follow with adding on its own members. The static `timesrequested` allows the program to count the total amount of times that each type of request is called.

UML Diagram:
![uml_diagram](../blob/master/Exam1/S31_RequestInheritance_Medium/src/DataGenerator.png?raw=true)

### User Documentation

This will automatically pull random data from the Data Generator and provide them to the server for processing. The server will print information about each request to the terminal.

### Source Code
[Link to Source Code](../tree/master/Exam1/S31_RequestInheritance_Medium/src/)