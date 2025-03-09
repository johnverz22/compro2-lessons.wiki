## Overview
This explains how filter the list using search feature

---

## 1. Creating the `Student` Model
The `Student` class represents our data model.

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

## 2. Implementing `StudentService`
In the previous `StudentService` class ([as shown in this guide](https://github.com/johnverz22/compro2-lessons/wiki/SpringBoot-%E2%80%90-Persisting-Data)), add the following method to handle search feature.

```java
    public List<Student> searchStudents(String keyword) {
        if (keyword == null || keyword.isEmpty()) {
            return students;
        }
        return students.stream()
                .filter(s -> s.getFirstName().toLowerCase().contains(keyword.toLowerCase()) ||
                             s.getLastName().toLowerCase().contains(keyword.toLowerCase()))
                .collect(Collectors.toList());
    }
```

---

## 3. Updating `HomeController` to Use the search feature in the `StudentService`
Modify the `/` route in the controller to use `StudentService` search feature

```java
    @GetMapping("/")
    public String index(@RequestParam(required = false) String search, Model model) {
        model.addAttribute("students", studentService.searchStudents(search));
        model.addAttribute("search", search);
        return "index";
    }

```

---

## 4. Updating the Frontend (Thymeleaf View)
Modify `index.html` to include a **search bar**.

```html
<form action="/" method="get">
    <input type="text" name="search" placeholder="Search Students" th:value="${search}">
    <button type="submit">Search</button>
</form>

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
            <a th:href = "@{/delete(id=${student.id})}">Delete </a>
            <a th:href="@{/edit(id=${student.id})}">Edit</a>
        </td>
    </tr>
</table>
```

---

## 5. Running the Application
- Start the Spring Boot application.

