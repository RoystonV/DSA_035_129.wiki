DOC:
[DSA ASSIGNMENT PART A.pdf](https://github.com/RoystonV/DSA_035_129/files/14736412/DSA.ASSIGNMENT.PART.A.pdf)


Variables and Data Types
Difference between Variable and Data Type:

A variable in C programming is generally defined by the user and can take different values, whereas a data type is system-defined and has specific values.
Example: int c. Here, int is a data type whereas c is a variable defined by the user.
Concept of Data Types:

Data types in C programming define the type of data that a variable can hold and specify the size of the variable in memory.
Common data types in C:
int: Stores integer data with 4 bytes of memory.
char: Used to store single characters and occupies 1 byte of memory.
float: Stores floating-point numbers (decimals) and occupies 4 bytes of memory.
Declaring and Initializing Variables:

Variables are declared using the syntax: data_type variable_name;
To initialize a variable, assign it a value using =: data_type variable_name = value;
Example: int data = 10;
Scope and Lifetime of Variables:

Scope defines where a variable can be accessed in a program.
Global variables are declared outside functions, accessible throughout the program.
Local variables are declared within functions or blocks and have limited scope.
Type Casting:

Type casting is the process of converting a value from one data type to another.
Necessary when compiler generates errors or warnings due to incompatible data types.
Example: int x = (int)3.14;
Ternary Conditional Operator (?:):

Provides a compact way to write conditional expressions, similar to if-else statements.
Example:
c
Copy code
int num = 10;
const char* result = (num % 2 == 0)? “even”: “odd”;
Bitwise Operators:

Used to perform operations at the bit level of integer operands.
Examples include bitwise AND (&), OR (|), XOR (^).
Postfix vs. Prefix Increment Operators (++):

Postfix increments after using the current value, while prefix increments before.
Example:
c
Copy code
int num = 10;
num--; // Postfix decrement
--num; // Prefix decrement
Logical AND (&&) and Logical OR (||) Operators:

Used to combine multiple conditions in conditional expressions.
Logical AND (&&) returns true if both operands are true.
Logical OR (||) returns true if at least one operand is true.
Operator Precedence and Associativity:

Precedence defines the order of evaluation; higher precedence operators are evaluated first.
Associativity determines the order of evaluation for operators with the same precedence.
Example: result = 10 + 5 * 2;
Switch Statement vs. If-Else Statement:

Switch is ideal for evaluating a single variable against multiple values.
If-else is more flexible and suitable for complex conditions.
Nested Control Structures:

Nested structures involve using one control structure within another.
Example: Nested if-else statements.
Break and Continue Statements:

Break: Terminates the loop prematurely.
Continue: Skips the rest of the code inside the loop for the current iteration.
Example: Using break and continue in loops.
Advantages of For Loop over While Loop:

For loop's initialization, condition, and iteration are in one line, making it more concise.
Example: Comparing for loop and while loop.
Short-Circuit Evaluation:

Stops logical expression evaluation as soon as the result is determined.
Used in logical expressions to prevent errors or side effects.
Example: Short-circuit evaluation in if statements.
Function Prototype:

Declaration of a function before its actual implementation.
Necessary for compiler verification and providing documentation.
Example: Function prototype syntax.
Call by Value vs. Call by Reference:

Call by value passes a copy of the value, while call by reference passes the memory address.
Examples: Call by value and call by reference functions.
Recursion:

Technique where a function calls itself to solve a problem.
Involves a base case to terminate recursion and recursive case to solve smaller instances.
Example: Recursive function.
Return Statement:

Terminates function execution and optionally returns a value.
Used to explicitly return from a function and provide results.
Example: Returning values from functions.
Function Parameters and Arguments:

Parameters define the input values of a function, while arguments are the values passed to parameters.
Arguments are passed by value by default.
Example: Function parameter and argument usage.
Arrays:

Collections of elements of the same data type stored in contiguous memory locations.
Declared with the data type and number of elements.
Example: Array declaration and initialization syntax.