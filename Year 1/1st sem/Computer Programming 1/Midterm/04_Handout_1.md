#### Operators and Expressions
*   **Operators**
    *   Symbols used to [compute and compare values and test multiple conditions].
    *   **Operand**: The value to be computed.
----
*   **Arithmetic Operators**
    *   Used to perform all mathematical operations.
    *   `+` (**Addition**): Adds an operand ($x = y + z$)
    *   `-` (**Subtraction**): Subtracts the right operand from the left operand ($x = y - z$)
    *   `*` (**Multiplication**): Multiplies the operands ($x = y * 3$)
    *   `/` (**Division**): Divides the left operand by the right operand ($x = y / z$)
    *   `%` (**Modulus**): Calculates the remainder of an integer division ($x = y \% z$)
    *   **`+` Operator with Numeric Data Types**
        *   Adding primitive numeric operands results in a primitive numeric data type.
        *   Java automatically converts any calculations of numeric data results to the `int` data type (e.g., adding two `byte` variables converts the result to `int` because `byte` only holds -128 to +127).
    *   **`+` Operator with String Data Type**
        *   If both operands are strings, it joins them into a single output (`"abc" + "xyz"` = `"abcxyz"`).
        *   If one operand is a string object, the second operand is converted into a string before joining (`2 + "abc"` = `"2abc"`).
----
*   **Assignment Operators**
    *   Assigns a specific value, variable, and/or function to another variable.
    *   `=` (**Assignment**): Assigns the right operand's value to the left operand ($x = y$)
    *   `+=` (**Add and Assignment**): $x += y$ (equivalent to $x = x + y$)
    *   `-=` (**Subtract and Assignment**): $x -= y$ (equivalent to $x = x - y$)
    *   `*=` (**Multiply and Assignment**): $x *= z$ (equivalent to $x = x * z$)
    *   `/=` (**Divide and Assignment**): $x /= z$ (equivalent to $x = x / z$)
    *   `%=` (**Modulus and Assignment**): $x \%= z$ (equivalent to $x = x \% z$)
    *   Multiple variables can be assigned at the same time (e.g., $x = y = 0;$).
----
*   **Unary Operators**
    *   Requires only [one operand].
    *   `+` (**Unary Plus**): Represents a positive value ($+a$)
    *   `-` (**Unary Minus**): Represents a negative value ($-a$)
    *   `++` (**Increment**): Increases the operand's value by 1 ($x++$)
    *   `--` (**Decrement**): Decreases the operand's value by 1 ($x--$)
    *   `!` (**Logical Complement**): Inverts the value of a Boolean variable ($!true$)
    *   **Two (2) Ways to Use Increment/Decrement**:
        1. **Prefix (Pre-increment/decrement)**: Precedes the variable (`++invar;`). If $x = 7$, `++x` becomes 8.
        2. **Suffix (Post-increment/decrement)**: Follows the variable (`invar--;`). If $x = 12$, `x--` becomes 11.
----
*   **Comparison Operators (Relational Operators)**
    *   Performs mathematical operations involving comparison between values.
    *   `==` (**Equal to**): $x == y$
    *   `!=` (**Not Equal to**): $x != y$
    *   `>` (**Greater Than**): $x > y$
    *   `<` (**Less Than**): $x < y$
    *   `>=` (**Greater Than or Equal to**): $x >= y$
    *   `<=` (**Less Than or Equal to**): $x <= y$
----
*   **Shift Operators**
    *   Works on bits of data by moving the bit pattern left or right using [integer data types only].
    *   Zeros (`0`) are used as fillings when shifting in any direction.
    *   `>>` (**Right Shift**): Shifts bits of the left operand right by the number specified in the second operand ($x = 9 \gg 2$ results in $2$).
    *   `<<` (**Left Shift**): Shifts bits to the left, filling zeros at the right ($x = 9 \ll 2$ results in $36$).
    *   `>>>` (**Right Unsigned Shift**): Same as right shift, but `0` is used and replaces the shifted bits ($x = -10 \ggg 3$).
----
*   **Bitwise Operators**
    *   Performs operations [bit-by-bit] on `byte`, `int`, `short`, `long`, and `char` data types (can also evaluate Boolean expressions).
    *   `&` (**AND**): Results in `1` if both bits are `1`; otherwise `0` ($x \& y$).
    *   `|` (**OR**): Results in `0` when both bits are `0`; otherwise `1` ($x | y$).
    *   `^` (**XOR**): Results in `0` if both bits are the same value, and `1` if they have different values ($x \wedge y$).
    *   `~` (**Inversion**): Converts all `1` bits to `0`s and all `0` bits to `1`s ($\sim x$).
----
*   **Logical Operators**
    *   Combines results of [Boolean expressions only].
    *   `&&` (**Logical AND**): Returns `true` if both operands are non-zero/true; otherwise `false` ($x > 4 \&\& y < 8$).
    *   `||` (**Logical OR**): Returns `true` if one or both operands are non-zero/true; otherwise `false` ($x > 4 || y < 8$).
----
*   **Conditional Operator (Ternary)**
    *   Used to control program flow (mainly in loop statements).
    *   Syntax: `(condition) ? val1 : val2`
    *   Evaluates `val1` if the condition is `true`, and `val2` if `false` (e.g., $x = (y > z) ? y : z$).
----
*   **Order of Precedence of Operators**
    *   Shows the hierarchy of which operations are performed first (from highest to lowest):
        1. **High Precedence**: `[]`, `()`
        2. **Unary**: `+`, `-`, `~`, `!`, `++`, `--`
        3. **Multiplicative**: `*`, `/`, `%`
        4. **Additive**: `+`, `-`
        5. **Shift**: `<<`, `>>`, `>>>`
        6. **Relational**: `<`, `<=`, `>=`, `>`
        7. **Equality**: `==`, `!=`
        8. **Bitwise**: `&`, `^`, `|`
        9. **Logical**: `&&`, `||`
        10. **Conditional**: `?:`
        11. **Assignment**: `=`, `+=`, `-=`, `*=`, `/=`, `%=`
----
#### Expressions
*   **Expression**
    *   A combination of [variables, constants, literals, and operators] to produce a single value (e.g., $23 + 16$ or $x = -82$).
----
*   **Expression Statement**
    *   Consists of an expression followed by a semicolon (`;`) to evaluate it and disregard the result.
----
*   **Types of Expressions in Java**
    *   **Arithmetic Expression**: Returns a numeric value based on operators and operands used (`z = x + y;`).
    *   **Assignment Expression**: Involves assigning a value to a variable (`a = a + 4;`).
    *   **Relational Expression**: Compares values using relational operators (`boolean result = x < y;`).
    *   **Logical Expression**: Involves logical operators (`boolean result = (j < k) && (k < 4);`).
    *   **Conditional Expression**: Uses the ternary operator (`?:`) to assign a value based on a condition (`int n = (l < m) ? 2 : 3;`).