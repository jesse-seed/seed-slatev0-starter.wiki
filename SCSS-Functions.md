# Helper Functions

Functions can be found under src/styles/utilities/

## Spacing
Spacing functions use the $spacing-data map.
```scss
// Examples Usage
p {
  padding-bottom: spacing(); // Defaults to base or 15px
  margin-top: spacing(none); // Results to 0px
}

div {
  padding-top: spacing(super-loose); // Results to 30px
}
```