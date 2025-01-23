## **Let's review 1D Array**
### **1D Array:**
A **1D array** is a single row of elements. Think of it as a line of lockers, each with a unique index.  

#### Example:
```java
int[] numbers = {10, 20, 30, 40};
```

| Index | 0   | 1   | 2   | 3   |
|-------|-----|-----|-----|-----|
| Value | 10  | 20  | 30  | 40  |

- To access `30`: `numbers[2]`

---

### **2D Array:**
A **2D array** organizes data into rows and columns, like a grid or table. Each element is accessed by a **row index** and a **column index**.  

#### Example:
```java
int[][] numbers = {
    {10, 20, 30}, // Row 0
    {40, 50, 60}, // Row 1
    {70, 80, 90}  // Row 2
};
```

| Row \ Column | **0**  | **1**  | **2**  |
|--------------|--------|--------|--------|
| **0**        | 10     | 20     | 30     |
| **1**        | 40     | 50     | 60     |
| **2**        | 70     | 80     | 90     |

- To access `50`: `numbers[1][1]` (Row 1, Column 1)  
- To access `90`: `numbers[2][2]` (Row 2, Column 2)

---

### **Visualizing the Difference**

#### 1D Array (Linear Layout):  
```
[10, 20, 30, 40]
```

#### 2D Array (Grid Layout):  
```
10  20  30
40  50  60
70  80  90
```

---

### Transition Thought:
- A **1D array** is perfect for storing a single list of related data, like test scores or names.  
- A **2D array** organizes data into two dimensions, making it suitable for grids like seating charts, matrices, or game boards.

---
  
## **What is a 2D Array?**  


A **2D array** is like a table or grid where data is stored in rows and columns. It's an array of arrays! If you already understand 1D arrays, think of a 2D array as adding another layer of organization to your data.  

- **Example**: A 2D array can store data like a seating chart, a game board, or a monthly calendar.

---

### **Declaring and Initializing a 2D Array**  

**Syntax**:  
```java
dataType[][] arrayName = new dataType[rows][columns];
```  

- `dataType`: The type of data the array will store (e.g., `int`, `String`).  
- `rows`: Number of rows.  
- `columns`: Number of columns.  

#### Example: Declaring and Initializing  
```java
int[][] numbers = {
    {1, 2, 3}, 
    {4, 5, 6}, 
    {7, 8, 9}
};
```

- Here, `numbers` is a 3x3 grid, where:  
  - Row 0: `{1, 2, 3}`  
  - Row 1: `{4, 5, 6}`  
  - Row 2: `{7, 8, 9}`  

---

### **Accessing Elements in a 2D Array**  
To access elements, use **row index** and **column index**:  
```java
int value = numbers[1][2]; // Access row 1, column 2 (value: 6)
System.out.println("Value: " + value);
```  

---

### **Fun Example: A Game Board**  
Let’s create a **Tic-Tac-Toe** board:  
```java
public class TicTacToe {
    public static void main(String[] args) {
        char[][] board = {
            {'X', 'O', 'X'},
            {'O', 'X', 'O'},
            {' ', ' ', 'X'}
        };

        // Print the board
        System.out.println("Tic-Tac-Toe Board:");
        for (int i = 0; i < board.length; i++) { // Rows
            for (int j = 0; j < board[i].length; j++) { // Columns
                System.out.print(board[i][j] + " ");
            }
            System.out.println();
        }
    }
}
```
**Output**:  
```
Tic-Tac-Toe Board:  
X O X  
O X O  
    X
```  

---

### **Writing a Program with User Input**  

**Example: A Classroom Seating Chart**  
Students enter their names into a seating chart.  
```java
import java.util.Scanner;

public class SeatingChart {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        // Create a 3x3 seating chart
        String[][] chart = new String[3][3];

        // Fill the chart with user input
        for (int i = 0; i < 3; i++) {
            for (int j = 0; j < 3; j++) {
                System.out.print("Enter name for seat (" + i + ", " + j + "): ");
                chart[i][j] = scanner.nextLine();
            }
        }

        // Print the seating chart
        System.out.println("\nSeating Chart:");
        for (int i = 0; i < chart.length; i++) {
            for (int j = 0; j < chart[i].length; j++) {
                System.out.print(chart[i][j] + "\t");
            }
            System.out.println();
        }

        scanner.close();
    }
}
```

**Sample Input**:  
```
Enter name for seat (0, 0): Alice  
Enter name for seat (0, 1): Bob  
Enter name for seat (0, 2): Charlie  
...
```  

**Sample Output**:  
```
Seating Chart:  
Alice   Bob     Charlie  
David   Eva     Frank  
Grace   Henry   Ivy
```

---

### **Exercise**  

#### Problem 1: **Multiplication Table**  
Create a program to display a multiplication table using a 2D array.  

**Hint**: Use a nested `for` loop to fill and print the table.  

#### Problem 2: **Leaderboard Tracker**  
Track scores of players (rows) across multiple games (columns).  

**Example**:  
Input scores:  
```
Player 1: 10, 20, 30  
Player 2: 15, 25, 35  
```
Output leaderboard:  
```
Player 1 Total: 60  
Player 2 Total: 75
```

---

### **Key Takeaways**  
- A 2D array is like a grid or table, with rows and columns.  
- Use `array[row][column]` to access or modify elements.  
- Nested loops are useful for working with 2D arrays.  
- Fun use cases: game boards, seating charts, multiplication tables, and leaderboards.  
