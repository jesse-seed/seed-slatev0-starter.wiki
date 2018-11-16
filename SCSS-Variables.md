# Typography

Here you'll find data maps containing font-styles and their values. It's recommended that they only modifications done to these variables should be their values and not their keys.
```scss
// Customize the font-sizes to your needs
$font-size-data: (
  'xs' rem(12px),
  'small' rem(14px),
  'normal' rem(16px),
  'large' rem(18px),
  'xl' rem(24px),
  'xxl' rem(32px),
  'base' rem(16px),
  'h1' rem(32px),
  'h2' rem(24px),
  'h3' rem(18px),
  'h4' rem(16px),
  'h5' rem(14px),
  'h6' rem(12px),
  'mobile-input' 1rem // To prevent zooming
);

// Example usage

h1 {
  font-size: font-size(h1);
}
```
