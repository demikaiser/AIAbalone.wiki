<THIS DOCUMENT IS BEING WRITTEN, NOT A FINAL VERSION - WILL BE UPDATED WHEN CHIEN OFFICIALLY RELEASE D3>

## Introduction

The evaluation functions for the project will be developed individually, 
then we will discuss about each of them to choose the best evaluation function for the entire project.

The evaluation function MUST have a very strict format, the signature of the pseudocode:

int EvaluationFunction(Player player, BoardConfiguration board)

NOTE: Please use the player info for making more sophisticated evaluation function.
It is purely optional, if you decide not to use player info, it's totally fine too.

It has to take player info and a board configuration as input, and return the evaluated integer value.
Only integer values are allowed to return because of the efficiency of the sorting later.
Technically there is no range limit, but too big number slows the system down. The realistic
range would be 0 to 10000, and you can't use any deduction or negative values.

If you want to make some multiple evaluation functions, you have to add all scores up
at the end. There are ways to do it, but one example should be:

TotalEvaluationFunction = EvaluationFunction1 + EvaluationFunction2 + EvaluationFunction3

So the final score would be evaluated from the individual functions.

## Place to Put Your Code (VERY IMPORTANT)

YOU SHOULD ONLY EDIT ONE FILE to work on your own evaluation function(s). If Jake is working on his,
there is a file ai_evaluation_function_Jake.py. All team members have their own file, named
ai_evaluation_function_YOURNAMEHERE.py. Make a new branch and start working. This rule is for preventing 
some future conflict and managing the project properly. You can make a pull request if you want your code
in the main branch but it's not really necessary until we have a discussion what evaluation functions
we are going to use for the entire project.

