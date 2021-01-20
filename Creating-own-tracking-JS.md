# behavee-shoptet.js


# Utils 
### Global objects and local storage
```javascript 
var dataLayerShoptet = dataLayer[0].shoptet;
  _paq = window._paq || [];
setLocalStorage(key, data)
getLocalStorage(key)
```

`setLocalStorage` is used for the purpose to store SKUs of the products, which are not longer accessible after purchase process. Into Matomo’s `_paq` array are pushed dedicated function names which should select request executed by Matomo tracking scripts. Shoptet’s dataLayer description can be found here.

### DOM element manipulations 

```javascript 
Element.prototype.matches
Element.prototype.closest
NodeList.prototype.forEach
```
These are polyfils for the functions related to DOM element manipulations. `Element.prototype.matches` and `Element.prototype.closest` could be deprecated with **v0.8.0**. 

### JS floating point problem
```javascript 
round(num) 
safeDivideByHundred(num)
safeMultiplyByHundred(num)
```

Functions related to JS’s floating number problem which Shoptet does not handle properly. Bug acknowledged by them (20.11.) and in the future it will be dealt with. This mishandling leads to Matomo calculating orders as null. Currently the functions are used in `trackCart()` and `trackOrder()`. 

### Dev tools
```javascript 
log(label, payload)
push(payload)
customRequestProcessing(request)
push(['setCustomRequestProcessing', customRequestProcessing]);
```

Helping functions for the purpose of monitoring behaviour of tracking events. push() integrates Matomo’s `_paq` array to which functions to be executed are pushed. In the **<v0.8.0** `customRequestProcessing(request`) was used to track impressions as product page views, currently it only logs out impressions.

Activating dev tools: `localStorage.setItem('behaveeShoptet', JSON.stringify({devMode : true}))`

# Tracking functions 

### trackCart()

Matomos `addEcommerceItem` and `trackEcommerceCarUpdate` is used. Data are taken from data layer (`dataLayer[0].shoptet.cart`). For each item in cart `addEcommerceItem` has to be called. After that `trackEcommerceCartUpdate` is called. Total value of shopping cart has to be calculated. 

This tracking function is called on `$(document).ajaxSucces()` (**v0.7.2**) and once cart page is visited before purchase process. Currently these methods are leading to problems, related to Shoptet leaving jQuery. See event triggers.

**IMPORTANT**: trackCart() has to be triggered only once dataLayer[0].shoptet.cart has been updated. 

### trackOrder()

`trackOrder()` depends on SKUs stored in local storage. Order is taken from dataLayer and then enriched with SKUs. Matomo’s ‘addEcommerceItem’ and ‘trackEcommerceOrder’  is used.  Function is called on ‘thankYou’ page. 

**IMPORTANT**: In the past (**<v0.7.1**), if ‘thankYou’ has been reloaded after successful order, the function failed because dataLayer was already empty and order data not accessible. 

### trackProduct(isOneVariantSelected)(NOT IMPLEMENTED)

This function is planned for **v0.8.0**. It is used to track page view, however, only when some variant is selected. In the case on the product detail page is product with more.

In the past versions (< 0.8.0) the SKU of the product was selected from DOM. However, not only template changes the DOM address of the SKUs, some user’s manipulations leads to removal of SKU from DOM (as analysis shown, only around 30% of Shoptets clients has SKU on their product catalog pages).

```html
<form action="/action/Cart/addCartItem/" method="post" class="pr-action">
<input type="hidden" name="language" value="cs">
<input type="hidden" name="priceId" value="38">
<button type="submit" class="btn btn-cart add-to-cart-button"><span>Do košíku</span></button>
</form>
```

From **v0.8.0**, shoptet.tracking.productsList is used. PriceId, specific id of each product - not related to SKU -, is used as key to select item from productsList. From that, SKU, category and price of the product.

## setEcommerceView()

The function contains switch conditions which depending on the type of page (found in `dataLayer`: ‘category’, ‘productsDetail’, ‘billingAndShipping’, ‘cart’, ‘thankYou’) selects relevant tracking functions.

**IMPORTANT**: To prevent page view duplications, the usage is following:

```javascript
 setEcommerceView();
 push(['trackPageView']);
 push(['deleteCustomVariables', 'page']);
```
 
## trackVisibleProductsWithSkuOnPage()

For selecting products, the same query selector is used as for trackProduct(). Currently (0.8.0) the impression tracking is limited to ‘homepage’ and ‘productDetail’.

| | product with variants | product without variants |
| ------ | ------ | ------ |
| catalog | X | impression |
| product detail | view | view |

!! It is not possible to track impressions of products with variants on catalog page, as we cannot access their SKUs there

!! When new products are loaded through XHR (pagination, order) in the catalog, we cannot access their SKUs, as shoptet.tracking.productsList is not updated (waiting for Shoptet to confirm that this is a bug). That would mean, impressions would be tracked only on each page onload.

`bs.devMode && push(['logAllContentBlocksOnPage'])`;

If dev mode is activated, the background of buttons should be seen as red. At the same time using customRequestProcessing, in the console SKU of a product is written.
 
## setCookiesCustomVariables()

This function checks for cookies and sets them as custom variables. Currently (**v0.8.0**), `_ga` and `_fbp` are collected. Five is maximum.

# Event triggers

Currently tracking functions are triggered by signals `ShoptetDOMCartContentLoaded` and `ShoptetCartUpdated`. They could be fired at the same time, however, because there are Shoptet's templates which does not support `ShoptetCartUpdated` or there could be different situations when signal's are fired, however, Shoptet's data layer is not updated, the redundancy serves as an insurence that a change in a cart will be tracked.

Duplications of calls trackCart() does not lead to duplicating added items, as each time the content of the cart is tracked, not just added/removed items from cart. 

```javascript
  document.addEventListener("ShoptetDOMCartContentLoaded", function () {
    trackCart();
   });

  document.addEventListener("ShoptetCartUpdated", function () {
    trackCart();
  });
```





