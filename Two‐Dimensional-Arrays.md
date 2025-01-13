## Two-Dimensional Arrays in Java

Two-dimensional arrays in Java are essential for storing data in a tabular format, where data is organized into rows and columns. This structure is particularly useful for representing matrices, grids, or any data that naturally fits into a table format.

### Creating Two-Dimensional Arrays

In Java, a two-dimensional array is essentially an array of arrays. To declare a two-dimensional array, you specify the type of elements it will hold followed by two sets of square brackets.

#### Syntax

```java
dataType[][] arrayName = new dataType[rows][columns];
```

- **dataType**: The type of data the array will hold (e.g., `int`, `String`).
- **rows**: The number of rows in the array.
- **columns**: The number of columns in the array.

#### Example

```java
int[][] matrix = new int[3][4]; // A 3x4 integer matrix
```

### Initializing Two-Dimensional Arrays

You can initialize a two-dimensional array at the time of declaration or afterwards.

#### Initialization at Declaration

```java
int[][] matrix = {
    {1, 2, 3, 4},
    {5, 6, 7, 8},
    {9, 10, 11, 12}
};
```

#### Initialization After Declaration

```java
int[][] matrix = new int[3][4];
matrix[0][0] = 1;
matrix[0][1] = 2;
// Continue initializing other elements...
```

### Accessing Elements in Two-Dimensional Arrays

To access an element in a two-dimensional array, you use the row and column indices. Remember that indexing starts from zero.

#### Syntax

```java
arrayName[rowIndex][columnIndex];
```

#### Example

```java
int value = matrix[1][2]; // Accesses the element at row 1, column 2 (which is 7)
System.out.println(value); // Output: 7
```

### Practical Examples of Two-Dimensional Arrays

1. **Storing Student Grades**

   Let's consider a scenario where we want to store the grades of three students across three subjects.

   ```java
   public class StudentGrades {
       public static void main(String[] args) {
           String[] subjects = {"Math", "Science", "English"};
           int[][] grades = {
               {85, 90, 80}, // Grades for Student 1
               {78, 88, 92}, // Grades for Student 2
               {90, 85, 95}  // Grades for Student 3
           };

           for (int i = 0; i < grades.length; i++) {
               System.out.print("Student " + (i + 1) + ": ");
               for (int j = 0; j < grades[i].length; j++) {
                   System.out.print(subjects[j] + ": " + grades[i][j] + " ");
               }
               System.out.println();
           }
       }
   }
   ```

   **Output:**
   ```
   Student 1: Math: 85 Science: 90 English: 80 
   Student 2: Math: 78 Science: 88 English: 92 
   Student 3: Math: 90 Science: 85 English: 95 
   ```

2. **Matrix Operations**

   You can also perform operations on matrices using two-dimensional arrays. For example, let's add two matrices.

   ```java
   public class MatrixAddition {
       public static void main(String[] args) {
           int[][] matrixA = {
               {1, 2},
               {3, 4}
           };
           int[][] matrixB = {
               {5, 6},
               {7, 8}
           };
           int[][] result = new int[2][2];

           for (int i = 0; i < matrixA.length; i++) {
               for (int j = 0; j < matrixA[i].length; j++) {
                   result[i][j] = matrixA[i][j] + matrixB[i][j];
               }
           }

           System.out.println("Resultant Matrix:");
           for (int[] row : result) {
               for (int value : row) {
                   System.out.print(value + " ");
               }
               System.out.println();
           }
       }
   }
   ```

   **Output:**
   ```
   Resultant Matrix:
   6 8 
   10 12 
   ```

### Summary

Two-dimensional arrays are a powerful feature in Java that allows developers to manage data efficiently in a structured format. They are particularly useful when dealing with data that is naturally organized in rows and columns.

### References

- [Scaler Topics on Two Dimensional Array](https://www.scaler.com/topics/two-dimensional-array-in-java/) [1]
- [Code Institute Guide to Two-Dimensional Arrays](https://codeinstitute.net/global/blog/two-dimensional-arrays/) [2]
- [AP CSA Java Review on Two-Dimensional Arrays](https://runestone.academy/ns/books/published/apcsareview/Array2dBasics/a2dBasics.html) [3]
