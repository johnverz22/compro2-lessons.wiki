## Spring Boot Overview

**Spring Boot** is an open-source Java-based framework used to create stand-alone, production-grade Spring-based applications with minimal configuration. It simplifies the development process by providing a set of conventions and defaults to reduce boilerplate code and configuration.

### Key Features

1. **Auto-Configuration**: Automatically configures your Spring application based on the dependencies you have added to the project.
2. **Standalone**: Creates standalone applications that can be run with a simple `java -jar` command.
3. **Embedded Servers**: Comes with embedded servers like Tomcat, Jetty, or Undertow, eliminating the need for deploying WAR files.
4. **Production-Ready**: Includes features like metrics, health checks, and externalized configuration to help you monitor and manage your application in production.
5. **Spring Initializr**: A web-based tool to bootstrap your Spring Boot projects quickly.

### Use Cases

1. **Microservices**: Ideal for building microservices due to its lightweight nature and ease of deployment.
2. **RESTful APIs**: Simplifies the creation of RESTful web services with minimal configuration.
3. **Web Applications**: Suitable for developing web applications with embedded servers.
4. **Batch Processing**: Can be used for batch processing and managing scheduled tasks.
5. **Prototyping**: Great for quickly prototyping new ideas and applications.

### Definition of Terms

- **Dependency Injection (DI)**: A design pattern used to implement IoC, allowing the creation of dependent objects outside of a class and providing those objects to a class in various ways.
- **Inversion of Control (IoC)**: A principle in software engineering where the control of objects or portions of a program is transferred to a container or framework.
- **POJO (Plain Old Java Object)**: A simple Java object not bound by any special restriction other than those forced by the Java Language Specification.
- **Bean**: An object that is instantiated, assembled, and managed by a Spring IoC container.
- **ApplicationContext**: The central interface to provide configuration for an application. It is used to configure and manage beans.
- **Spring Initializr**: A web-based tool to quickly generate a Spring Boot project structure with the necessary dependencies.
- **Actuator**: A set of tools for monitoring and managing Spring Boot applications, providing endpoints for health checks, metrics, and more.

Spring Boot streamlines the development process, making it easier to create robust and scalable applications with minimal effort.

---

## Spring Boot in Action with Thymeleaf

This guide will introduce you to building a simple Spring Boot application using Thymeleaf for the view layer. We will create a basic application that displays a list of students.

#### Prerequisites
- Basic knowledge of Java
- Maven installed
- An IDE (e.g., IntelliJ IDEA)

### Step 1: Setting Up the Project
![image](https://github.com/user-attachments/assets/a8605f59-17f5-4167-8250-8ab9b23c2ec7)
![image](https://github.com/user-attachments/assets/1e15b10a-293d-4998-9ead-e310d20b7b80)

1. **Create a new Spring Boot project**:
   - Use Spring Initializr (https://start.spring.io/) to generate a new project with the following dependencies:
     - Spring Web
     - Thymeleaf

2. **Import the project into your IDE**.

### Step 2: Project Structure

Your project structure should look like this:

```
src
├── main
│   ├── java
│   │   └── com
│   │       └── johnverz
│   │           ├── Main.java
│   │           └── Student.java
│   └── resources
│       ├── static
│       ├── templates
│       │   └── home.html
│       └── application.properties
└── test
```

### Step 3: Define the `Student` Class

Create a `Student` class in `src/main/java/com/johnverz/Student.java`:

```java
package com.johnverz;

import java.time.LocalDate;
import java.time.Period;
import java.time.format.DateTimeFormatter;

public class Student {
    private int id;
    private String firstName;
    private String lastName;
    private String middleName;
    private String suffix;
    private String gender;
    private LocalDate birthDay;
    private String address;

    public Student() {}

    public Student(int id, String firstName, String middleName, String lastName, String suffix, String gender, String birthDay, String address) {
        this.id = id;
        this.firstName = firstName;
        this.middleName = middleName;
        this.lastName = lastName;
        this.suffix = suffix;
        this.gender = gender;
        setBirthDate(birthDay);
        this.address = address;
    }

    public int getAge() {
        return Period.between(birthDay, LocalDate.now()).getYears();
    }

    public void setBirthDate(String bday) {
        DateTimeFormatter f = DateTimeFormatter.ofPattern("yyyy-MM-dd");
        birthDay = LocalDate.parse(bday, f);
    }

    // Getters and setters...
}
```

### Step 4: Create the Main Application Class

Create the main application class in `src/main/java/com/johnverz/Main.java`:

```java
package com.johnverz;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;

import java.util.ArrayList;

@SpringBootApplication
@Controller
public class Main {

    public static void main(String[] args) {
        SpringApplication.run(Main.class, args);
    }

    @GetMapping("/")
    public String home(Model model) {
        model.addAttribute("title", "Student List");
        ArrayList<Student> students = new ArrayList<>();
        students.add(new Student(1, "John", "Doe", "Smith", "Jr.", "M", "1990-01-01", "123 Main St."));
        students.add(new Student(2, "Jane", "Doe", "Smith", "Jr.", "F", "1990-01-01", "123 Main St."));
        students.add(new Student(3, "James", "Doe", "Smith", "Jr.", "M", "1990-01-01", "123 Main St."));
        students.add(new Student(4, "Jill", "Doe", "Smith", "Jr.", "F", "1990-01-01", "123 Main St."));
        model.addAttribute("students", students);
        return "home";
    }
}
```

### Step 5: Create the Thymeleaf Template

Create a Thymeleaf template in `src/main/resources/templates/home.html`:

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <meta charset="UTF-8">
    <title th:text="${title}">Student List</title>
</head>
<body>
    <h1 th:text="${title}">Student List</h1>
    <table border="1">
        <thead>
            <tr>
                <th>ID</th>
                <th>First Name</th>
                <th>Last Name</th>
                <th>Middle Name</th>
                <th>Suffix</th>
                <th>Gender</th>
                <th>Date of Birth</th>
                <th>Address</th>
                <th>Age</th>
            </tr>
        </thead>
        <tbody>
            <tr th:each="student : ${students}">
                <td th:text="${student.id}"></td>
                <td th:text="${student.firstName}"></td>
                <td th:text="${student.lastName}"></td>
                <td th:text="${student.middleName}"></td>
                <td th:text="${student.suffix}"></td>
                <td th:text="${student.gender}"></td>
                <td th:text="${student.birthDay}"></td>
                <td th:text="${student.address}"></td>
                <td th:text="${student.age}"></td>
            </tr>
        </tbody>
    </table>
</body>
</html>
```

### Step 6: Run the Application

Run the application from your IDE or using the command line:

```sh
mvn spring-boot:run
```

Open your browser and navigate to `http://localhost:8080/` to see the list of students.

### Conclusion

You have successfully created a simple Spring Boot application using Thymeleaf to display a list of students. This guide covered setting up the project, creating the necessary classes, and building a Thymeleaf template.