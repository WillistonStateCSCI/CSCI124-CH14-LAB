# CSCI124-CH14-LAB
Programming Exercises From C++ Programming: From Problem Analysis to Program Design by DS Malik  
**Note:  There are no Auto-Grader Tests This Week!**

## CH14EX01 Instructions

Write a program that prompts the user to enter a length in feet and then enter a length in inches and outputs the equivalent length in centimeters. If the user enters a negative number or a non-digit number, throw and handle an appropriate exception and prompt the user to enter another set of numbers. 

Your error message should read **A non positive number is entered** and allow the user to try again. 

> Format your output with `setprecision(2)` to ensure the proper number of decimals for testing!

## CH14EX02 Instructions 

Redo *Programming Exercise 8* of *Chapter 4* so that your program handles exceptions such as division by zero and invalid input.

```
Chapter 4 Exercise 8 Original Instructions:
Write a program that mimics a calculator.  The program should take as input two integers and the operation to be performed.  It should then output the numbers, the operator and the result.  (For division, if the denominator is zero, output an appropriate message.)  Some sample outputs follow:
3 + 4 = 7
13 * 5 = 65
```

Your program should print **Division by zero** when 0 is entered for a denominator.  Feel free to modify both `divisionByZero.h` and `main.cpp` to complete the assignment.

## CH14EX04 Instructions  
Write a program that prompts the user to enter time in 12-hour notation. The program then outputs the time in 24-hour notation. 

Your program must contain three exception classes: `invalidHr`, `invalidMin`, and `invalidSec`. 

If the user enters an invalid value for hours, then the program should throw and catch an `invalidHr` object. 

Follow similar conventions for the invalid values of minutes and seconds.  

Blank `invalidHr.h`, `invalidMin.h`, `invalidSec.h` and `main.cpp` have been provided for you.