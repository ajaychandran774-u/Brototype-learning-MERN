# Understand the Basics of HTML

## 1. Structure of an HTML Document

Every HTML webpage has a basic structure like this:

```html
<!DOCTYPE html>
<html>
<head>
    <title>My First Webpage</title>
</head>

<body>
    <h1>Hello World</h1>
    <p>This is my first webpage.</p>
</body>
</html>
```

### `<!DOCTYPE html>`

Tells the browser that the document uses **HTML5**.

```html
<!DOCTYPE html>
```

It should normally be the **first line**.

### `<html>`

This is the **root element** of the webpage.

```html
<html>
    ...
</html>
```

Almost everything on the page goes inside `<html>`.

### `<head>`

Contains information **about the webpage**, rather than the visible page content.

```html
<head>
    <title>My Website</title>
</head>
```

Common things inside `<head>`:

- `<title>`
- `<meta>`
- `<link>`
- `<style>`
- `<script>`

### `<body>`

Contains the content that users actually see.

```html
<body>
    <h1>Welcome</h1>
    <p>Hello everyone!</p>
</body>
```

Example:

```html
<body>
    <h1>My Website</h1>
    <p>Welcome to my website.</p>
    <a href="https://example.com">Visit Website</a>
</body>
```

---

## 2. Common HTML Elements

### Heading

HTML provides headings from `<h1>` to `<h6>`.

```html
<h1>Main Heading</h1>
<h2>Sub Heading</h2>
<h3>Small Heading</h3>
```

`<h1>` is the most important heading by default.

### Paragraph

Use `<p>` for paragraphs.

```html
<p>HTML is used to create the structure of webpages.</p>
```

### Link

Use `<a>` to create a hyperlink.

```html
<a href="https://google.com">Google</a>
```

Here:

- `<a>` → anchor element
- `href` → tells the browser where the link should go
- `Google` → clickable text

### Image

Use `<img>` to display an image.

```html
<img src="cat.jpg" alt="A cute cat">
```

Unlike `<p>` or `<h1>`, `<img>` doesn't need a closing tag.

---

## 3. HTML Attributes

**Attributes provide additional information about an HTML element.**

Basic structure:

```html
<tag attribute="value">
```

Example:

```html
<a href="https://google.com">Google</a>
```

Here `href` is an attribute.

### `href`

Used mainly with links.

```html
<a href="https://google.com">Open Google</a>
```

`href` specifies the destination of the link.

### `src`

Used to specify the source of an image.

```html
<img src="photo.jpg">
```

`src` tells the browser **where the image is located**.

### `alt`

Provides alternative text for an image.

```html
<img src="cat.jpg" alt="A white cat">
```

If the image cannot load, the `alt` text can describe what the image was supposed to show.

It is also important for **accessibility**.

### `title`

Provides additional information, often shown as a tooltip when the user hovers over an element.

```html
<p title="This is additional information">
    Hello World
</p>
```

---

## 4. Semantic vs Non-Semantic Tags

This is **very important for exams and interviews**.

### Semantic Elements

Semantic elements clearly describe **what their content means**.

Examples:

```html
<header>
<nav>
<main>
<section>
<article>
<footer>
```

Example:

```html
<header>
    <h1>My Website</h1>
</header>

<nav>
    <a href="#">Home</a>
    <a href="#">About</a>
</nav>

<main>
    <section>
        <h2>About Me</h2>
        <p>I am learning HTML.</p>
    </section>
</main>

<footer>
    <p>Copyright 2026</p>
</footer>
```

You can understand the purpose just by looking at the tag.

### Non-Semantic Elements

Non-semantic elements **don't tell us what their content means**.

The most common ones are:

```html
<div>
<span>
```

Example:

```html
<div>
    <h1>My Website</h1>
</div>
```

`<div>` simply acts as a container. It doesn't tell us whether the content is a header, article, navigation, etc.

---

## 5. Semantic vs Non-Semantic Comparison

| Semantic | Non-Semantic |
|---|---|
| `<header>` | `<div>` |
| `<nav>` | `<span>` |
| `<main>` | |
| `<section>` | |
| `<article>` | |
| `<footer>` | |

### Easy Way to Remember

**Semantic = Meaning**

```text
<header> → "This is a header"
<nav>    → "This is navigation"
<footer> → "This is a footer"
```

**Non-semantic = Generic container**

```text
<div>  → "I am just a container"
<span> → "I am an inline container"
```

---

## 6. Complete Example

Here's a small webpage using all the concepts:

```html
<!DOCTYPE html>

<html>

<head>
    <title>My Portfolio</title>
</head>

<body>

    <header>
        <h1>My Portfolio</h1>
    </header>

    <nav>
        <a href="home.html">Home</a>
        <a href="about.html">About</a>
    </nav>

    <main>

        <section>
            <h2>About Me</h2>

            <p>
                I am learning web development.
            </p>

            <img src="profile.jpg" alt="My profile photo" title="My Profile">

        </section>

    </main>

    <footer>
        <p>My Portfolio Website</p>
    </footer>

</body>

</html>
```

## 7. HTML Document Hierarchy

```text
HTML
│
├── HEAD
│   └── Information about webpage
│
└── BODY
    └── Visible webpage content
        │
        ├── Header
        ├── Navigation
        ├── Main
        │   └── Section
        └── Footer
```

## Quick Revision

- `<!DOCTYPE html>` → Declares HTML5.
- `<html>` → Root element.
- `<head>` → Contains webpage information/metadata.
- `<body>` → Contains visible content.
- `<h1>`–`<h6>` → Headings.
- `<p>` → Paragraph.
- `<a>` → Link.
- `<img>` → Image.
- `href` → Link destination.
- `src` → Image/resource source.
- `alt` → Alternative text for an image.
- `title` → Additional information/tooltip.
- Semantic tags → Have meaningful names such as `<header>`, `<nav>`, and `<footer>`.
- Non-semantic tags → Generic containers such as `<div>` and `<span>`.
