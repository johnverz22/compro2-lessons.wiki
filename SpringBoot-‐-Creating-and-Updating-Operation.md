## Overview
This explains how to implement **Create** and **Update** operations for a `Student` object in a Spring Boot application using Thymeleaf for the frontend.

---

## 1. Setting Up the `Student` Model
The `Student` class represents the data model.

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

## 2. Implementing `HomeController`
The controller manages student data and routes.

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

### **Create New Student**
#### Route to Display the Form
```java
    @GetMapping("/add")
    public String addStudentForm() {
        return "new";
    }
```

#### Route to Handle Form Submission
```java
    @PostMapping("/save")
    public String saveStudent(@RequestParam String firstName, @RequestParam String lastName) {
        int newId = students.get(students.size() - 1).getId() + 1;
        students.add(new Student(newId, firstName, lastName));
        return "redirect:/";
    }
```

### **Update Existing Student**
#### Route to Display the Edit Form
```java
    @GetMapping("/edit")
    public String editStudent(@RequestParam int id, Model model) {
        for (Student student : students) {
            if (student.getId() == id) {
                model.addAttribute("student", student);
                return "edit";
            }
        }
        return "redirect:/";
    }
```

#### Route to Handle Update Submission
```java
    @PostMapping("/update")
    public String updateStudent(@RequestParam int id, @RequestParam String firstName, @RequestParam String lastName) {
        for (Student student : students) {
            if (student.getId() == id) {
                student.setFirstName(firstName);
                student.setLastName(lastName);
                break;
            }
        }
        return "redirect:/";
    }
```

---

## 3. Creating the Frontend Views

### **New Student Form (`new.html`)**
```html
<form action="/save" method="post">
    <label>First Name: <input type="text" name="firstName" required></label><br>
    <label>Last Name: <input type="text" name="lastName" required></label><br>
    <button type="submit">Add Student</button>
</form>
<a href="/">Back to List</a>
```

### **Edit Student Form (`edit.html`)**
```html
<form action="/update" method="post">
    <input type="hidden" name="id" th:value="${student.id}">
    <label>First Name: <input type="text" name="firstName" th:value="${student.firstName}" required></label><br>
    <label>Last Name: <input type="text" name="lastName" th:value="${student.lastName}" required></label><br>
    <button type="submit">Update Student</button>
</form>
<a href="/">Back to List</a>
```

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
            <a th:href="@{/edit(id=${student.id})}">Edit</a>
        </td>
    </tr>
</table>
<a href="/add">Add New Student</a>
```

---

## 4. Running the Application
- Start the Spring Boot application in your IDE.
- Open a browser and go to `http://localhost:8080/`.
- Click **Add New Student** to add a student.
- Click **Edit** to modify a student.

---

## **Summary**
- **Create**: `/add` (GET) shows the form, `/save` (POST) saves new students.
- **Update**: `/edit` (GET) shows edit form, `/update` (POST) updates the student.
