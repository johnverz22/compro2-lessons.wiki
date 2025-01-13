## Review of Java Basics

### Introduction

This lesson covers fundamental concepts in Java programming, including variables, constants, data types, conditionals, the String class, the Character class, the Math class, loops, methods, and single-dimensional arrays. Understanding these concepts is crucial for building a strong foundation in Java.

### Variables and Constants

- **Variables**: A variable is a container for storing data values. In Java, every variable must have a specific data type.

  Example:
  ```java
  int age = 25; // age is a variable of type int
  ```

- **Constants**: A constant is a variable whose value cannot be changed once assigned. Constants are declared using the `final` keyword.

  Example:
  ```java
  final double PI = 3.14159; // PI is a constant
  ```

### Data Types

Java has two main categories of data types:

- **Primitive Data Types**: These are the basic data types provided by Java.
  
  | Data Type | Description |
  |-----------|-------------|
  | `byte`    | 8-bit signed integer (-128 to 127) |
  | `short`   | 16-bit signed integer (-32,768 to 32,767) |
  | `int`     | 32-bit signed integer (-2^31 to 2^31-1) |
  | `long`    | 64-bit signed integer (-2^63 to 2^63-1) |
  | `float`   | Single-precision 32-bit IEEE floating point |
  | `double`  | Double-precision 64-bit IEEE floating point |
  | `boolean` | Stores true or false values |
  | `char`    | Single 16-bit Unicode character |

- **Reference Data Types**: These include objects and arrays. The most commonly used reference type is the `String`.

### Conditionals

Conditionals allow you to execute certain blocks of code based on specific conditions. The main conditional statements in Java are:

- **if statement**:
  
  ```java
  if (age >= 18) {
      System.out.println("You are an adult.");
  }
  ```

- **if-else statement**:
  
  ```java
  if (age < 18) {
      System.out.println("You are a minor.");
  } else {
      System.out.println("You are an adult.");
  }
  ```

- **switch statement**:
  
  ```java
  switch (day) {
      case 1:
          System.out.println("Monday");
          break;
      case 2:
          System.out.println("Tuesday");
          break;
      default:
          System.out.println("Invalid day");
          break;
  }
  ```

### String Class

The `String` class in Java represents a sequence of characters. Strings are immutable, meaning once created, their values cannot be changed.

Example of creating and manipulating strings:

```java
String greeting = "Hello, World!";
int length = greeting.length(); // Get length of string
String upperCaseGreeting = greeting.toUpperCase(); // Convert to uppercase
```

### Character Class

The `Character` class provides methods for manipulating single characters. It includes methods for checking if a character is a digit or letter.

Example:

```java
char letter = 'A';
boolean isLetter = Character.isLetter(letter); // Check if it's a letter
```

### Math Class

The `Math` class provides methods for performing mathematical operations such as trigonometric functions, logarithms, and exponentiation.

Example:

```java
double squareRoot = Math.sqrt(16); // Returns the square root of a number
double power = Math.pow(2, 3); // Returns the value of one number raised to the power of another
```

### Loops

Loops allow you to execute a block of code multiple times. The primary types of loops in Java are:

- **for loop**:
  
```java
for (int i = 0; i < 5; i++) {
    System.out.println("Count: " + i);
}
```

- **while loop**:
  
```java
int i = 0;
while (i < 5) {
    System.out.println("Count: " + i);
    i++;
}
```

- **do-while loop**:
  
```java
int i = 0;
do {
    System.out.println("Count: " + i);
    i++;
} while (i < 5);
```

### Methods

Methods are blocks of code that perform specific tasks and can be reused throughout your program. They can take parameters and return values.

Example:

```java
public int add(int a, int b) {
    return a + b; // Returns the sum of two integers
}
```

### Single Dimensional Array

A single-dimensional array is a collection of elements that share the same data type. It can be declared and initialized as follows:

```java
int[] marks = {90, 85, 75}; // Declaration and initialization

// Accessing array elements
for (int i = 0; i < marks.length; i++) {
    System.out.println("Mark: " + marks[i]);
}
```

You can also create an array using the `new` keyword:

```java
int[] marks = new int[3]; // Declaration with size
marks[0] = 90; // Assigning values to array elements
marks[1] = 85;
marks[2] = 75;
```

### References

- [Java Data Types - W3Schools](https://www.w3schools.com/java/java_data_types.asp)
  
- [Java Data Types - Javatpoint](https://www.javatpoint.com/java-data-types)

- [Single-Dimensional Arrays - Scientech Easy](https://www.scientecheasy.com/2021/08/one-dimensional-array-in-java.html)

