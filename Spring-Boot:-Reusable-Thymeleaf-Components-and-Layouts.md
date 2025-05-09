# Beginner's Guide to Master Layouts and Reusable Components in Spring Boot with Thymeleaf

## Table of Contents
1. [[Introduction](https://github.com/johnverz22/compro2-lessons/wiki/Spring-Boot%3A-Reusable-Thymeleaf-Components-and-Layouts/_edit#introduction)](#introduction)
2. [[Creating a Master Layout](https://github.com/johnverz22/compro2-lessons/wiki/Spring-Boot%3A-Reusable-Thymeleaf-Components-and-Layouts/_edit#creating-a-master-layout)](#creating-a-master-layout)
3. [[Using the Master Layout](https://github.com/johnverz22/compro2-lessons/wiki/Spring-Boot%3A-Reusable-Thymeleaf-Components-and-Layouts/_edit#using-the-master-layout)](#using-the-master-layout)
4. [[Creating Reusable Components](https://github.com/johnverz22/compro2-lessons/wiki/Spring-Boot%3A-Reusable-Thymeleaf-Components-and-Layouts/_edit#creating-reusable-components)](#creating-reusable-components)
5. [[Passing Data to Layouts and Components](https://github.com/johnverz22/compro2-lessons/wiki/Spring-Boot%3A-Reusable-Thymeleaf-Components-and-Layouts/_edit#passing-data-to-layouts-and-components)](#passing-data-to-layouts-and-components)
6. [[Best Practices](https://github.com/johnverz22/compro2-lessons/wiki/Spring-Boot%3A-Reusable-Thymeleaf-Components-and-Layouts/_edit#best-practices)](#best-practices)
7. [[Troubleshooting](https://github.com/johnverz22/compro2-lessons/wiki/Spring-Boot%3A-Reusable-Thymeleaf-Components-and-Layouts/_edit#troubleshooting)](#troubleshooting)

## Introduction

Thymeleaf is a modern server-side Java template engine for web applications that works seamlessly with Spring Boot. This guide will help beginners understand how to implement master layouts and reusable components without relying on external dialects or complex configurations.

You'll learn:
- How to create a master layout that contains common elements across all pages
- How to create pages that use this master layout
- How to build reusable components
- How to pass data between your layouts and components

## Creating a Master Layout

A master layout is a template that contains common elements like headers, footers, and navigation menus that you want to appear on multiple pages.

### Step 1: Create the Basic Template Structure

Start by creating a folder structure like this in your `src/main/resources/templates` directory:

```
templates/
├── fragments/
│   ├── header.html
│   └── footer.html
├── layouts/
│   └── main-layout.html
└── pages/
    ├── home.html
    └── about.html
```

### Step 2: Create a Main Layout

Create `main-layout.html` in the `templates/layouts` directory:

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title th:text="${pageTitle} ?: 'Default Title'">Default Title</title>
    
    <!-- Common CSS -->
    <link rel="stylesheet" th:href="@{/css/main.css}">
    
    <!-- This is where page-specific CSS will be inserted -->
    <th:block th:replace="${pageCss} ?: ~{}"></th:block>
</head>
<body>
    <!-- Header with active navigation menu -->
    <div th:replace="fragments/header :: defaultHeader(${#httpServletRequest.requestURI})"></div>
    
    <!-- This is where page content will be inserted -->
    <div class="container">
        <div th:replace="${content} ?: ~{}">
            <!-- Default content if none provided -->
            <p>Page content goes here</p>
        </div>
    </div>
    
    <!-- Footer -->
    <div th:replace="fragments/footer :: footer"></div>
    
    <!-- Common JavaScript -->
    <script th:src="@{/js/main.js}"></script>
    
    <!-- This is where page-specific JavaScript will be inserted -->
    <th:block th:replace="${pageScript} ?: ~{}"></th:block>
</body>
</html>
```

### Step 3: Create Fragments for Common Elements with Dynamic Data

**header.html** in the `templates/fragments` directory:

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<body>
    <!-- 
    Header fragment that accepts:
    - navItems: Map of menu items with URL as key and name as value
    - activeUrl: Current active URL to highlight the active menu item
    -->
    <header th:fragment="header(navItems, activeUrl)">
        <nav class="navbar">
            <div class="navbar-brand">My Website</div>
            <ul class="navbar-nav">
                <!-- Dynamic menu items from the navItems map -->
                <li th:each="item : ${navItems}" 
                    th:class="${item.key == activeUrl ? 'nav-item active' : 'nav-item'}">
                    <a th:href="@{${item.key}}" th:text="${item.value}">Menu Item</a>
                </li>
                
                <!-- Fallback static menu if no items are provided -->
                <li th:if="${navItems == null || navItems.isEmpty()}" class="nav-item">
                    <a th:href="@{/}">Home</a>
                </li>
            </ul>
        </nav>
    </header>
    
    <!-- Simplified version that uses a default menu map -->
    <header th:fragment="defaultHeader(activeUrl)">
        <div th:replace="fragments/header :: header(${
            {
                '/' : 'Home',
                '/about' : 'About',
                '/contact' : 'Contact',
                '/products' : 'Products'
            }
        }, ${activeUrl})">
            <!-- This content will be replaced -->
        </div>
    </header>
</body>
</html>
```

**footer.html** in the `templates/fragments` directory:

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<body>
    <footer th:fragment="footer">
        <div class="footer-content">
            <p>&copy; 2025 My Website. All rights reserved.</p>
        </div>
    </footer>
</body>
</html>
```

## Using the Master Layout

Now let's create pages that use this master layout.

### Creating a Home Page

Create `home.html` in the `templates/pages` directory:

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <meta charset="UTF-8">
    <title>Home</title>
</head>
<body>
    <!-- This page will be inserted into the layout -->
    <div th:fragment="content">
        <h1>Welcome to Our Website</h1>
        <p>This is the home page content.</p>
    </div>
    
    <!-- Define CSS for this page -->
    <div th:fragment="pageCss">
        <link rel="stylesheet" th:href="@{/css/home.css}">
    </div>
    
    <!-- Define JavaScript for this page -->
    <div th:fragment="pageScript">
        <script th:src="@{/js/home.js}"></script>
    </div>
</body>
</html>
```

### Creating an About Page

Create `about.html` in the `templates/pages` directory:

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <meta charset="UTF-8">
    <title>About</title>
</head>
<body>
    <!-- This page will be inserted into the layout -->
    <div th:fragment="content">
        <h1>About Us</h1>
        <p>This is the about page content.</p>
    </div>
</body>
</html>
```

### Creating a Controller to Display the Pages

```java
@Controller
public class WebController {

    @GetMapping("/")
    public String home(Model model) {
        model.addAttribute("pageTitle", "Home - My Website");
        return "layouts/main-layout :: layout(~{::content}, ~{::pageCss}, ~{::pageScript})";
    }

    @GetMapping("/about")
    public String about(Model model) {
        model.addAttribute("pageTitle", "About - My Website");
        return "layouts/main-layout :: layout(~{::content}, ~{}, ~{})";
    }
}
```

### Understanding the Template Expression

Let's break down this important line:

```java
return "layouts/main-layout :: layout(~{::content}, ~{::pageCss}, ~{::pageScript})";
```

- `layouts/main-layout` - This is the path to the layout template.
- `::layout` - This would normally refer to a fragment named "layout" but we're using it differently here.
- `~{::content}` - This selects the "content" fragment from the current view (home.html or about.html).
- `~{::pageCss}` - This selects the "pageCss" fragment from the current view.
- `~{::pageScript}` - This selects the "pageScript" fragment from the current view.

For the about page, we only provide content and use `~{}` as empty placeholders for CSS and JavaScript.

### Updating the Main Layout for Fragment Processing

We need to modify our `main-layout.html` to process these fragments:

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title th:text="${pageTitle} ?: 'Default Title'">Default Title</title>
    
    <!-- Common CSS -->
    <link rel="stylesheet" th:href="@{/css/main.css}">
    
    <!-- Page-specific CSS -->
    <th:block th:replace="${pageCss} ?: ~{}"></th:block>
</head>
<body>
    <!-- Define the layout fragment that processes all parameters -->
    <th:block th:fragment="layout(content, pageCss, pageScript)">
        <!-- Header -->
        <div th:replace="fragments/header :: header"></div>
        
        <!-- Main content -->
        <div class="container">
            <div th:replace="${content}">
                <!-- Default content if none provided -->
                <p>Page content goes here</p>
            </div>
        </div>
        
        <!-- Footer -->
        <div th:replace="fragments/footer :: footer"></div>
        
        <!-- Common JavaScript -->
        <script th:src="@{/js/main.js}"></script>
        
        <!-- Page-specific JavaScript -->
        <th:block th:replace="${pageScript} ?: ~{}"></th:block>
    </th:block>
</body>
</html>
```

## Creating Reusable Components

Reusable components are small pieces of HTML that you can include in multiple pages.

### Step 1: Create a Component

Create a folder called `components` in your `templates` directory and add a file called `alert.html`:

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<body>
    <!-- Simple alert component -->
    <div th:fragment="info(message)" class="alert alert-info" role="alert">
        <p th:text="${message}">Default message</p>
    </div>
    
    <!-- Alert component with title and message -->
    <div th:fragment="with-title(title, message)" class="alert alert-info" role="alert">
        <h4 th:text="${title}">Default title</h4>
        <p th:text="${message}">Default message</p>
    </div>
    
    <!-- Alert component with custom CSS class -->
    <div th:fragment="custom(message, cssClass)" th:class="${'alert ' + cssClass}" role="alert">
        <p th:text="${message}">Default message</p>
    </div>
</body>
</html>
```

### Step 2: Use the Component in Your Pages

Update your `home.html` to use the alert component:

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <meta charset="UTF-8">
    <title>Home</title>
</head>
<body>
    <div th:fragment="content">
        <h1>Welcome to Our Website</h1>
        <p>This is the home page content.</p>
        
        <!-- Using the simple alert component -->
        <div th:replace="components/alert :: info('Welcome to our website!')"></div>
        
        <!-- Using the alert with title -->
        <div th:replace="components/alert :: with-title('Important', 'Please read our terms of service.')"></div>
        
        <!-- Using the custom alert -->
        <div th:replace="components/alert :: custom('This is a warning!', 'alert-warning')"></div>
    </div>
    
    <div th:fragment="pageCss">
        <link rel="stylesheet" th:href="@{/css/home.css}">
    </div>
    
    <div th:fragment="pageScript">
        <script th:src="@{/js/home.js}"></script>
    </div>
</body>
</html>
```

## Passing Data to Layouts and Components

There are several ways to pass data to your layouts and components:

### 1. Using Controller Variables

In your controller, you can add attributes to the model that will be available in all views:

```java
@GetMapping("/")
public String home(Model model) {
    model.addAttribute("pageTitle", "Home - My Website");
    model.addAttribute("username", "John");
    model.addAttribute("isLoggedIn", true);
    return "layouts/main-layout :: layout(~{::content}, ~{::pageCss}, ~{::pageScript})";
}
```

Then use these variables in your layout:

```html
<div class="user-info" th:if="${isLoggedIn}">
    Welcome, <span th:text="${username}">User</span>!
</div>
```

### 2. Passing Parameters to Fragments

As we've seen, you can pass parameters directly to fragments:

```html
<div th:replace="components/alert :: with-title('Important', 'Please read our terms of service.')"></div>
```

### 3. Using Local Variables

You can create local variables within a template:

```html
<div th:with="currentYear=${#dates.format(#dates.createNow(), 'yyyy')}">
    <p>&copy; <span th:text="${currentYear}">2025</span> My Website. All rights reserved.</p>
</div>
```

### 4. Using Thymeleaf Expression Objects

Thymeleaf provides several utility objects:

```html
<p>Today's date: <span th:text="${#dates.format(#dates.createNow(), 'dd-MM-yyyy')}">01-01-2025</span></p>
```

### 5. Passing Objects to Components

You can also pass complete objects to components:

First, create a component that accepts an object:

```html
<!-- product-card.html in components folder -->
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<body>
    <div th:fragment="display(product)" class="product-card">
        <h3 th:text="${product.name}">Product Name</h3>
        <p th:text="${product.description}">Product description</p>
        <p class="price">$<span th:text="${product.price}">99.99</span></p>
        <button class="buy-btn">Buy Now</button>
    </div>
</body>
</html>
```

Then in your controller:

```java
@GetMapping("/products")
public String products(Model model) {
    List<Product> products = productService.getAllProducts();
    model.addAttribute("productList", products);
    return "layouts/main-layout :: layout(~{::content}, ~{}, ~{})";
}
```

And in your products.html:

```html
<div th:fragment="content">
    <h1>Our Products</h1>
    
    <div class="product-container">
        <!-- Loop through products and display each one using the component -->
        <div th:each="product : ${productList}">
            <div th:replace="components/product-card :: display(${product})"></div>
        </div>
    </div>
</div>
```

## Best Practices

1. **Keep Fragments Small and Focused**: Each fragment should do one thing well.

2. **Use Meaningful Names**: Name your fragments descriptively so their purpose is clear.

3. **Document Parameters**: Add comments above fragments to document what parameters they expect.

4. **Use Default Values**: Provide default values for fragment parameters when possible:
   ```html
   <div th:fragment="alert(message)" class="alert">
       <p th:text="${message ?: 'Default message'}">Default message</p>
   </div>
   ```

5. **Organize Templates Logically**: Keep related templates in appropriately named folders.

6. **Cache Templates**: In production, enable template caching for better performance:
   ```properties
   spring.thymeleaf.cache=true
   ```

## Troubleshooting

### Common Issues and Solutions

1. **Fragment Not Found**
   - Make sure the path to the fragment is correct.
   - Check for typos in fragment names.
   - Verify that you're using the correct syntax: `th:replace="path/to/file :: fragmentName"`.

2. **Variables Not Available in Fragment**
   - Make sure you're passing all required parameters to the fragment.
   - Check that the controller is adding necessary attributes to the model.

3. **Layout Not Applied Correctly**
   - Verify that the controller is returning the correct template expression.
   - Check that all fragments referenced in the layout exist.

4. **CSS or JavaScript Not Loading**
   - Verify that the path to the CSS/JS files is correct.
   - Make sure you're using `@{/path/to/file}` syntax for URLs.
   - Check that the files are in the correct location in the `static` folder.

5. **Unexpected Rendering Results**
   - Use the Thymeleaf debug mode to see how templates are being processed:
     ```properties
     spring.thymeleaf.mode=HTML
     spring.thymeleaf.cache=false
     logging.level.org.thymeleaf=DEBUG
     ```

Remember, the browser's developer tools are your friend! Use them to inspect the rendered HTML and check for any issues.