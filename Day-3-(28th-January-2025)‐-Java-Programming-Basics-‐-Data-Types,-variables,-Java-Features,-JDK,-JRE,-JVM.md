
---

# Java Programming Basics

**28th January 2025**

## Table of Contents
1. [[What is Java?](https://chatgpt.com/#what-is-java)](#what-is-java)
2. [[Is Java OOPs Supported?](https://chatgpt.com/#is-java-oops-supported)](#is-java-oops-supported)
3. [[The Four Pillars of OOP](https://chatgpt.com/#the-four-pillars-of-oop)](#the-four-pillars-of-oop)
4. [[What is a Class in Java?](https://chatgpt.com/#what-is-a-class-in-java)](#what-is-a-class-in-java)
5. [[What is an Object in Java? How to Create an Object in Java?](https://chatgpt.com/#what-is-an-object-in-java-how-to-create-an-object-in-java)](#what-is-an-object-in-java-how-to-create-an-object-in-java)
6. [[Java Features](https://chatgpt.com/#java-features)](#java-features)
7. [[History of Java](https://chatgpt.com/#history-of-java)](#history-of-java)
8. [[What is JDK, JRE, and JVM?](https://chatgpt.com/#what-is-jdk-jre-and-jvm)](#what-is-jdk-jre-and-jvm)
9. [[How to Compile and Run a Java Program in CMD](https://chatgpt.com/#how-to-compile-and-run-a-java-program-in-cmd)](#how-to-compile-and-run-a-java-program-in-cmd)
10. [[Java Data Types](https://chatgpt.com/#java-data-types)](#java-data-types)
11. [[Java Data Types Example](https://chatgpt.com/#java-data-types-example)](#java-data-types-example)
12. [[Additional Information](https://chatgpt.com/#additional-information)](#additional-information)

---

## What is Java?

Java is a high-level, class-based, object-oriented programming language that is designed to have as few implementation dependencies as possible. It allows developers to write code that runs on any platform without modification.

---

## Is Java OOPs Supported?

Yes, Java is an object-oriented programming (OOP) language. It supports all the key principles of OOP:

- **Encapsulation**
- **Inheritance**
- **Polymorphism**
- **Abstraction**

---

## The Four Pillars of OOP

1. **Inheritance**: Mechanism to define a new class using the properties and methods of an existing class.
2. **Polymorphism**: Ability to take many forms; allows a method to behave differently based on the object calling it.
3. **Encapsulation**: Wrapping of data (variables) and code (methods) together into a single unit called a class.
4. **Abstraction**: Hiding the implementation details and showing only the necessary features of an object.

---

## What is a Class in Java?

A class is a blueprint or template from which objects are created. It defines properties (variables) and behaviors (methods) for objects.

### Key points:
- **Main Method**: The entry point of any Java program where the execution starts. The JVM invokes this method.
- **Methods**: Can be user-defined (static or instance methods).
- **Objects**: Instances of a class created using the `new` keyword.
- **Variables**: Can be instance (non-static), static, or local.

```java
public class Employee {
    public static void main(String[] args) {
        Employee emp = new Employee(); // Creates an object using the default constructor
    }
}
```

---

## What is an Object in Java? How to Create an Object in Java?

An object is an instance of a class. It is created using the `new` keyword.

### Syntax:

```java
ClassName objName = new Constructor();
```

### Example:

```java
public class Employee {
    public static void main(String[] args) {
        Employee emp = new Employee(); // Creates an object using the default constructor
    }
}
```

---

## Java Features

1. **Ease of Use**: Java has a simple syntax that is easy to understand.
2. **Security**: Java provides a secure environment through its security manager and bytecode verifier.
3. **Platform Independence**: Write once, run anywhere (WORA). Java applications are platform-independent thanks to the Java Virtual Machine (JVM).
4. **Object-Oriented**: Java supports the four main pillars of object-oriented programming.
5. **High Performance**: Java offers high performance with Just-In-Time (JIT) compilation.
6. **Banking and Security**: Java is widely used in banking and finance due to its reliability and security features.
7. **Versatility**: Java can be used for creating web, mobile, and desktop applications.

---

## History of Java

- **Born**: 1991
- **Created By**: James Gosling, Sun Microsystems
- **Original Name**: Oak (later changed to Java)

---

## What is JDK, JRE, and JVM?

1. **JDK (Java Development Kit)**: The JDK is a software development kit used to develop Java applications. It includes the JRE (Java Runtime Environment) along with development tools such as compilers and debuggers.
   
2. **JRE (Java Runtime Environment)**: The JRE provides libraries and the JVM necessary to run Java applications.
   
3. **JVM (Java Virtual Machine)**: The JVM is responsible for running Java bytecode and providing platform independence.

---

## How to Compile and Run a Java Program in CMD

### To compile a Java program:
1. Save your Java file (e.g., `Test.java`).
2. Open Command Prompt and navigate to the directory containing the file.
3. Run the following command to compile:
   ```bash
   javac Test.java
   ```
   This will generate a `.class` file (bytecode).

### To run the Java program:
1. After compiling, run the program using:
   ```bash
   java Test
   ```
   This will execute the `Test.class` file on the JVM.

---

## Java Data Types

### Primitive Data Types:
- **boolean**: Represents true or false values.
- **char**: Represents a single character (e.g., 'a', '$').
- **byte**: 8-bit integer.
- **short**: 16-bit integer.
- **int**: 32-bit integer.
- **long**: 64-bit integer.
- **float**: 32-bit floating-point number.
- **double**: 64-bit floating-point number.

### Non-Primitive Data Types:
- **String**: Sequence of characters (e.g., "hello").
- **Array**: Collection of elements.
- **Class**: A custom-defined data type.
- **Interface**: Defines a contract for classes.
- **Object**: An instance of a class.

---

## Java Data Types Example

```java
package datatypes;

public class DataTypes {
    public static void main(String[] args) {

        // Primitive Data Types
        boolean flag1 = true;
        boolean flag2 = false;
        System.out.println(flag1);
        System.out.println(flag2);

        char myChar1 = 'a';
        char myChar2 = 'b';
        System.out.println(myChar1);
        System.out.println(myChar2);

        int myInt1 = 10;
        int myInt2 = 22;
        System.out.println(myInt1);
        System.out.println(myInt2);

        float myFloat1 = 2.3F;
        double myDouble = 3.4411111111;
        System.out.println(myFloat1);
        System.out.println(myDouble);

        // Non-Primitive Data Types
        String name = "Amit";
        System.out.println(name);

        String obj = new String();
        System.out.println(obj);

        String[] arr = new String[3];
        arr[0] = "test20";
        System.out.println(arr[0]);
    }
}
```

---

## Additional Information

### How to Create a Java Project in Eclipse:
1. Click `New > Java Project`.
2. Name the project and click `Finish`.

### How to Create a Package in Eclipse:
1. Right-click on `src`, then `New > Package`.
2. Enter the package name and click `Finish`.

### How to Add a Class in Eclipse:
1. Right-click on the package.
2. Select `New > Class`.
3. Provide the class name and check the option `public static void main(String[] args)` for the main method, then click `Finish`.

### How to Run a Java Program in Eclipse:
1. Right-click on the file and select `Run As > Java Application`.
2. Alternatively, click the `Run` button in the toolbar.

### Enabling Views in Eclipse:
1. Go to `Window > Show View`.
2. Select the required view (e.g., `Outline`, `Breakpoints`, etc.).

---

