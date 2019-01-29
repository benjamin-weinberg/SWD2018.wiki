# S37_QuickSort_Medium
[Home](home)

### Problem Statement

requirements
Create an array of size 100 and fill it with random numbers between 0 and 100      
display the unsorted array 
run two-pivot quicksort on the array 
and display the sorted array         


Rough outline of the algorithm
1. randomly select 2 pivot points within the array.       
2. these two pivots will create 3 partitions of your array.      
3. for each element of your array, move the element into the correct partition.     
4. run quicksort on each partition.
5. recombine sorted partitions.

Example
initial = [19,1,55,43,23,88,76,31,34,66]          
randomly select pivots --> 31 and 66            
sub arrays = [19,1,23,31] [55,43,34] [88,76,66]        
repeat until base case  

### Developer Documentation

This implementation of quicksort uses the random 2 pivots as the first and last element in the array. Algorithm described above.

UML Diagram:

![uml_diagram](../blob/master/Exam2/S37_QuickSort_Medium/doc/QuickSort.png?raw=true)

### User Documentation

Simply provide the array, lowest index, and highest index to the `quickSort()` method. If you wish, you can use the `printArray()` method to display the array (sorted or unsorted or both)

### Source Code
[Link to Source Code](../tree/master/Exam2/S37_QuickSort_Medium/src)