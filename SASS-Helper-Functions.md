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

The resulting pixel values result as multiples of whatever **$spacing-unit** is set to.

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