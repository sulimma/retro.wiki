The only primitive type are signed and unsigned fixed point types. 
Here are some ways to declare signals.   
```
x, y and counter are signals of type s17.3 
x, y, counter are signal s17.3 
x is s17.3
x = 10011.1 is s17.3
x is s17   
``` 
The numbers before and after the dots denote the precision. Integers can be declared by omitting the precision after the dot.
Boolean values can be represented by s1.

## Arithmetic Operators
The Arithmetic Operators never overflow. Intermediate values are created large enough that the result will fit without overflow. Only assignments cut the length of the result back to the size of the left hand size.
Smaller operands are extended using copies of the sign bit to the left and by zero on the right.
If any of the operators is signed the result is also signed.

|Operator|Operation | Size of Result|
|---|---|---|
| * | Multiplication | <xa + ya>.<xb+yb>
| + | Addition       | <max(xa, ya)+1>.<max(xb, yb)>
| - | Subtraction    | <max(xa, ya)+1>.<max(xb, yb)>
| - | unary negative | < a >.< b > for signed, <a+1>.< b > for unsigned

## Bitwise Operators
Bitwise operators don't change the size of the variables. If any of the operators is signed the result is also signed.
|ASCII | Unicode | Operation | Size of Result|
|---|---|---|---|
| & | &#8743; | and | <max(xa, ya)>.<max(xb, yb)>
|   | &#8744; |  or | <max(xa, ya)>.<max(xb, yb)>
| ^ | &#8853; |  xor | <max(xa, ya)>.<max(xb, yb)>
| ~ | &#172;  |  not | <a>.<b>

## Comparison Operators
Comparison operators return results of type s1. 
Greater than (and its derivatives) are implemented by subtraction. The sign bit is the result.
Comparison for equality is implemented &#172; (a &#8853; b) > 0.

|ASCII | Unicode | Operation | Size of Result|
|--- |---|---|---|
| >  | >        | greater          | 1
| >= | &#8804;  | greater or equal | 1
| <= | &#8805;  |  less or equal   | 1
| <  | >        |  less            | 1
| =  | =        |  equal           | 1
| != |  &#8800; |not equal | 1

## Shift and Rotate operators
 



 
