## 1. Master Layout With Partials (Overall Structure First)

### Folder Structure

```
src/main/resources/templates/
├── layout/
│   ├── main.html
│   ├── header.html
│   ├── footer.html
│   └── sidebar.html
├── pages/
│   └── dashboard.html
```

### Step-by-step

#### `layout/main.html` — The Base Layout

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
  <title th:replace="~{::title}">App Title</title>
  <link rel="stylesheet" href="/css/style.css" />
</head>
<body>

  <div th:replace="layout/header :: header"></div>

  <div class="container">
    <div th:replace="layout/sidebar :: sidebar"></div>

    <main>
      <div th:replace="~{::content}">Default Content</div>
    </main>
  </div>

  <div th:replace="layout/footer :: footer"></div>

</body>
</html>
```

#### `layout/header.html`

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<div th:fragment="header">
  <header>
    <h1>My App Header</h1>
  </header>
</div>
```

#### `layout/sidebar.html`

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<div th:fragment="sidebar">
  <nav>
    <ul>
      <li><a href="/dashboard">Dashboard</a></li>
      <li><a href="/settings">Settings</a></li>
    </ul>
  </nav>
</div>
```

#### `layout/footer.html`

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<div th:fragment="footer">
  <footer>
    <p>Copyright © 2025</p>
  </footer>
</div>
```

#### `pages/dashboard.html` — Inject into Layout

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org"
      th:replace="layout/main :: content">

<div th:fragment="content">
  <h2>Dashboard</h2>
  <p>Welcome to your dashboard.</p>
</div>
```

---

## 2. Partials That Inject Themselves Into Layouts (Component-First Approach)

Use this when a component wants to control *how* it's inserted into various layouts.

### Folder Structure

```
src/main/resources/templates/
├── layout/
│   └── base.html
├── partials/
│   └── card.html
├── pages/
│   └── home.html
```

### Step-by-step

#### `layout/base.html` — A Flexible Layout

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
  <title th:replace="~{::title}">Default Title</title>
</head>
<body>
  <main>
    <div th:replace="~{::content}">No content</div>
  </main>
</body>
</html>
```

#### `partials/card.html` — A Self-Injecting Partial

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org"
      th:replace="layout/base :: content">

<div th:fragment="content">
  <div class="card">
    <h3 th:text="${title}">Card Title</h3>
    <p th:text="${description}">Description here</p>
  </div>
</div>
```

#### `pages/home.html` — Use Card Partial in Any Layout

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org"
      th:replace="layout/base :: content">

<div th:fragment="content">
  <h2>Home Page</h2>
  <div th:replace="partials/card :: content"
       th:with="title='Hello', description='This is a self-contained card.'">
  </div>
</div>
```

---

### Key Takeaways

* Use `th:replace` with `::fragmentName` to inject content.
* Use `th:fragment` inside partials to make them reusable.
* Use `th:with` to pass dynamic data into partials.
