#### Data Types
*   Describe possible operations on data and its storage method in memory.
*   Classified into two (2): **Primitive (Standard)** and **Abstract (Derived)** data types.
----
*   **Primitive Data Types**
    *   Built into the Java language; these are [not objects and have no methods].
    *   **Eight (8) Primitive Types**:
        1. `byte`: Byte Length Integer | `8 bit` | Default: `0` | Range: `-128` to `+127` signed
        2. `short`: Short Integer | `16 bit` | Default: `0` | Range: `-32,768` to `+32,767`
        3. `int`: Integer (number) | `32 bit` | Default: `0` | Range: `-2,147,483,648` to `2,147,483,647`
        4. `long`: Long Integer | `64 bit` | Default: `0L` | Range: $-2^{63}$ to $2^{63}-1$
        5. `float`: Single Precision Floating Point | `32 bit` | Default: `0.0f` | Range: $\pm 1.4 \times 10^{-45}$ to $\pm 3.4 \times 10^{38}$
        6. `double`: Double-Precision Floating Point | `64 bit` | Default: `0.0d` | Range: $\pm 4.9 \times 10^{-324}$ to $\pm 1.8 \times 10^{308}$
        7. `char`: A simple character | `16 bit` (listed as 8 bit in handout table) | Default: `\u0000` | Range: `0` to `65,535`
        8. `boolean`: A Boolean (`true` or `false`) | `1 bit` | Default: `false`
----
*   **Integer Types**
    *   Java does [not support unsigned integers]; all four (`byte`, `short`, `int`, `long`) are signed (positive and negative).
    *   **Byte**: Smallest integer type (`byte b;`).
    *   **Short**: Holds values between -32,768 and 32,767 (`short a;`). Can be initialized with hexadecimal using `0x` prefix (e.g., `0x4A8`).
    *   **Int**: Best choice for integers because `byte` and `short` values are automatically promoted to `int` in expressions.
    *   **Long**: Holds very large numbers; requires a capital `'L'` right after the value (`long distance = 84564L;`).
----
*   **Floating Point Types**
    *   Also called **"real numbers"**, used when expressions need fractional accuracy.
    *   **Float**: Single precision; faster on some processors and takes half the space of `double`. Requires a small `'f'` (or `'F'`) at the end of the value (`float pi = 3.14f;`).
    *   **Double**: Double precision; faster on modern processors optimized for high-speed math (`double pi = 3.141590;`, `d`/`D` suffix is optional).
----
*   **Character Types**
    *   **ASCII (Byte)**: Recognizes characters by ASCII numbers; allows `byte` to hold a single-quoted character (`byte Gender = 'F';`).
    *   **Unicode (`char`)**: Supports Latin-based and non-Latin-based languages; initialized in single quotes (`char gender = 'f';`).
----
*   **Boolean**
    *   Used for logical values (`true` or `false` only); returned by relational operators.
----
*   **Abstract Data Types**
    *   Based on primitive data types but with [more functionality].
    *   **String**: Stores letters, digits, and symbols. Mathematical calculations are [not allowed] on Strings, even if they contain digits, though it provides methods for linking, searching, and extracting text.
----
#### Constants and Variables
*   **Variables vs. Constants**
    *   **Variables**: Values [can be changed] in a program; defined by an identifier, type, and optional initialization.
    *   **Constants**: Values [cannot be changed] once assigned.
----
*   **Variable Naming Rules & Conventions**
    *   Must be meaningful, short, unique, and contain [no embedded spaces or symbols] (except underscores `_` and dollar signs `$`).
    *   Must begin with a [letter, `$`, or `_`] (followed by letters, digits `0-9`, `$`, or `_`).
    *   **Keywords/Reserved words** cannot be used as variable names (e.g., `switch`).
    *   **Java Conventions**: Variable names are nouns, start with a lowercase letter, and capitalize the first letter of subsequent words (camelCase) or use underscores (`emp_gender`, `student_age`).
----
*   **Declaring and Initializing Variables**
    *   Syntax: `Type identifier [= value] [, identifier [= value]];`
    *   Class member variables of primitive types receive automatic default values (`0`, `0L`, `0.0`, `'\u0000'`, `false`), while Abstract Data Types default to `null`. Local variables declared inside a method must be initialized before use or Java returns an error.
----
*   **Literals**
    *   Constant values assigned to primitive or String variables/constants:
        1. **Boolean literals**: `true` or `false` (cannot use numbers).
        2. **Integer literals**: Can be represented as Octal (prefixed with `0`), Hexadecimal (prefixed with `0x`), or Binary (prefixed with `0B` or `0b`). Underscores (`_`) improve readability (`0b0101_0101`), but cannot be placed at the start or end of a literal.
        3. **Floating-point literals**: Numbers with a decimal fraction; `float` requires suffix `f`/`F` to avoid loss-of-precision compiler errors.
        4. **Character literals**: Enclosed in single quotes (`' '`); supports Unicode (`'\u004E'`) and escape sequences with a backslash (`'\n'` for newline, `'\t'` for tab, `'\"'` for double quote).
        5. **String literals**: Enclosed in double quotes (`" "`) (`String s = "All emotions are valid";`).
```[cite: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11]