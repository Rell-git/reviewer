#### Input and Output
*   **Input**
    *   It is the process of `[ENTERING DATA IN SOFTWARE]` running on a computer through typed text, various types of files, or mouse commands.
*   **Output**
    *   It is the [DATA PROCESSED BY THE SOFTWARE] that can be directed at printers, screens, monitors, and other devices that display output.
    *   Programmers' output is usually a [WORKING APPLICATION OR SOFTWARE].

#### Output
*   A program must perform or produce any type of output to be considered useful.
*   In programming, only [OUTPUT TO A SCREEN] is expected.
----
*   **Console Output (`System.out`)**
    *   Java uses `System.out` to refer to the [CONSOLE OUTPUT], the output sent to the monitor.
    *   Statements are terminated with a semi-colon (`;`).
*   **Output Methods**
    *   `System.out.println()` (**Print Line**)
        *   Part of the Java API (a predefined set of classes not part of the core language).
        *   Displays a primitive value or string to the screen and [MOVES THE CURSOR DOWN TO THE NEXT LINE] (`ln`).
    *   `System.out.print()`
        *   Displays the string to the screen, but the [CURSOR IS PLACED NEXT TO OR AT THE END OF THE STRING] on the same line.
    *   `System.out.println();`
        *   Produces a blank line [ONLY WHEN THERE IS NO PRECEDING `System.out.print();`] statement on the same code segment.
*   **Sample Program**
OutputSample.java
```java
class OutputSample {
    public static void main(String[] args) {
        System.out.println("Hello World!");
    }
}
```

#### Input
*   Input is vital because it is the way to [CHANGE THE OUTPUT OF A PROGRAM] without editing and recompiling it before executing again.
*   Unlike output, input is [NOT DIRECTLY SUPPORTED BY JAVA].
----
*   **Packages and `import` Statement**
    *   All predefined classes and methods in the Java API are organized into [PACKAGES].
    *   `import java.util.Scanner;`: Imports the `Scanner` class of the `java.util` package.
    *   `import java.util.*;`: Uses an asterisk (`*`) to indicate that [ANY CLASS INSIDE THE `java.util` PACKAGE] can be used (supports collections, data, and calendar operations).
    *   `java.lang`: Contains the `System` and `Math` classes; [AUTOMATICALLY IMPORTED] into all Java programs.
*   **Using the `Scanner` Class**
    *   `System.in`: Refers to the [KEYBOARD], which is considered the standard input device.
    *   `Scanner scanner = new Scanner(System.in);`: Creates a new instance (a `Scanner` object) to get input from the keyboard.
    *   **Prompts**: A user-friendly `System.out.print()` message placed before the input method so the user understands what value is expected instead of seeing a blank blinking cursor.
    *   **Scanner Input Methods**:
        1. `nextInt()`: Makes the system wait until an [INTEGER] is entered from the keyboard.
        2. `nextDouble()`: Used to read [DOUBLE DATA TYPE] numbers.
        3. `next()`: Reads a [WORD OF A STRING TYPE] that ends before a space.
        4. `nextLine()`: Reads an [ENTIRE LINE OF TEXT] of type String.
*   **Final Sample Program**
InputOutput.java
```java
import java.util.*;

class InputOutput {
    public static void main(String[] args) {
        int num;
        Scanner scanner;
        scanner = new Scanner(System.in);

        System.out.print("Enter an integer: "); // new added prompt
        num = scanner.nextInt();

        System.out.println("The integer is " + num);
    }
}
```