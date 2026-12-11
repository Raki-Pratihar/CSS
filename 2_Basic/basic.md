# **2** Basic Of CSS 

## `1` **CSS Syntax**
* A CSS syntax consists of a **Selector** and a **Declaration block**.
* Declarations are used to define the style properties for the selected elements.
* Each declaration consists of a **Property** and a **Value**.
```css
selector {
    property: value ; ---> [Declaration]
}
```
`Selector` A CSS selector is a pattern used to select HTML elements that you want to style. It tells the browser which HTML elements should receive the specified CSS properties.

`Property` A CSS property is an attribute that defines which aspect of an HTML element's appearance or layout you want to change. It determines what style will be applied to the selected HTML element.

`Value` A CSS value is the setting assigned to a CSS property that determines how a selected HTML element should look or behave.

`Example`
```css
h1{
    color: red;
    font-size: 32px;
}
```

## `2` **Use CSS in HTML**

There are 3 ways to use CSS in HTML
```
            ├── Inline CSS
            │   
            │
3 ways──────├──Internal CSS
            │     
            │
            └──External CSS        
```
`♦️ Inline CSS` Style applied directly to an html Using the **Style** attribute.
```html
<h1 style="color: red;">This Sentence is for inline css</h1>
```

`♦️ Internal CSS` styles defined within the < style> tag within the HTML document's < head>.
```html
<style>
      h1{
        color: red;
      }
    </style>
```

`♦️ External CSS` style stored in separate **.css** file linked to HTML document using the < link> element.
```css
h1{
    color: red;
}
```
**⭐ NOTE:** The priority of the three css methods are
```
Inline CSS > Internal CSS > External CSS 
```
## `3` **Types of Selectors**

### 1️⃣ Tag/element selector
A tag selector is a CSS selector that selects all HTML elements based on their tag name and applies the specified styles to them.
```css
p {
  color: blue;
}
```

### 2️⃣ Class selector
A class selector is a CSS selector that selects HTML elements based on their class attribute and applies the specified styles to all elements having that class.

Here, the .heading class selector selects all HTML elements with class="heading" and changes their text color to red.
```css
.heading {
  color: red;
}
```

### 3️⃣ Id selector 
An ID selector is a CSS selector that selects a specific HTML element based on its unique id attribute and applies the specified styles to that element.
```css
#btn {
  background-color: #ff3368;
  color: #fff;
}
```

### 4️⃣ Pseudo-class selector 
A pseudo-class selector is a CSS selector that selects an HTML element based on its special state or condition and applies the specified styles to it.
```css
h1:hover {
  color: blue;
}
```

## `4` **Comments in CSS**
Comments in CSS are used to add notes or explanations inside the CSS code. They are ignored by the browser and do not affect the styling of a webpage.
```css
/* Styling the heading */
h1 {
  color: red;
  font-size: 30px;
}
/* Single-line comment */

/*
  Multi-line comment
  Used for multiple lines
*/
```
**⭐ NOTE:** Shortcut in VS Code: Ctrl + / to comment or uncomment selected CSS code.

<!-- 11-12-2026 -->