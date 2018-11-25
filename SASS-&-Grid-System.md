# 1. SASS Variables
Sass variables can be found here:
```
project   
│
└───src
│   │
│   └───styles
│       │   variables.scss.liquid
```

### Overview
In this file you will modify the theme variables based on your needs. You may use liquid in this file incase you need to grab theme-settings values from **settings_schema.json**

### Colors
Color variables include:
* Text
* Buttons
* Backgrounds
* Borders
* Helper colors for form error/success states

_Change their values if needed_

### Typography
It is recommended that the typography variable values be modified to best suit your needs. These variables include:
* $font-family-data
* $font-size-data
* $font-weight-data
* $line-height-data

### Spacing
The **$spacing-data** map consists of 7 values and is used for the **spacing()** helper function and CSS margin/padding helper classes. These values are meant to serve as base sizes for spacing.

```scss
// Modify this pixel value to your needs
$spacing-unit: rem(5px);

// Do not change the key/value pairs
$spacing-data: (
  'none' 0,
  'extra-tight' $spacing-unit,
  'tight' $spacing-unit * 2,
  'base' $spacing-unit * 3,
  'loose' $spacing-unit * 4,
  'extra-loose' $spacing-unit * 5,
  'super-loose' $spacing-unit * 6
);
// Output: 0px, 5px, 10px, 15px 20px, 25px, 30px

```
If you need larger or more custom sizes then assign variables and/or use the **rem()** helper functions like so:

```scss
// With variables
$spacing-section: rem(100px);

.section-module {
  margin-bottom: $spacing-section;
}

// Or directly in CSS
.section-module {
  margin-bottom: rem(100px);
} 
```

# 2. SASS Helper Functions
Functions can be found under src/styles/utilities/

### REM & EM
Both functions accept pixel values as arguments.
```scss
div {
  margin-bottom: rem(10px); // => 0.625rem
}

p {
  font-size: em(15px); // => 0.9375em
}

```

### Spacing
The spacing function uses the **$spacing-data** map (found in variables.scss.liquid). 

It accepts the following arguments as values:
* none
* extra-tight
* tight
* base
* loose
* extra-loose
* super-loose

The computed pixel values result as multiples of whatever **$spacing-unit** is set to.

```scss
/***
 * Examples:
 * Assuming $spacing-unit is equal to 5px
*/
p {
  padding-bottom: spacing(); // => 15px
  margin-top: spacing(none); // => 0px
}

div {
  padding: spacing(super-loose) 0 ; // => 30px 0px 30px 0
  margin:  0 spacing(tight) spacing(extra-tight); // 0 10px 5px 10px
}
```

### Color
Accepts a color value as its first argument and opacity as its second.
```scss
$myColor: #000;
div {  
  background-color: color($mycolor, 0.6); // => rgba(0,0,0,0.6)
}

```

### Typography
**font-size()**

The font-size function uses the **$font-size-data** map (found in variables.scss.liquid). 
Here you will modify the pixel values based on your need - use the rem function

It accepts the following arguments as values:
* xs
* small
* normal
* large
* xl
* xxl
* base
* h1
* h2
* h3
* h4
* h5
* h6
* mobile-input

```scss

// Assuming h1 is set to rem(48px);
h1 {
  font-size: font-size(h1); // => 3rem
}

// Assuming small is set to rem(14px);
p {
  font-size: font-size(small); // => 0.875rem
}
```

**font-weight()**

The font-size function uses the **$font-weight-data** map (found in variables.scss.liquid). 
It accepts the following arguments as values:
* thin
* extra-light
* light
* normal
* medium
* bold
* semi-bold
* extra-bold
* black

_*Default is normal_

```scss
h1 {
  font-weight: font-weight(black); // => 900
}

span {
  font-weight: font-weight(thin); // => 100
}

```

**font-family()**

The font-family function uses the **$font-family-data** map (found in variables.scss.liquid). 
Defaults to _body_ and additional key/value pairs can be added to the map.

```scss
/**
 * Example with @font-face
 */

 $font-family-data: (
  'body' AvenirNext,
  'header' AvenirNext
);

// AvenirNext Font Family
@font-face {
  font-family: 'AvenirNext';
  src: url('AvenirNext-Regular.ttf') format('truetype');
  font-weight: font-weight(normal);
}

body {
  font-family: font-family(body); // => AvenirNext, Arial, sans-serif;
}

h1 {
  font-family: font-family(header) // => AvenirNext, Arial, sans-serif;
}
```

# 3. SASS Helper Mixins

# 4. Breakpoints
Theme grid now has 4 breakpoints and uses _em_ instead of _px_ values for media-queries. 
* 480px
* 768px
* 1024px
* 1280px

```scss
// Examples
span {  
  // Media query at 768px ~ ... (Small desktops and above)
  @include media-query($medium-up) {
    font-size: rem(30px);
  }

  // Media query at 0px ~ 767px (Mobile & Tablet)
  @include media-query($small-down) {
    font-size: rem(25px);
  }

  // Media query at 0px ~ 479px (Mobile)
  @include media-query($xs) {
    font-size: rem(20px);
  }  
}
```
# 5. Grid System