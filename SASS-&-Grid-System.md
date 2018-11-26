# 1. SASS Variables
SASS variables can be found here:
```
project   
│
└───src
│   │
│   └───styles
│       │   
│       └───variables.scss.liquid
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
SASS Helper functions can be found here:
```
project   
│
└───src
│   │
│   └───styles
│       │   
│       └─── tools
```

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
SASS Helper Mixins can be found here:
```
project   
│
└───src
│   │
│   └───styles
│       │   
│       └───mixins.scss
```
Several mixins were pre-built in the base Slate theme, but additional helpers were added for development. Here are few that might prove to be most useful:
* clearfix()
* prefix() - Cross-broswer prefixing
* display-flexbox() - Other flexbox mixins are available
* transform()
* transition()
* box-shadow()
* media-query()

# 4. Breakpoints
The theme grid system now has 4 breakpoints and uses _em_ instead of _px_ values for media-queries. 
* small: 480px
* medium: 768px
* large: 1024px
* widescreen: 1280px

There are 12 available media-queries for usage:
```scss
$xs: 'xs';                        // 0 ~ 479
$small-up: 'small-up';            // 480 ~ ...
$small: 'small';                  // 480 ~ 767
$small-down: 'small-down';        // 0 ~ 767
$medium-up: 'medium-up';          // 768 ~ ...
$medium: 'medium';                // 768 ~ 1024
$medium-down: 'medium-down';      // 0 ~ 1023
$large-up: 'large-up';            // 1024 ~ ...
$large: 'large';                  // 1024 ~ 1279
$large-down: 'large-down';        // 0 ~ 1279
$medium-large: 'medium-large';    // 768 ~ 1279
$widescreen: 'widescreen';        // 1280 ~ ...
```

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
The grid system is similar to Debut's grid system with a few slight modifications in terms of breakpoints.
Grid columns are available in:
* Whole
* Halves
* Thirds
* Quarters
* Fifths
* Sixths
* Eights
* Tenths
* Twelfths

```html
<!-- Example -->
<div class="grid">
  <div class="grid__item small-down--one-whole medium-up--one-third">
    <p>Width will be 100% at 0 ~ 767px - Width will be at 33% at 768px ~ ...</p>
  </div>
  <div class="grid__item small-down--one-half medium-up--one-third">
    <p>Width will be 50% at 0 ~ 767px - Width will be at 33% at 768px ~ ...</p>
  </div>
  <div class="grid__item small-down--one-half medium-up--one-third">
    <p>Width will be 50% at 0 ~ 767px - Width will be at 33% at 768px ~ ...</p>
  </div>
  <div class="grid__item small-down--one-whole medium-up--hide">
    <p>Width will be 100% at 0 ~ 767px - will be hidden at 768px ~ ...</p>
  </div>
</div>
```
# 6. CSS Helper Classes
On top of Slate's built-in CSS helper classes, basic helpers have been added for setting Flexbox properties and handling margin/padding spacing.

### Margin/Spacing CSS Helpers
Margin and padding helper classes are constructed using a SASS mixin and the SASS spacing function - their spacings are dependent on the **$spacing-data** map and **$spacing-unit**.
```html
<div class="m-top-0">
  Margin top is equivalent to spacing(none) or 0
</div>

<div class="m-bottom-3">
  Margin bottom is equivalent to spacing(base)
</div>

<div class="p-right-6">
  Padding right is equivalent to spacing(super-loose)
</div>

<div class="p-left-1">
  Padding left is equivalent to spacing(extra-tight)
</div>
```