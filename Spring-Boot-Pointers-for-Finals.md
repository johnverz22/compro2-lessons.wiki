#### **User Authentication**

* Login and logout logic
* Use `HttpSession` for session management
* Use `BCrypt` for password encryption

---

#### **Form Validation**

* Use validation annotations:

  * `@NotBlank`, `@Email`, `@Size`
* Use `@Valid` to trigger validation
* Handle errors with `BindingResult`
* Show validation messages per class property
* Use `@ModelAttribute` to bind form data to an object

---

#### **File Upload**

* Use `UUID.randomUUID()` for generating unique filenames
* Configure file exposure via `application.properties`

---

#### **Key Spring Boot Annotations**

* `@Autowired` – for dependency injection
* `@Service` – marks service layer classes
* `@Bean` – defines a bean method for manual instantiation

---

#### **Controller Syntax & Annotations**

* Inject dependencies as method parameters
* Use `@RequestMapping` as a general-purpose route annotation
* Compare:

  * `@RequestParam` – for query/form parameters
  * `@PathVariable` – for URL path variables

---

#### **Reusable Components (Thymeleaf)**

* Define a **main layout** or master template
* Use `th:fragment` to define reusable components
* Use `th:replace` to insert:

  * Components directly
  * Named slots (e.g., `th:replace="${slotName}"`)
* Use `th:fragment` functions with parameters to pass values or blocks

---

#### **JavaScript in Thymeleaf**

* Link JavaScript files using:

  ```html
  <script th:src="@{/js/app.js}"></script>
  ```
* Add inline JavaScript if needed:

  ```html
  <script th:inline="javascript">
    let userName = [[${user.name}]];
  </script>
  ```
