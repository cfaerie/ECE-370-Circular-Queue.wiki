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
case: ALPHABET: Output content(Next) to Queue; break;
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