# Sass Variables
Sass variables can be found here:
```
project   
│
└───src
│   │
│   └───styles
│       │   variables.scss.liquid
```

## Overview
In this file you will modify the theme variables based on your needs. You may use liquid in this file incase you need to grab theme-settings values from **settings_schema.json**


## Typography
It is recommended that the typography variable values be modified to best suit your needs. These variables include:
* $font-family-data
* $font-size-data
* $font-weight-data
* $line-height-data

## Grid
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
