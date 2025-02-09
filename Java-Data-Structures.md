## Introduction
Data structures help organize and store data efficiently. In Java, different structures allow for flexible and optimized data handling.

### Why Learn Data Structures?
- Improve coding efficiency
- Solve problems faster
- Write optimized and scalable code

## 1. Arrays
![Arrays](https://media.geeksforgeeks.org/wp-content/uploads/Arrays1.png)
### Definition:
An array is a fixed-size collection of elements of the same data type.

### Use Cases:
- Storing a fixed number of elements
- Implementing matrices and tables
- Searching and sorting algorithms

### Methods:
- `length` - Returns the size of the array

### Example:
```java
int[] numbers = {10, 20, 30, 40};
System.out.println(numbers[0]); // Outputs 10
```
### Practice:
- Create an array of 5 integers and print each value.
- Modify the second element and print the updated array.

## 2. ArrayList
### Definition:
A resizable array that allows dynamic data storage.

### Use Cases:
- Storing dynamic collections of data
- Implementing lists and queues
- Frequently changing datasets

### Methods:
- `add(element)` - Adds an element
- `get(index)` - Retrieves an element
- `remove(index)` - Removes an element
- `size()` - Returns the number of elements

### Example:
```java
import java.util.ArrayList;
ArrayList<String> names = new ArrayList<>();
names.add("Alice");
names.add("Bob");
System.out.println(names.get(1)); // Outputs Bob
```
### Practice:
- Add three names to an `ArrayList` and print them.
- Remove an element and print the remaining list.

## 3. LinkedList
![LinkedList](https://media.geeksforgeeks.org/wp-content/uploads/20240809123741/Insertion-at-the-End-in-Doubly-Linked-List-copy.webp)
### Definition:
A data structure where elements (nodes) are linked using pointers.

### Use Cases:
- Implementing stacks and queues
- Handling large, dynamic datasets
- Optimizing insertions and deletions

### Methods:
- `add(element)` - Adds an element
- `remove(index)` - Removes an element
- `get(index)` - Retrieves an element
- `size()` - Returns the number of elements

### Example:
```java
import java.util.LinkedList;
LinkedList<Integer> list = new LinkedList<>();
list.add(5);
list.add(10);
System.out.println(list.get(0)); // Outputs 5
```
### Practice:
- Add three numbers to a `LinkedList` and iterate through them.
- Remove the first element and print the updated list.

## 4. HashMap
![Hashmap](https://javatutorial.net/wp-content/uploads/2017/09/java-initialize-hashmap.png)
### Definition:
A key-value pair data structure for fast lookups.

### Use Cases:
- Storing configurations
- Caching data
- Implementing dictionaries

### Methods:
- `put(key, value)` - Adds a key-value pair
- `get(key)` - Retrieves a value
- `remove(key)` - Removes a key-value pair
- `containsKey(key)` - Checks if a key exists

### Example:
```java
import java.util.HashMap;
HashMap<String, Integer> map = new HashMap<>();
map.put("Alice", 25);
map.put("Bob", 30);
System.out.println(map.get("Alice")); // Outputs 25
```
### Practice:
- Create a `HashMap` storing three people's ages and print one.
- Remove an entry and check if the key still exists.

## 5. Stack
![StackVsQueue](https://i0.wp.com/www.dineshonjava.com/wp-content/uploads/2017/01/stack-queue.png?w=728&ssl=1)
### Definition:
A last-in, first-out (LIFO) structure used for managing data in a reversed order.

### Use Cases:
- Undo/redo operations
- Expression evaluation
- Depth-first search algorithms

### Methods:
- `push(element)` - Adds an element
- `pop()` - Removes and returns the top element
- `peek()` - Returns the top element without removing it
- `isEmpty()` - Checks if the stack is empty

### Example:
```java
import java.util.Stack;
Stack<Integer> stack = new Stack<>();
stack.push(1);
stack.push(2);
System.out.println(stack.pop()); // Outputs 2
```
### Practice:
- Push three numbers onto a `Stack` and pop one.
- Check the top element without removing it.

## 6. Queue
### Definition:
A first-in, first-out (FIFO) structure used for handling elements in order.

### Use Cases:
- Task scheduling
- Managing requests in a web server
- Implementing breadth-first search algorithms

### Methods:
- `add(element)` - Adds an element
- `poll()` - Retrieves and removes the head element
- `peek()` - Retrieves the head element without removing it
- `isEmpty()` - Checks if the queue is empty

### Example:
```java
import java.util.LinkedList;
Queue<Integer> queue = new LinkedList<>();
queue.add(10);
queue.add(20);
System.out.println(queue.poll()); // Outputs 10
```
### Practice:
- Add three elements to a `Queue` and remove one.
- Print the first element without removing it.

## Final Practice Challenge
1. Create an `ArrayList` to store student names.
2. Use a `HashMap` to store students' test scores.
3. Use a `Stack` to track the last five actions in an application.
4. Use a `Queue` to simulate a ticketing system.
