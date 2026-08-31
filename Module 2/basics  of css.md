# Understand the Basics of CSS

## a. What is CSS, and how does it work with HTML?

**CSS** stands for **Cascading Style Sheets**.

CSS is used to **style and design HTML elements**. HTML creates the structure of a webpage, while CSS controls how that structure looks.

### Example

```html
<h1>Hello World</h1>
```

HTML creates the heading.

We can use CSS to change its appearance:

```css
h1 {
    color: blue;
    font-size: 40px;
}
```

Now the heading will be blue and larger.

### HTML + CSS

* **HTML** → Structure of the webpage
* **CSS** → Design and appearance
* **JavaScript** → Behaviour and functionality

---

## b. Ways to Apply CSS

There are **3 ways** to apply CSS to HTML:

### 1. Inline CSS

CSS is written directly inside an HTML element using the `style` attribute.

```html
<h1 style="color: red;">Hello World</h1>
```

#### Advantages

* Easy for quick changes
* Useful for testing

#### Disadvantages

* Makes HTML messy
* Difficult to maintain
* Not reusable

---

### 2. Internal CSS

CSS is written inside the `<style>` tag, usually inside the `<head>` section.

```html
<!DOCTYPE html>
<html>
<head>
    <style>
        h1 {
            color: blue;
        }

        p {
            font-size: 20px;
        }
    </style>
</head>

<body>
    <h1>Hello World</h1>
    <p>Welcome to CSS</p>
</body>
</html>
```

Internal CSS is useful when the styles are needed for **one particular HTML page**.

---

### 3. External CSS

CSS is written in a separate `.css` file.

#### HTML file

```html
<!DOCTYPE html>
<html>
<head>
    <link rel="stylesheet" href="style.css">
</head>

<body>
    <h1>Hello World</h1>
</body>
</html>
```

#### style.css

```css
h1 {
    color: green;
}
```

External CSS is generally preferred for larger websites because the same CSS file can be used by **multiple HTML pages**.

---

## c. CSS Syntax

The basic CSS syntax is:

```css
selector {
    property: value;
}
```

### Example

```css
p {
    color: red;
    font-size: 20px;
}
```

### Parts of CSS

* **Selector** → Selects the HTML element
* **Property** → Specifies what we want to change
* **Value** → Specifies what we want to set

For example:

```css
p {
    color: red;
}
```

Here:

* `p` → Selector
* `color` → Property
* `red` → Value

---

## d. Types of Selectors

The important basic selectors are:

1. **Element selector**
2. **Class selector**
3. **ID selector**
4. **Group selector**

### 1. Element Selector

An element selector selects HTML elements using their tag name.

```html
<h1>Hello</h1>
<p>Welcome</p>
<p>Good Morning</p>
```

```css
p {
    color: blue;
}
```

This makes **all `<p>` elements blue**.

---

### 2. Class Selector

A class selector is used to apply the same style to multiple elements.

```html
<p class="highlight">Hello</p>
<p>Welcome</p>
<p class="highlight">Good Morning</p>
```

```css
.highlight {
    color: red;
}
```

A class selector starts with a **`.`**.

```css
.highlight
```

---

### 3. ID Selector

An ID selector is used to select a specific HTML element.

```html
<h1 id="title">My Website</h1>
```

```css
#title {
    color: green;
}
```

An ID selector starts with **`#`**.

```css
#title
```

An ID should normally be **unique within a page**.

---

### 4. Group Selector

A group selector allows us to apply the same CSS to multiple selectors.

Instead of writing:

```css
h1 {
    color: blue;
}

p {
    color: blue;
}

button {
    color: blue;
}
```

We can write:

```css
h1, p, button {
    color: blue;
}
```

The comma `,` is used to group selectors.

---

# Quick Revision

| Topic            | Meaning                       |
| ---------------- | ----------------------------- |
| CSS              | Styles HTML elements          |
| Inline CSS       | CSS inside `style` attribute  |
| Internal CSS     | CSS inside `<style>`          |
| External CSS     | CSS in a separate `.css` file |
| Selector         | Selects HTML elements         |
| Property         | What we want to change        |
| Value            | What we want to set           |
| Element selector | `p`                           |
| Class selector   | `.box`                        |
| ID selector      | `#title`                      |
| Group selector   | `h1, p, button`               |
