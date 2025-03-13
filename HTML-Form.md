## What is an HTML Form?
An HTML form allows users to enter data, which can be sent to a server for processing. Forms are commonly used for login pages, search bars, and data collection.

## Basic Form Structure in Thymeleaf
```html
<form th:action="@{/submit}" method="post">
    <!-- Form fields go here -->
</form>
```
- `th:action`: Maps the form submission to a Spring Boot endpoint.
- `method`: Defines how data is sent (GET or POST).

## Common Form Fields and Attributes (Thymeleaf)

### 1. Text Input
```html
<label for="name">Name:</label>
<input type="text" id="name" name="name" placeholder="Enter your name" required>
```
- `type="text"`: Accepts single-line text input.
- `placeholder`: Displays hint text inside the field.
- `required`: Ensures the field must be filled before submission.

### 2. Password Input
```html
<label for="password">Password:</label>
<input type="password" id="password" name="password" required>
```
- `type="password"`: Hides entered text.

### 3. Email Input
```html
<label for="email">Email:</label>
<input type="email" id="email" name="email" required>
```
- `type="email"`: Ensures valid email format.

### 4. Number Input
```html
<label for="age">Age:</label>
<input type="number" id="age" name="age" min="1" max="100">
```
- `min` and `max`: Restrict the input range.

### 5. Radio Buttons
```html
<p>Gender:</p>
<input type="radio" id="male" name="gender" value="male">
<label for="male">Male</label>
<input type="radio" id="female" name="gender" value="female">
<label for="female">Female</label>
```
- `type="radio"`: Allows selecting one option.
- `name`: Groups radio buttons.

### 6. Checkboxes
```html
<p>Interests:</p>
<input type="checkbox" id="sports" name="interests" value="sports">
<label for="sports">Sports</label>
<input type="checkbox" id="music" name="interests" value="music">
<label for="music">Music</label>
```
- `type="checkbox"`: Allows multiple selections.

### 7. Dropdown (Select)
```html
<label for="country">Country:</label>
<select id="country" name="country">
    <option value="usa">USA</option>
    <option value="canada">Canada</option>
    <option value="uk">UK</option>
</select>
```
- `select`: Creates a dropdown list.
- `option`: Defines selectable items.

### 8. Textarea (Multi-line Text)
```html
<label for="message">Message:</label>
<textarea id="message" name="message" rows="4" cols="50"></textarea>
```
- `textarea`: Accepts multi-line input.
- `rows` and `cols`: Define size.

### 9. File Upload
```html
<label for="file">Upload File:</label>
<input type="file" id="file" name="file">
```
- `type="file"`: Allows file selection.

### 10. Date Picker
```html
<label for="dob">Date of Birth:</label>
<input type="date" id="dob" name="dob">
```
- `type="date"`: Opens a calendar picker.

### 11. Submit and Reset Buttons
```html
<input type="submit" value="Submit">
<input type="reset" value="Reset">
```
- `type="submit"`: Sends form data.
- `type="reset"`: Clears inputs.

## Spring Boot Controller for Form Handling
```java
@Controller
public class FormController {

    @GetMapping("/form")
    public String showForm(Model model) {
        model.addAttribute("user", new User());
        return "form";
    }

    @PostMapping("/submit")
    public String submitForm(@ModelAttribute User user, Model model) {
        model.addAttribute("user", user);
        return "result";
    }
}
```
- `@GetMapping("/form")`: Loads the form page.
- `@PostMapping("/submit")`: Handles form submission.
- `@ModelAttribute User user`: Binds form data to the `User` object.

## Thymeleaf Form with Model Binding
```html
<form th:action="@{/submit}" th:object="${user}" method="post">
    <label for="name">Name:</label>
    <input type="text" id="name" th:field="*{name}" required>
    
    <label for="email">Email:</label>
    <input type="email" id="email" th:field="*{email}" required>
    
    <button type="submit">Submit</button>
</form>
```
- `th:object="${user}"`: Binds form to the `User` model.
- `th:field="*{name}"`: Maps input field to `name` in `User` class.

## Summary Table
| HTML Code | Field Name | Attributes |
|--------------------|------------|------------|
| `<input type="text" placeholder="Enter text">` | Text Input | `placeholder`, `required`, `name` |
| `<input type="password">` | Password Input | `required`, `name` |
| `<input type="email" placeholder="example@mail.com">` | Email Input | `required`, `name` |
| `<input type="number" min="1" max="100">` | Number Input | `min`, `max`, `name` |
| `<input type="radio"> Male <input type="radio"> Female` | Radio Button | `name`, `value` |
| `<input type="checkbox"> Option 1 <input type="checkbox"> Option 2` | Checkbox | `name`, `value` |
| `<select><option>Option 1</option><option>Option 2</option></select>` | Dropdown | `name` |
| `<textarea rows="3" cols="20">Sample text</textarea>` | Textarea | `rows`, `cols`, `name` |
| `<input type="file">` | File Upload | `name` |
| `<input type="date">` | Date Picker | `name` |
| `<input type="submit" value="Submit">` | Submit Button | `value` |
| `<input type="reset" value="Reset">` | Reset Button | `value` |


