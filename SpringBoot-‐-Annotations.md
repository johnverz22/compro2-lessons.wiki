## 🏷️ What is an Annotation?

- An annotation is a **special marker** in Java that provides **metadata** to the compiler or runtime.
- In Spring Boot, annotations tell Spring **how to manage your code**—what to create, connect, or run.

Example:
```java
@Service
public class MyService {
    // this class is treated as a service bean by Spring
}
```

---

## 🔍 Key Terms You Should Know

### ☕ Bean

- A **bean** is any object managed by the Spring container.
- Spring automatically creates and connects these objects for you.
- Think of beans as **building blocks** of your app.

---

### 🧩 Component

- A **component** is a class marked with `@Component`, making it a bean.
- Spring scans and creates it automatically during startup.

---

### 🧠 Business Logic

- The part of your code that **solves real problems**.
- For example: calculating totals, checking user roles, processing orders.

---

### 🌐 Request

- When a user or client sends a **message to your server**, that’s a request.
- Requests can be GET (read), POST (create), PUT (update), or DELETE.

---

### 🎮 Controller

- A controller is a class that **receives requests** and returns responses.
- It decides **what to do when someone visits a URL** in your app.

---

## 📘 Spring Boot Annotations

### 🏁 `@SpringBootApplication`

- Marks the **main class** of your Spring Boot app.
- It combines:
  - `@Configuration`: lets you define beans
  - `@EnableAutoConfiguration`: Spring sets things up for you
  - `@ComponentScan`: finds other classes to auto-wire

```java
@SpringBootApplication
public class MyApp {
    public static void main(String[] args) {
        SpringApplication.run(MyApp.class, args);
    }
}
```

---

### 🧩 `@Component`

- Turns a class into a Spring-managed **bean**.
- You can inject it into other classes using `@Autowired`.

```java
@Component
public class UtilityService {
    public void log(String msg) {
        System.out.println(msg);
    }
}
```

---

### 🧠 `@Service`

- Special type of component.
- Use this for your **business logic** classes.

```java
@Service
public class UserService {
    public String getUser() {
        return "John";
    }
}
```

---

### 🌐 `@Controller`

- Defines a **web controller**.
- Handles HTTP requests and returns **views** (HTML pages).

```java
@Controller
public class PageController {
    @RequestMapping("/")
    public String home() {
        return "index"; // loads index.html
    }
}
```

Use `@RestController` if returning JSON instead of HTML.

---

### 🔗 `@RequestMapping`

- Maps **HTTP routes** to methods.

```java
@Controller
@RequestMapping("/users")
public class UserController {
    
    @RequestMapping("/list")
    public String listUsers() {
        return "userList"; // loads userList.html
    }
}
```

---

### 🚀 `@Autowired`

- Automatically injects **beans** into your class.

```java
@Service
public class OrderService {

    @Autowired
    private UserService userService;

    public void createOrder() {
        String user = userService.getUser();
    }
}
```

---

### 🎯 `@Qualifier("beanName")`

- Use when there are **multiple beans of the same type**.

```java
@Autowired
@Qualifier("emailSender")
private MessageSender sender;
```

---

### 🔑 `@Value("${property.key}")`

- Injects values from `application.properties`.

```java
@Value("${app.name}")
private String appName;
```

In `application.properties`:

```properties
app.name=MySpringApp
```

---

### 🧪 `@Bean`

- Registers a **custom object** into the Spring container.

```java
@Configuration
public class AppConfig {

    @Bean
    public RestTemplate restTemplate() {
        return new RestTemplate();
    }
}
```

---

### 📬 Request Mapping Shortcuts

Use these in `@RestController` to handle HTTP methods:

| Annotation     | Purpose              |
|----------------|----------------------|
| `@GetMapping`  | For GET requests     |
| `@PostMapping` | For POST requests    |
| `@PutMapping`  | For PUT requests     |
| `@DeleteMapping`| For DELETE requests |

```java
@RestController
@RequestMapping("/users")
public class UserController {

    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {
        // fetch user
    }

    @PostMapping
    public User createUser(@RequestBody User user) {
        // save user
    }
}
```

---

### 🧭 `@PathVariable`

- Grabs values from the **URL path**.

```java
@GetMapping("/users/{id}")
public String getUser(@PathVariable Long id) {
    return "User ID: " + id;
}
```

---

### ❓ `@RequestParam`

- Grabs **query parameters** from the URL.

```java
@GetMapping("/search")
public String search(@RequestParam String keyword) {
    return "Searching for: " + keyword;
}
```

URL example: `/search?keyword=springboot`

---

### 🧪 Summary: Putting It All Together

You define **components** (`@Service`, `@Component`, `@Controller`) to structure your app.

Spring Boot auto-wires them using `@Autowired`.

You use **mapping annotations** (`@GetMapping`, `@RequestMapping`) to connect requests to controller methods.

You inject configs with `@Value`, and define custom beans with `@Bean`.
