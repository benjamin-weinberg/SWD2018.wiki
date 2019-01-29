# 23-13_CircularBuffer_Medium
[Home](home)

### Problem Statement

Reimplement the example in Section 23.8 using the Lock and Condition concepts presented in Section 23.9

### Developer Documentation

Starting with the example from 23.8, the only edits are to the `LockingCircularBuffer` class. Without using the `synchronized` keyword, the multithreaded program will lock objects using Lock and Condition. 

UML Diagram:

![uml_diagram](../blob/master/Exam2/23-13_CircularBuffer_Medium/doc/Buffer.png?raw=true)

### User Documentation

To use this buffer, make a producer and a consumer. Use `displayState()` to show the initial state of the buffer. The buffer can hold 3 int values.

### Source Code
[Link to Source Code](../tree/master/Exam2/23-13_CircularBuffer_Medium/src)