<THIS DOCUMENT IS BEING WRITTEN, NOT A FINAL VERSION>

## Introduction

The evaluation functions for the project will be developed individually, 
then we will discuss about each of them to choose the best evaluation function for the entire project.

The evaluation function MUST have a very strict format, the signature of the pseudocode:

int EvaluationFunction(BoardConfiguration board)

It has to take a board configuration as input, and return the evaluated integer value.
Only integer values are allowed to return because of the efficiency of the sorting later.
Technically there is no range limit, but too big number slows the system down. The realistic
range would be 0 to 10000, and you can't use any deduction or negative values.

If you want to make some multiple evaluation functions, you have to add all scores up
at the end. There are ways to do it, but one example should be:

TotalEvaluationFunction = EvaluationFunction1 + EvaluationFunction2 + EvaluationFunction3

So the final score would be evaluated from the individual functions.

## Place to Put Your Code (VERY IMPORTANT)

TBD

## How to Test Your Own Evaluation Functions

TBD
