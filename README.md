## Step 1 Implementation 
### // Post-Gesture Conversion
1. The numbers are written in the trailing expression and the operators are put on the operator stack.
2. Put the opening parenthesis as it is, and if the closing parenthesis is entered, take it out of the operator stack until the opening parenthesis is found, and write it in the expression for the backward expression.
At this time, the parentheses are erased from the stack.
3. Write the postfix expression until the operator has a higher precedence than the top node of the stack. If the current operator has a higher priority than the top-level node in the stack, or if there is no value on the stack, put it on the stack and end it.
4. At the end of the lemma, the operator on the stack



## Implement Phase 2 
### // Calculate a decimal number
-> When the decimal point comes in, add the decimal point value to the variable that stores the value.
Change stack type from int to double to compute prime numbers
Decided to show the decimal number up to the second digit
### // Calculate negative numbers
-> should be subtracted from minus or negative.
If there is another operator in front, '-' means negative
If the leading '-' is negative
### // Calculate the rest
The data type is double in decimal computation, so the rest of the computation is not straightforward.
Fixed by int conversion


## Three-step implementation
### // Change structure
Check if parentheses are preceded by a number without an operator or if there is a '-' that represents a negative number
It was difficult to distinguish multiplication omission in the steps of replacing and calculating the postfix notation that was implemented.
So I added a step that can be combined with adding omitted operators, separating negative numbers, calculating prime numbers, and checking error expressions.
### // Add omitted operators
Multiplication is abbreviated before and after parentheses
Add the omitted multiplication operator in the formula reconstruction step.
### // Check for errors
No data coming in
If the size of the array is exceeded


## Four levels of implementation
### // Calculate squared
Squares are difficult to prioritize
Square from the back
That is, the squared sign has a higher precedence
Existing operators have popped out of the same operator, but the square operator has to be stacked on top of the POP.
### // Implementing Factorial
Implemented in a non-recursive fashion and breaks if the number goes to infinity.



