# Infix vs. Postfix Expressions
Infix expressions are what we commonly see and use in mathematics.
Postfix expressions are easier for a computer program to handle and evaluate, compared to infix expressions.

__Infix__: ((3*2)+10)/2  
__PostFix__: 3 2 * 10+ 2/

Postfix is a re-ordering of the equation, according to priority/order of operations.
In the example above, the computer looks at two numbers, then it performs an operation on those numbers and saves the result. Then it uses that result with the next number, performs an operation, then saves the result. And so on, until the queue is empty.

## Algorithm for Infix to Postfix
This is the pseudocode algorithm.

```C++
while(next != EOL)
{
switch(content(Next))
{
case: DIGIT: Output content(Next) to Queue; break;
case: "(": PUSH content(Next) into Stack; break;
case: ")": POP the content in Stack to Queue until "(" is reached, POP it but not to Queue; break;
case: "operator": while(PRE(TOP) >= PRE(Next))
{
POP Stack to Queue;
}//while
PUSH content(Next); break;
case: "others": error;
}//switch
}//while
POP all in stack to Queue;
```
## Algorithm for Evaluating Postfix
```C++
//define a stack in float
//read from queue
if(content(Next) is DIGIT)
{
PUSH it into Stack;
}//if
if(content(Next) is OPERATOR)
{
POP (from stack) to var V2;
POP (from Stack) to var V1;
perform V1 OPERATOR V2, and result to V;
PUSH V to Stack;
}//if
```