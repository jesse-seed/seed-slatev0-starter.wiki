## CSS Helper Classes
On top of Slate's built-in CSS helper classes, basic helpers have been added for setting Flexbox properties and handling margin/padding spacing.

#### Margin/Spacing CSS Helpers
Margin and padding helper classes are constructed using a SASS mixin and the spacing function - their spacings are dependent on the **$spacing-data** variable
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