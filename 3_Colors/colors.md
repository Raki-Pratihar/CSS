# ***3.** Colors In CSS

## `1` **RGB in CSS**
RGB stands for Red, Green, and Blue. It is a color model used in CSS to define colors by combining different intensities of red, green, and blue.

`🌟 Each value ranges from 0 to 255.`

* **Red:** Controls the intensity of red.
* **Green:** Controls the intensity of green.
* **Blue:** Controls the intensity of blue.
```css
/* Red */
color: rgb(255, 0, 0);

/* Green */
color: rgb(0, 255, 0);

/* Blue */
color: rgb(0, 0, 255);

/* Black */
color: rgb(0, 0, 0);

/* White */
color: rgb(255, 255, 255);

/* Yellow */
color: rgb(255, 255, 0);                            
```

## `2` **RGBA in CSS**
RGBA stands for Red, Green, Blue, and Alpha. It is used to define colors with transparency.

* RGB values: 0–255
* Alpha value: 0–1 <br> 
    ○ 0 = Completely transparent <br>
    ○ 0.5 = 50% transparent <br>
    ○ 1 = Completely opaque <br>
```css
color: rgba(red, green, blue, alpha);
```
```css
P{
    background-color: rgba(255, 0, 0, 0.5);
}
```

## `3` **Hexadecimal CSS**
Hexadecimal color is a way of defining colors in CSS using a combination of six hexadecimal digits (0–9 and A–F), preceded by a hash (#) symbol.
```css
color: #RRGGBB;
```
* `RR`– Red intensity
* `GG`– Green intensity
* `BB`– Blue intensity

Each component ranges from 00 to FF (0–255 in decimal).
```css
/* Red */
color: #FF0000;

/* Green */
color: #00FF00;

/* Blue */
color: #0000FF;

/* Black */
color: #000000;

/* White */
color: #FFFFFF;

/* Yellow */
color: #FFFF00;

/* Orange */
color: #FFA500;

/* Purple */
color: #800080;
```
🌟  **Short Hexadecimal Notation:** CSS also supports a shorthand hexadecimal format containing three digits.Each digit is repeated to form the corresponding six-digit value.
```css
color: #RGB;

color: #F00;  /* Equivalent to #FF0000 */
color: #0F0;  /* Equivalent to #00FF00 */
color: #00F;  /* Equivalent to #0000FF */
color: #FFF;  /* Equivalent to #FFFFFF */
color: #000;  /* Equivalent to #000000 */
```
🌟  **Hexadecimal with Transparency:**
CSS also supports 8-digit hexadecimal colors.

* `RR` – Red
* `GG` – Green
* `BB` – Blue
* `AA` – Alpha (transparency)
```css
color: #FF000080; /* Red with approximately 50% opacity */
color: #FF0000FF; /* Fully opaque red */
color: #FF000000; /* Fully transparent red */
```

## `4` **HSL in CSS**
HSL stands for Hue, Saturation, and Lightness. It is a color model used in CSS to define colors based on their hue, saturation, and lightness values.
```css
color: hsl(hue, saturation, lightness);
```
* `Hue (H)` Represents the color type using a degree value from 0° to 360°.
* `Saturation (S)`Represents the intensity or purity of a color, ranging from 0% to 100%.
* `Lightness (L)`Represents how light or dark a color is, ranging from 0% to 100%.
```css
/* Red */
color: hsl(0, 100%, 50%);
/* Green */
color: hsl(120, 100%, 50%);

color: hsl(0, 0%, 50%);    /* Gray */
color: hsl(0, 100%, 0%);    /* Black */
```
### ♦️ Hue Color Values
Hue determines which color is displayed.
| Degree | Color |
|---|---|
| 0° | Red |
| 60° | Yellow |
| 120° | Green |
| 180° | Cyan |
| 240° | Blue |
| 300° | Magenta |
| 360° | Red |

### ♦️ Understanding Saturation
Saturation controls the intensity of a color.
* `0%` = No saturation (Gray).
* `50%` = Medium saturation.
* `100%` = Full saturation.

### ♦️ Understanding Lightness
Lightness controls how light or dark a color appears.

## `5` **HSLA in CSS**
HSLA stands for Hue, Saturation, Lightness, and Alpha.
It is used to define colors with transparency.

```css
color: hsla(hue, saturation, lightness, alpha);

background-color: hsla(0, 100%, 50%, 0.5); 
```

## `6` **Hue Tint Shade Tone**

## 1️⃣ Hue
Hue refers to the actual color or color family, such as red, green, blue, yellow, etc.It represents the position of a color on the color wheel and is measured in degrees from 0° to 360°.
* `0°` – Red
* `60°`– Yellow
* `120°` – Green
* `180°` – Cyan
* `240°`– Blue
* `300°`– Magenta

## 2️⃣ Tint
Tint is created by adding white to a base color. It makes the original color lighter.
* Red + White = Pink
* Blue + White = Light Blue
* Green + White = Light Green


## 3️⃣ Shade
Shade is created by adding black to a base color. It makes the original color darker.
* Red + Black = Dark Red
* Blue + Black = Navy Blue
* Green + Black = Dark Green

## 4️⃣ Tone
Tone is created by adding gray to a base color. It reduces the intensity or saturation of the original color.
* Red + Gray = Muted Red
* Blue + Gray = Muted Blue
* Green + Gray = Muted Green

| Concept | How it is created | Result |
|---|---|---|
| Hue | Original color | Pure color |
| Tint | Color + White | Lighter color |
| Shade | Color + Black | Darker color |
| Tone | Color + Gray | Muted color |

<!-- 11-12 2026 --->