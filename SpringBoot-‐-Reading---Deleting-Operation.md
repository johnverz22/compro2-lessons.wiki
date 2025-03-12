## Overview
This guide explains how to **display** a list of students and implement the **delete** operation in a Spring Boot application using Thymeleaf.

---
## 1. Setup a Spring Boot Project
- Create a new Spring Boot project using Spring Initializr (https://start.spring.io/).
- Select Spring Web and Thymeleaf dependencies.
- Generate and download the project, then open it in your IDE (IntelliJ IDEA).

## 2. Setting Up the `Student` Model
The `Student` class represents the student entity.

```java
public class Student {
    private int id;
    private String firstName;
    private String lastName;

    public Student() {}

    public Student(int id, String firstName, String lastName) {
        this.id = id;
        this.firstName = firstName;
        this.lastName = lastName;
    }

    public int getId() { return id; }
    public void setId(int id) { this.id = id; }

    public String getFirstName() { return firstName; }
    public void setFirstName(String firstName) { this.firstName = firstName; }

    public String getLastName() { return lastName; }
    public void setLastName(String lastName) { this.lastName = lastName; }
}
```

---

## 3. Implementing `HomeController`
The controller handles student retrieval and deletion.

### **Initialize the Student List**
```java
@Controller
public class HomeController {
    private List<Student> students = new ArrayList<>();

    public HomeController() {
        students.add(new Student(1, "John", "Doe"));
        students.add(new Student(2, "Jane", "Smith"));
    }
```

### **Display Student List**
```java
    @GetMapping("/")
    public String index(Model model) {
        model.addAttribute("students", students);
        return "index";
    }
```

### **Delete a Student**
```java
    @GetMapping("/delete")
    public String deleteStudent(@RequestParam int id) {
        students.removeIf(student -> student.getId() == id);
        return "redirect:/";
    }
}
```

---

## 4. Creating the Frontend Views

### **Student List (`index.html`)**
```html
<table border="1">
    <tr>
        <th>ID</th>
        <th>First Name</th>
        <th>Last Name</th>
        <th>Actions</th>
    </tr>
    <tr th:each="student : ${students}">
        <td th:text="${student.id}"></td>
        <td th:text="${student.firstName}"></td>
        <td th:text="${student.lastName}"></td>
        <td>
            <a th:href="@{/delete(id=${student.id})}" onclick="return confirm('Are you sure?');">Delete</a>
        </td>
    </tr>
</table>
```

---

## 5. Running the Application
- Start the Spring Boot application in your IDE.
- Open a browser and go to `http://localhost:8080/`.
- View the list of students.
- Click **Delete** to remove a student from the list.

---

## **Summary**
- **Display**: `/` (GET) retrieves and shows the student list.
- **Delete**: `/delete?id=studentId` removes a student.
- Thymeleaf dynamically renders student data.
