## **1. What Are Objects?**

### **Definition**
An **object** is an instance of a **class**. It represents a real-world entity with:
- **State**: Attributes or properties (stored in fields/variables).
- **Behavior**: Actions or methods that can operate on the state.

### **Example**
Think of a **Car** as an object:
- **State**: Color, model, speed.
- **Behavior**: Start, accelerate, brake, honk.
![YT covers-3](https://github.com/user-attachments/assets/e9d6dd9e-ad7b-405a-a785-37c5ff9c2233)

---

## **2. Classes and Objects**

### **What is a Class?**
A **class** is a blueprint or template for creating objects. It defines:
- Fields (variables) to store state.
- Methods to define behavior.

### **Example: Car Class**
```java
public class Car {
    // Fields (state)
    String color;
    String model;
    int speed;

    // Methods (behavior)
    void accelerate() {
        speed += 10;
    }

    void brake() {
        speed -= 10;
    }

    void honk() {
        System.out.println("Beep beep!");
    }
}
```

### **Creating an Object**
To create an object, use the `new` keyword:
```java
Car myCar = new Car();
```

---

## **3. Working with Objects**

### **Accessing Fields and Methods**
Use the dot (`.`) operator to access fields and methods of an object:
```java
myCar.color = "Red";
myCar.model = "Tesla Model 3";
myCar.speed = 0;

myCar.accelerate(); // Speed increases to 10
myCar.honk();       // Output: Beep beep!
```

### **Example: Full Program**
```java
public class Main {
    public static void main(String[] args) {
        // Create a Car object
        Car myCar = new Car();

        // Set fields
        myCar.color = "Red";
        myCar.model = "Tesla Model 3";
        myCar.speed = 0;

        // Use methods
        myCar.accelerate();
        myCar.honk();

        // Print state
        System.out.println("Car color: " + myCar.color);
        System.out.println("Car speed: " + myCar.speed);
    }
}
```

---

## **4. Constructors**

### **What is a Constructor?**
A **constructor** is a special method used to initialize objects. It has the same name as the class and no return type.

### **Example: Car Class with Constructor**
```java
public class Car {
    String color;
    String model;
    int speed;

    // Constructor
    public Car(String color, String model) {
        this.color = color;
        this.model = model;
        this.speed = 0;
    }

    void accelerate() {
        speed += 10;
    }

    void brake() {
        speed -= 10;
    }

    void honk() {
        System.out.println("Beep beep!");
    }
}
```

### **Using the Constructor**
```java
Car myCar = new Car("Blue", "Toyota Corolla");
```

---

## **5. Encapsulation**

### **What is Encapsulation?**
Encapsulation is the practice of hiding internal details and providing controlled access to an object's state.

### **How to Achieve Encapsulation**
1. Declare fields as `private`.
2. Provide public **getter** and **setter** methods.

### **Example: Encapsulated Car Class**
```java
public class Car {
    // Private fields
    private String color;
    private String model;
    private int speed;

    // Constructor
    public Car(String color, String model) {
        this.color = color;
        this.model = model;
        this.speed = 0;
    }

    // Getter for color
    public String getColor() {
        return color;
    }

    // Setter for color
    public void setColor(String color) {
        this.color = color;
    }

    // Getter for speed
    public int getSpeed() {
        return speed;
    }

    // Methods
    public void accelerate() {
        speed += 10;
    }

    public void brake() {
        speed -= 10;
    }

    public void honk() {
        System.out.println("Beep beep!");
    }
}
```

### **Using Encapsulated Fields**
```java
Car myCar = new Car("Green", "Honda Civic");
System.out.println("Car color: " + myCar.getColor());
myCar.setColor("Yellow");
myCar.accelerate();
System.out.println("Car speed: " + myCar.getSpeed());
```

---

## **6. Object Lifecycle**

### **Creating Objects**
- Objects are created using the `new` keyword.
- Example: `Car myCar = new Car();`

### **Using Objects**
- Access fields and methods using the dot (`.`) operator.
- Example: `myCar.accelerate();`

### **Destroying Objects**
- Java automatically destroys objects using **garbage collection** when they are no longer in use.

---

## **7. Common Pitfalls and Tips**

### **Pitfalls**
1. **NullPointerException:**
   - Occurs when you try to access a method or field of a `null` object.
   - Always initialize objects before using them.
2. **Forgetting Encapsulation:**
   - Avoid exposing fields directly; use getters and setters.

### **Tips**
- Use meaningful names for classes, fields, and methods.
- Follow the **Single Responsibility Principle**: A class should have only one reason to change.
- Use constructors to ensure objects are properly initialized.

---

## **8. Hands-On Exercise**

### **Task**
1. Create a `BankAccount` class with the following:
   - Fields: `accountNumber`, `balance`.
   - Methods: `deposit()`, `withdraw()`, `getBalance()`.
2. Create an object of the `BankAccount` class and test its methods.

### **Solution**
```java
public class BankAccount {
    private String accountNumber;
    private double balance;

    // Constructor
    public BankAccount(String accountNumber) {
        this.accountNumber = accountNumber;
        this.balance = 0.0;
    }

    // Deposit method
    public void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
        }
    }

    // Withdraw method
    public void withdraw(double amount) {
        if (amount > 0 && amount <= balance) {
            balance -= amount;
        }
    }

    // Getter for balance
    public double getBalance() {
        return balance;
    }
}

// Main class
public class Main {
    public static void main(String[] args) {
        BankAccount account = new BankAccount("123456789");
        account.deposit(1000);
        account.withdraw(500);
        System.out.println("Current balance: " + account.getBalance());
    }
}
```

---

## **9. References**

1. **Oracle Java Documentation:**
   - [Java Classes and Objects](https://docs.oracle.com/javase/tutorial/java/concepts/object.html)
   - [Java Constructors](https://docs.oracle.com/javase/tutorial/java/javaOO/constructors.html)
2. **Books:**
   - *Head First Java* by Kathy Sierra and Bert Bates.
   - *Effective Java* by Joshua Bloch.
3. **Online Tutorials:**
   - [W3Schools Java OOP](https://www.w3schools.com/java/java_oop.asp)
   - [GeeksforGeeks Java Classes and Objects](https://www.geeksforgeeks.org/classes-objects-java/)
