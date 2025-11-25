# AMA2 Technical Paper

1. Why do we use alt attribute in img tag?
2. What are the layers in HTML layout?
3. Difference between relative and absolute position in CSS.
4. What is element overflow ?
5. How to create a list in HTML ?
6. How to use id selector in CSS?
7. What are void elements in HTML?
8. How to insert image in HTML?
9. What is the use of head tag?
10. What are inline elements in HTML?
11. Explain me the usage of order in flexbox?
12. Explain me align-self in flexbox?



## 1. Why do we use the alt attribute in <img> tag?

**Purpose:**

* Provides alternative text when the image cannot load.

* Improves accessibility for screen readers.

* Helps SEO, as search engines read the alt text.

**Example:**
``` html
<img src="logo.png" alt="Company Logo">
```

## 2. What are the layers in HTML layout?
HTML layout like this:

**Header →** Top branding & navigation

**Nav →** Menu or links

**Main →** Central content area

**Section →** Content groups

**Article →** Independent content block

**Aside →** Side content

**Footer →** Bottom information

## 3. Difference between position: relative and position: absolute

### Relative Position

* The element stays in normal flow.

* Moves relative to its original position.

* Does not affect other elements.

**Example:**

``` css
.box {
  position: relative;
  top: 20px; /* moves 20px down from original */
}
```
### Absolute Position

* Removed from normal flow.

* Positioned relative to the nearest positioned parent (not static).

* Other elements behave as if it doesn’t exist.

**Example:**
``` css
.child {
  position: absolute;
  top: 10px;
  left: 10px;
}
```
## 4. What is element overflow?

* Overflow controls what happens when content exceeds an element’s box.

**Values:**

* **visible –** content spills out

* **hidden –** overflow content is clipped

* **scroll –** adds scrollbars

* **auto –** scrollbars added only when needed

**Example:**
``` css
.box {
  width: 200px;
  height: 100px;
  overflow: auto;
}
```
## 5. How to create a list in HTML?

### Unordered List (ul)
**Example:**
``` html
<ul>
  <li>HTML</li>
  <li>CSS</li>
</ul>
```

### Ordered List (ol)
**Example**
```html
<ol>
  <li>First</li>
  <li>Second</li>
</ol>
```

## 6. How to use id selector in CSS?

* id must be unique in a page.

* In CSS, use # to target an id.

**HTML:**
``` html
<h1 id="title">Welcome</h1>
```

**CSS:**
``` css
#title {
  color: blue;
}
```

## 7. What are void elements in HTML?

### Void elements:

* Are **self-closing**

* Do not have closing tags

* Cannot contain content

**Common void elements:**
``` html
<img>, <br>, <hr>, <meta>, <link>, <input>, <source>
```
**Example:**
``` html
<br>
<img src="photo.jpg" alt="My Photo">
```

## 8. How to insert an image in HTML?

* Use the <img> tag with src and alt:

**Example**
``` html
<img src="images/banner.jpg" alt="Homepage Banner">
```

## 9. What is the use of the <head> tag?

* The <head> contains metadata and information not visible on the page.

**Useful items inside <head>:**

* Page title

* Meta tags (SEO, charset, responsive view)

* Stylesheets

* Scripts

**Example:**
``` html
<head>
  <title>My Website</title>
  <meta charset="UTF-8">
  <link rel="stylesheet" href="style.css">
</head>
```

## 10. What are inline elements in HTML?

###Inline elements:

* Do not start on a new line

* Occupy only the space required

* Cannot have width/height normally

**Examples:**
``` html
<span>, <a>, <img>, <strong>, <em>
```

**Example:**
``` html
<p>This is <span>inline</span> text.</p>
```

## 11. Usage of order in flexbox

Controls the visual order of flex items (not DOM order).

* Default value: order: 0

* Higher number → appears later

* Lower number → appears earlier

**Example:**
``` css
.item1 { order: 2; }
.item2 { order: 1; }
.item3 { order: 3; }
```

## 12. Explain align-self in flexbox

* Overrides align-items for a single item.

* Controls vertical alignment (in row direction).

**Values:**
``` css
auto, flex-start, flex-end, center, baseline, stretch
```
**Example:**
``` css
.container {
  display: flex;
  align-items: center; /* default for all */
}

.item3 {
  align-self: flex-end; /* only item3 changes */
}
```