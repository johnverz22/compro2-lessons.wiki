## Overview
This explains how to persist student data using a **service class** that handles reading and writing operations. Instead of storing data in memory, we'll use a **CSV file** to save and retrieve student records.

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
The `StudentService` class handles reading and writing student data to a **CSV file**.

```java
import org.springframework.stereotype.Service;
import java.io.*;
import java.util.ArrayList;
import java.util.List;

@Service
public class StudentService {
    private static final String FILE_NAME = "students.csv";
    private List<Student> students = new ArrayList<>();

    public StudentService() {
        loadStudents();
    }

    public List<Student> getAllStudents() {
        return students;
    }

    public void addStudent(Student student) {
        students.add(student);
        saveStudents();
    }

    public void deleteStudent(int id) {
        students.removeIf(student -> student.getId() == id);
        saveStudents();
    }

    private void saveStudents() {
        try (BufferedWriter writer = new BufferedWriter(new FileWriter(FILE_NAME))) {
            for (Student student : students) {
                writer.write(student.getId() + "," + student.getFirstName() + "," + student.getLastName());
                writer.newLine();
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
    }

    private void loadStudents() {
        File file = new File(FILE_NAME);
        if (!file.exists()) return;
        
        try (BufferedReader reader = new BufferedReader(new FileReader(FILE_NAME))) {
            String line;
            while ((line = reader.readLine()) != null) {
                String[] data = line.split(",");
                students.add(new Student(Integer.parseInt(data[0]), data[1], data[2]));
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

---

## 3. Updating `HomeController` to Use `StudentService`
Modify the controller to use `StudentService` instead of managing an in-memory list.

```java
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.*;

@Controller
public class HomeController {
    private final StudentService studentService;

    public HomeController(StudentService studentService) {
        this.studentService = studentService;
    }

    @GetMapping("/")
    public String index(Model model) {
        model.addAttribute("students", studentService.getAllStudents());
        return "index";
    }

    @GetMapping("/add")
    public String addStudentForm() {
        return "new";
    }

    @PostMapping("/save")
    public String saveStudent(@RequestParam String firstName, @RequestParam String lastName) {
        int newId = studentService.getAllStudents().size() + 1;
        studentService.addStudent(new Student(newId, firstName, lastName));
        return "redirect:/";
    }

    @GetMapping("/delete")
    public String deleteStudent(@RequestParam int id) {
        studentService.deleteStudent(id);
        return "redirect:/";
    }
}
```

---

## 4. Running the Application
- Start the Spring Boot application.
- The `students.csv` file is created automatically.
- Adding a student updates the CSV file.
- Deleting a student removes the record from the file.

---

## **Summary**
- **`StudentService`** manages data persistence using a CSV file.
- **Data is stored between application restarts.**
- **Read/Write operations** allow storing and retrieving student records.
- **Controller interacts with the service** instead of managing data directly.

This guide sets up basic file-based persistence. You can later switch to a **database** like MySQL or PostgreSQL for better scalability!
