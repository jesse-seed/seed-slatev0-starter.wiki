# Helper Functions

Functions can be found under src/styles/utilities/

## REM & EM
Both functions accept pixel values as arguments.
```scss
div {
  margin-bottom: rem(10px); // => 0.625rem
}

p {
  font-size: em(15px); // => 0.9375em
}

```


## Spacing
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

## Color
Accepts a color value as its first argument and opacity as its second.
```scss
$myColor: #000;
div {  
  background-color: color($mycolor, 0.6); // => rgba(0,0,0,0.6)
}

```

## Typography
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