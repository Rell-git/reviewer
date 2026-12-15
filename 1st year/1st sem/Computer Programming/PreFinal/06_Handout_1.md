#### Control Structures
*   **Control Statements**
    *   Used to [CONTROL THE EXECUTION FLOW] of the program based on supplied data values and conditional logic.
    *   Java supports three (3) types of control statements:
        1. **Selection**
        2. **Repetition**
        3. **Branching**

#### Selection
*   Selection statements are [DECISION-MAKING STATEMENTS] that include `if`, `if-else`, and `switch` statements.
*   **`if` Statement**
    *   Followed by a logical/Boolean expression wherein data is compared, and a decision is made depending on the comparison result.
```java
if (boolean-expression) {
    statements;
}
```
*   **`if-else` Statement**
    *   An extension of the `if` statement that provides an [ALTERNATIVE ACTION WHEN THE `if` STATEMENT RESULTS IN A FALSE OUTCOME].
    *   **Block**: The set of statements between two curly braces (`{ }`).
```java
if (boolean-exprsn) {
    statements;
} else {
    statements;
}
```
*   **`switch` Statement**
    *   An easier implementation of the `if-else` statement used whenever there are [MULTIPLE VALUES POSSIBLE FOR A VARIABLE].
    *   Tests a variable or expression against `byte`, `short`, `char`, or `int` primitive data types only.
```java
switch (variable-name) {
    case exprsn1:
        statements;
        break;
    case exprsn2:
        statement;
        break;
    default:
        statement;
}
```
<details>
<summary>Switch Statement Rules</summary>

*   The data type of the `case` constant must match that of the `switch` variable.
*   `break;` exits the body of the `switch` control; if unused, control falls through and executes subsequent `case` statements.
*   `default:` executes if no `case` constant matches; it must always be the [LAST OPTION] in the `switch` construct if used.
*   Case expressions can be of either numeric or character data type, and cannot have the same value.
</details>

#### Repetition
*   Repetition statements are [LOOPING STATEMENTS] (`while`, `do-while`, and `for`) that repeat a section of code while a condition remains `true`.
*   **Iterations**: Refer to the [NUMBER OF TIMES THE LOOP BODY IS EXECUTED].
*   **`while` Loop Statement**
    *   Continues until the evaluating logical expression becomes `false` ([PRE-TEST LOOP]).
    *   **Loop Control Variable**: The variable checked in the Boolean expression.
    *   Used when the number of iterations is [UNKNOWN].
```java
while (boolean-exprsn) {
    statement;
}
```
*   **`do-while` Loop Statement**
    *   A [POST-TEST LOOP STATEMENT] where the `do` block executes first before the `while` condition is checked.
    *   Even if the condition is `false` on the first attempt, the `do` block is [EXECUTED AT LEAST ONCE].
    *   Used when the number of iterations is [UNKNOWN].
```java
do {
    statement;
} while (expression);
```
*   **`for` Loop Statement**
    *   Used when iterations are [KNOWN IN ADVANCE].
    *   **Three (3) Expressions inside Parentheses** (separated by semicolons):
        1. **Initialization**: Gives the loop variable an initial value (executed [ONLY ONCE] at the start).
        2. **Test**: Executes the condition each time before running the loop body.
        3. **Increment/Decrement**: Always executed when control returns to the beginning of the loop.
```java
for (initialization-exprsn; test-exprsn; increment_exprsn) {
    statement;
}
```
<details>
<summary>Common Mistake</summary>

*   Terminating the `for` loop header with a semicolon (`for (invar = 1; invar <= 10; invar++);`) creates a self-executing empty loop that moves to the next statement only after the loop condition becomes `false`.
</details>

#### Branching
*   Statements that [TRANSFER CONTROL TO ANOTHER PART OF THE PROGRAM].
*   **`break` Statement**
    *   Used for breaking loop executions (`while`, `do-while`, `for`) or terminating `switch` statements.
    *   **Two (2) Forms**:
        1. `break;` (**Unlabeled**): Breaks the [INNERMOST] loop or `switch` statement.
        2. `break label;` (**Labeled**): Breaks the [OUTERMOST] loop in a series of nested loops (a loop inside another loop).
*   **`continue` Statement**
    *   Used in looping statements to [SKIP THE CURRENT ITERATION] (ignoring statements written after `continue;`) and resume to the next iteration.
    *   Syntax: `continue;`
*   **`return` Statement**
    *   Transfers control to the [CALLER OF THE METHOD] and terminates method execution.
    *   **Two (2) Forms**:
        1. `return;`: Returns nothing (used when a method is declared with a `void` return type).
        2. `return expression;`: Returns the value evaluated from the expression (must match the caller method's return type).