## The Java Environment
* **Java**
    * Its a free-to-use and highly dynamic high-level programming language for coding programs.

* **Java Runtime Environment (JRE)**
    * It is the software that Java Programs require to run correctly.
    * It provides class libraries and other resources.

        * The advantages of using Java includes the following:
            * **Active Community Support**
                * Given its popularity and longevity
            * **High-Quality Learning Resources**
                * Learning resources such as detailed documentation, comprehensive books and courses are available to new programmers for additional support
            * **Inbuilt Functions and Libraries**
                * Developers do not need to write every new function from scratch
                * Java provides a rich ecosystem of built-in functions and libraries to develop various applications.
            * **Security**
                * The Java security levels and restrictions are highly configurable.
            * **Platform Indeoendent**
                * Java code can be written once and run on any underlying platform
                * **Anywhere" (WORA) Philosophy** Which become a highly sought feature by developers

## Java Virtual Machine (JVM)
* It is a virtual machine that runs Java Applications as a run-time engine.
* Two (2) broad categories:
    * **Compilers**
        * The program is **written in natural English-like syntax** with compilers, and then the language then translates the entire code into machine language
    * **Interpreters**
        * This checks the **bytecode** and **communicates with the operating system**.
        * Executing the bytecode instructions line by line.

## Java APIs
* **API (Application Programming Interface)**
    * These are important software components bundled with the java Platform.

        * **Java APIs**
            * These are pre-written Java Program that plug and play existing functionality into a code, such as:
                * **Getting the time and date**
                * **Performing mathematical operations**
                * **Manipulating text**
    
## Java Skeleton
``Skeleton.java``
``` java
class Skeleton {
    public static void main(String[] args) {
        System,out.println("First Java Application"); //for display
    }
}

```
* Reserved Words:
    * Reserved words or **Keywords** are special word significant to the Java compiler.
    * These are cannot be used as **Variables**
    <details>
    <summary>Examples</summary>
        abstract, continue, assert, boolean, break, byte, case, catch, char, class, const, continue, default, do, double, else, enum, extends, final, finally, float, for, goto, if, implements, import, instanceof, int, interface, long, native, new, package, private, protected, public, return, short, static, strictfp, super, switch, synchronized, this, throw, throws, transient, try, void, volatile, while
    <details>

* **public**
    * Its a type of access or visibility
    * Its a **Modifier** 
* **static**
    * **static keyword** tells that this is a class method
* **void**
    * This means that the main is a **non-value-returning method**
    * Main is **not expected to return any value**
* **main**
    * known as **Main Method**
    * The execution must always begin with this: **Main Method**

* **Java Development Kit (JDK)**
    * This includes complete JRE tools for developing, debugging, and monitoring Java applications.
    * Its intalled on your computer to **Write, Compile and Execute** Java Programs.