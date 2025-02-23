Thymeleaf is a **server-side Java template engine** used with Spring Boot to render dynamic HTML pages.

---

## **1️⃣ Setup Thymeleaf in Spring Boot**
### **✅ Add Thymeleaf Dependency (If Not Already Added)**
**Maven:**
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-thymeleaf</artifactId>
</dependency>
```
**Gradle:**
```gradle
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-thymeleaf'
}
```

---

## **2️⃣ Thymeleaf Basics**
### **✅ Define a Thymeleaf Template**
Save HTML templates in `src/main/resources/templates/`.  
Example: `home.html`
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Thymeleaf Example</title>
</head>
<body>
    <h1 th:text="${title}">Default Title</h1>
    <p th:text="${message}">Default Message</p>
</body>
</html>
```

---

## **3️⃣ Passing Data from Spring Controller**
### **✅ Example Controller**
```java
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;

@Controller
public class HomeController {

    @GetMapping("/")
    public String home(Model model) {
        model.addAttribute("title", "Welcome to Thymeleaf!");
        model.addAttribute("message", "This is a dynamic message.");
        return "home"; // Refers to home.html in src/main/resources/templates
    }
}
```

---

## **4️⃣ Thymeleaf Expressions**
Thymeleaf uses **`${}`** and **`th:*`** attributes to display dynamic content.

| Feature | Syntax | Example |
|---------|--------|---------|
| **Text Output** | `th:text` | `<p th:text="${message}"></p>` |
| **Inline Text** | `[[ ]]` | `<p>[[${message}]]</p>` |
| **HTML Content** | `th:utext` | `<div th:utext="${htmlContent}"></div>` |
| **Attribute Replacement** | `th:href` | `<a th:href="@{/page}">Click</a>` |
| **Boolean Condition** | `th:if / th:unless` | `<p th:if="${condition}">Visible</p>` |
| **Loops** | `th:each` | `<li th:each="item : ${list}">[[${item}]]</li>` |
| **Switch-Case** | `th:switch / th:case` | `<div th:switch="${role}"><p th:case="admin">Admin</p></div>` |

---

## **5️⃣ Looping Over Lists**
```java
@GetMapping("/students")
public String students(Model model) {
    List<String> studentNames = List.of("John", "Jane", "Mike");
    model.addAttribute("students", studentNames);
    return "students";
}
```
### **✅ Thymeleaf Template (`students.html`)**
```html
<ul>
    <li th:each="name : ${students}" th:text="${name}"></li>
</ul>
```

---

## **6️⃣ Conditional Rendering**
### **✅ If/Else Conditions**
```html
<p th:if="${age >= 18}">Adult</p>
<p th:unless="${age >= 18}">Minor</p>
```

### **✅ Switch Statement**
```html
<div th:switch="${role}">
    <p th:case="admin">Admin User</p>
    <p th:case="user">Regular User</p>
    <p th:case="*">Unknown Role</p>
</div>
```

---

## **7️⃣ Using Links (`th:href`)**
### **✅ Static Links**
```html
<a th:href="@{/home}">Home</a>
```

### **✅ Dynamic Links**
```html
<a th:href="@{/student/{id}(id=${student.id})}">View Student</a>
```

---

## **8️⃣ Form Handling (`th:form`)**
### **✅ Form Example**
```java
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.*;

@Controller
public class FormController {

    @GetMapping("/form")
    public String showForm(Model model) {
        model.addAttribute("student", new Student());
        return "form";
    }

    @PostMapping("/submit")
    public String submitForm(@ModelAttribute Student student, Model model) {
        model.addAttribute("student", student);
        return "result";
    }
}
```

### **✅ Thymeleaf Form (`form.html`)**
```html
<form th:action="@{/submit}" th:object="${student}" method="post">
    <input type="text" th:field="*{firstName}" placeholder="First Name" />
    <input type="text" th:field="*{lastName}" placeholder="Last Name" />
    <button type="submit">Submit</button>
</form>
```

---

## **9️⃣ Fragment Reuse (`th:insert` and `th:replace`)**
You can **reuse components** like headers and footers.

### **✅ Create a Fragment (`header.html`)**
```html
<div th:fragment="header">
    <h1>My Website</h1>
</div>
```

### **✅ Include in Another Page**
```html
<div th:insert="~{header :: header}"></div>
```

---

## **🔟 Working with CSS and JavaScript**
### **✅ Linking CSS (`th:href`)**
```html
<link rel="stylesheet" th:href="@{/css/style.css}" />
```

### **✅ Linking JavaScript (`th:src`)**
```html
<script th:src="@{/js/script.js}"></script>
```

---

## **📝 Summary**
✔ Use **`${}`** to access model attributes.  
✔ Use **`th:*`** for dynamic content.  
✔ Use **`th:each`** for looping.  
✔ Use **`th:if/th:unless`** for conditions.  
✔ Use **`th:href`** for dynamic links.  
✔ Use **`th:form`** for form handling.  
✔ Use **`th:insert/th:replace`** for reusable components.  