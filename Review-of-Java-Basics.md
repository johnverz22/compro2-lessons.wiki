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

---

### Try-Catch Exceptions

In Java, exceptions are unexpected events that occur during the execution of a program and can disrupt its normal flow. The `try-catch` block is used to handle these exceptions and prevent the program from crashing.

Example:

```java
try {
    int result = 10 / 0; // This will cause an ArithmeticException
    System.out.println("Result: " + result);
} catch (ArithmeticException e) {
    System.out.println("Cannot divide by zero! " + e.getMessage());
} finally {
    System.out.println("Execution completed.");
}
```

### File Writing

You can write data to a file in Java using the `FileWriter` class. Always remember to handle exceptions like `IOException` during file operations.

Example:

```java
import java.io.FileWriter;
import java.io.IOException;

public class FileWriteExample {
    public static void main(String[] args) {
        try (FileWriter writer = new FileWriter("output.txt")) {
            writer.write("Hello, World!");
            writer.write("\nThis is a file writing example.");
            System.out.println("Data successfully written to file.");
        } catch (IOException e) {
            System.out.println("An error occurred while writing to the file: " + e.getMessage());
        }
    }
}
```

### File Reading

Reading data from a file can be done using the `FileReader` class or other utilities like `BufferedReader`.

Example:

```java
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;

public class FileReadExample {
    public static void main(String[] args) {
        try (BufferedReader reader = new BufferedReader(new FileReader("output.txt"))) {
            String line;
            while ((line = reader.readLine()) != null) {
                System.out.println(line);
            }
        } catch (IOException e) {
            System.out.println("An error occurred while reading the file: " + e.getMessage());
        }
    }
}
```

---

# Sample Program: Student Grade Program

```java

import java.io.*;
import java.util.*;

public class Main {
    // Constants
    public static final int MIN_GRADE = 50;
    public static final int MAX_GRADE = 100;
    public static final String GRADES_FOLDER = "grades/";

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        // Data types and variables
        String studentName;
        String subjectName;
        double finalRating;
        boolean isValid = true;

        try {
            // Get student details
            System.out.print("Enter student name: ");
            studentName = scanner.nextLine();

            System.out.print("Enter subject name: ");
            subjectName = scanner.nextLine();

            // Array to store term grades
            double[] termGrades = new double[3];
            String[] termTitles = {"Prelim", "Midterm", "Finals"};

            // Loop to input grades
            for (int i = 0; i < 3; i++) {
                System.out.printf("Enter grade for %s: ", termTitles[i]);
                termGrades[i] = Double.parseDouble(scanner.nextLine());

                // Conditional to validate grades
                if (termGrades[i] < MIN_GRADE || termGrades[i] > MAX_GRADE) {
                    System.out.println("Invalid grade! Grades must be between " + MIN_GRADE + " and " + MAX_GRADE);
                    isValid = false;
                    break;
                }

            }

            if (isValid) {
                // Calculate final rating
                finalRating = getFinalRating(termGrades);

                // String manipulation
                String result = String.format("""
                        Student Name: %s
                        Subject: %s
                        Prelim: %.2f
                        Midterm: %.2f
                        Final: %.2f
                        Final Rating: %.2f
                        Status: %s""",
                        studentName, subjectName, termGrades[0], termGrades[1], termGrades[2],
                        finalRating, isPassed(finalRating));


                // Display results
                System.out.println("\nGrade Computation Results:");
                System.out.println("-------------------------");
                System.out.println(result);


                // Write to file
                String fileName = generateFileName(studentName);
                writeToFile(fileName, result);
                System.out.println("\nRecord saved to file: " + fileName);

                // Read and display files
                System.out.println("\nSaved Record:");
                readAllFilesInFolder();
            }

        } catch (NumberFormatException e) {
            System.out.println("Error: Please enter valid numbers!");
        } catch (IOException e) {
            System.out.println("Error handling file: " + e.getMessage());
        } finally {
            scanner.close();
        }
    }

   /**
     * Generates a file name for the student's grade record.
     * The file name is constructed using the last name and the first letter of the first name.
     *
     * @param studentName the full name of the student
     * @return the generated file name in the format "grades/LastName_grades.txt"
     */
    public static String generateFileName(String studentName) {
        return GRADES_FOLDER + studentName.substring(studentName.lastIndexOf(" ") + 1) + studentName.charAt(0) + "_grades.txt";
    }


    /**
     * Calculates the final rating based on the term grades.
     *
     * @param termGrades an array of double values representing the grades for Prelim, Midterm, and Final terms
     * @return the calculated final rating as a double
     */
    public static double getFinalRating(double[] termGrades) {
        return termGrades[0] * 0.3 + termGrades[1] * 0.3 + termGrades[2] * 0.4;
    }

    /**
     * Determines if the student passed or failed based on the final rating.
     *
     * @param finalRating the final rating of the student
     * @return "PASSED" if the final rating is greater than or equal to 75, otherwise "FAILED"
     */
    public static String isPassed(double finalRating) {
        if (finalRating < 75)
            return "FAILED";

        return "PASSED";
    }

    /**
     * Writes the content to a file.
     *
     * @param fileName the name of the file to write to
     * @param content  the content to write to the file
     * @throws IOException if an I/O error occurs
     */
    private static void writeToFile(String fileName, String content) throws IOException {
        try (BufferedWriter writer = new BufferedWriter(new FileWriter(fileName, false))) {
            writer.write(content);
        }
    }

    /**
     * Reads all files in the grades folder and displays their content.
     *
     * @throws IOException if an I/O error occurs
     */
    private static void readAllFilesInFolder() throws IOException {
        File folder = new File(GRADES_FOLDER);
        File[] listOfFiles = folder.listFiles();

        if (listOfFiles != null) {
            for (File file : listOfFiles) {
                if (file.isFile()) {
                    System.out.println("-------------------------");
                    readFromFile(file);
                }
            }
        } else {
            System.out.println("The folder is empty or does not exist.");
        }
    }

    /**
     * Reads the content of a file and displays it.
     *
     * @param file the file to read
     * @throws IOException if an I/O error occurs
     */
    private static void readFromFile(File file) throws IOException {
        try (BufferedReader reader = new BufferedReader(new FileReader(file))) {
            String line;
            while ((line = reader.readLine()) != null) {
                System.out.println(line);
            }
        }
    }
}
```

### References

- [Java Data Types - W3Schools](https://www.w3schools.com/java/java_data_types.asp)
  
- [Java Data Types - Javatpoint](https://www.javatpoint.com/java-data-types)

- [Single-Dimensional Arrays - Scientech Easy](https://www.scientecheasy.com/2021/08/one-dimensional-array-in-java.html)

