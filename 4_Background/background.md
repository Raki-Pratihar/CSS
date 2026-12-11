# **4.** Background In CSS

The CSS background property is used to define the background appearance of an HTML element. It allows you to add background colors, images, gradients, and control how they are displayed.

## `1` **Background Color**
Defines the background color of an element.
```css
div {
    background-color: red;
}
```
* Color names (red, blue)
* HEX (#ff0000)
* RGB (rgb(255, 0, 0))
* HSL (hsl(0, 100%, 50%))*

## `2` **Background Image**
Sets an image as the background of an element.
```css
div {
    background-image: url("image.jpg");
}
```

## `3` **Background Repeat**
Controls whether and how a background image repeats.
### ♦️ Values:
* `repeat` – Repeats horizontally and vertically (default).
* `repeat-x` – Repeats horizontally.
* `repeat-y` – Repeats vertically.
* `no-repeat` – Displays the image only once.
```css
div {
    background-image: url("image.jpg");
    background-repeat: no-repeat;
}
```


## `4` **Background Position**
Defines the starting position of a background image.
### ♦️Common values: 
- `center`
- `top`
- `bottom`
- `left`
- `right`
- `top right`
- `center center`
```css
div {
    background-image: url("image.jpg");
    background-position: center;
}
```

## `5` **Background Size**
Controls the size of the background image.
### ♦️ Values:
- `auto` – Displays the original image size.
- `cover` – Covers the entire element without distortion.
- `contain` – Fits the entire image inside the element.
- Custom size – Uses values such as 200px 100px.
```css
div {
    background-image: url("image.jpg");
    background-size: cover;
}
```

## `6` **Background Attachment**
Determines whether the background image scrolls with the page or remains fixed.
### ♦️ Values: 
- `scroll` – Background scrolls with the element (default).
- `fixed` – Background remains fixed relative to the viewport.
- `local` – Background scrolls with the element's content.
```css
div {
    background-image: url("image.jpg");
    background-attachment: fixed;
}
```

## `7` **Background Shorthand**
Allows you to define multiple background properties in a single declaration.
```css
div {
    background: red url("image.jpg") no-repeat center / cover;
}
```

## `🔁` **Quick Revision Table**
| Property | Description |
|---|---|
| `background-color` | Sets background color |
| `background-image` | Sets background image |
| `background-repeat` | Controls image repetition |
| `background-position` | Sets image position |
| `background-size` | Controls image size |
| `background-attachment` | Controls background scrolling |
| `background` | Shorthand for background properties |

⭐ **Tip:** In modern web development, **background-size: cover** and **background-position: center** are commonly used to create attractive hero sections and banner backgrounds.

<!-- 11-12-2026 -->