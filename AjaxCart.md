# 1.Initialize
```javascript
ajaxCart.init({ [options] })
```

# 2. Paramaters 

Name | Type | Default | Description
-----|------|---------|------------
formSelector | Selector | form[action^="/cart/add"] | Your add to cart form selector from the product page.
addToCartSelector | Selector | input[type="submit"] | Your add to cart button selector from the product page. A class of **is-adding** is added to the button once clicked. **is-added** will take its place and remain on the button after the product is successfully added.
cartContainer | Selector | #CartContainer | The template for your cart will be appended to an existing element on the page. By default, this element is in an off-screen drawer.
cartCountSelector | Selector | null | Update the number of items in the cart on a given DOM element.
cartCountSelector | Selector | null | Update the total cart cost when products are added or removed.
moneyFormat | String | ${{amount}} | Pass in your shop's currency.
disableAjaxCart | Boolean | false | Set to true if you want to disable the cart but still use the JS quantity selectors (see below).
enableQtySelectors | Boolean | true | Replace ```<input type="number">``` elements with a JS quantity selector on your product and cart pages. Set to **false** to disable this and use the native elements.