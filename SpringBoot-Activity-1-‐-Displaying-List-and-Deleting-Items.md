## Using your personal development machine, follow the following steps:

## 1. Setup a Spring Boot Project
- Create a new Spring Boot project using Spring Initializr (https://start.spring.io/).
- Select **Spring Web** and **Thymeleaf** dependencies.
- Generate and download the project, then open it in your IDE (IntelliJ IDEA, VS Code, or Eclipse).

---

## 2. Create the Coffee Class
Create a new Java class `Coffee.java` inside the default package.

```java
import java.util.List;

public class Coffee {
    private int id;
    private String name;
    private String type;
    private String size;
    private double price;
    private String roastLevel;
    private String origin;
    private boolean isDecaf;
    private int stock;
    private List<String> flavorNotes;
    private String brewMethod;

    public Coffee(int id, String name, String type, String size, double price, String roastLevel, String origin, boolean isDecaf, int stock, List<String> flavorNotes, String brewMethod) {
        this.id = id;
        this.name = name;
        this.type = type;
        this.size = size;
        this.price = price;
        this.roastLevel = roastLevel;
        this.origin = origin;
        this.isDecaf = isDecaf;
        this.stock = stock;
        this.flavorNotes = flavorNotes;
        this.brewMethod = brewMethod;
    }

    public int getId() { return id; }
    public String getName() { return name; }
    public String getType() { return type; }
    public String getSize() { return size; }
    public double getPrice() { return price; }
    public String getRoastLevel() { return roastLevel; }
    public String getOrigin() { return origin; }
    public boolean isDecaf() { return isDecaf; }
    public int getStock() { return stock; }
    public List<String> getFlavorNotes() { return flavorNotes; }
    public String getBrewMethod() { return brewMethod; }
}
```

---

## 3. Create the Controller Class
Create a new class `HomeController.java` inside the default package.

```java
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestParam;

import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

@Controller
public class HomeController {
    private List<Coffee> coffeeList = new ArrayList<>();

    public HomeController() {
        coffeeList.add(new Coffee(1, "Espresso", "Arabica", "Small", 3.50, "Dark", "Ethiopia", false, 10, Arrays.asList("Chocolate", "Nutty"), "Espresso"));
        coffeeList.add(new Coffee(2, "Latte", "Arabica", "Medium", 4.50, "Medium", "Brazil", false, 8, Arrays.asList("Creamy", "Sweet"), "Drip"));
        coffeeList.add(new Coffee(3, "Cappuccino", "Robusta", "Large", 5.00, "Medium", "Colombia", false, 12, Arrays.asList("Fruity", "Bold"), "French Press"));
        coffeeList.add(new Coffee(4, "Mocha", "Arabica", "Medium", 4.75, "Dark", "Guatemala", false, 6, Arrays.asList("Chocolate", "Smooth"), "Espresso"));
        coffeeList.add(new Coffee(5, "Americano", "Robusta", "Large", 3.25, "Light", "Kenya", false, 15, Arrays.asList("Citrus", "Balanced"), "Drip"));
    }

    @GetMapping("/")
    public String getCoffees(Model model) {
        model.addAttribute("coffees", coffeeList);
        return "index";
    }

    @GetMapping("/delete")
    public String deleteCoffee(@RequestParam int id) {
        coffeeList.removeIf(coffee -> coffee.getId() == id);
        return "redirect:/";
    }
}
```

---

## 4. Create the Thymeleaf View
Inside `src/main/resources/templates/`, create a file named `index.html`.

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <title>Coffee List</title>
</head>
<body>
    <h1>Available Coffees</h1>
    <ul>
        <li th:each="coffee : ${coffees}">
            <span th:text="${coffee.name}"></span>
            <a th:href="@{/delete(id=${coffee.id})}">Delete</a>
        </li>
    </ul>
</body>
</html>
```

---

## 5. Run the Application
- Click the **Run** button in your IDE.
- In IntelliJ IDEA Community, use the shortcut **Shift + F10**.
- Open a browser and go to `http://localhost:8080/`.
- You will see a list of coffee names with delete links.
- Clicking **Delete** removes the coffee item and refreshes the page.

---
## 6. Push to GitHub
- In your current COMPRO2 GitHub repo, create another branch called `springboot-list-view/delete`.
- Push the current project to the newly created branch

---
### Explanation
- The `Coffee` class defines the attributes of a coffee item.
- The `HomeController` class initializes an `ArrayList` with five coffee objects.
- The `/` route displays all coffee names in an unordered list (`ul`).
- The `/delete` route removes a coffee object by its ID and redirects to `/`.
- Thymeleaf (`index.html`) loops through `coffees` and displays each name with a delete link.


