# API Overview

**Status**: In progress

## Common things
### Request format
#### URI
##### API version
`GET /v1/someaction`

`GET /v2/sameaction`

#### Headers
##### Applicable response format
`Accept: application/json`

`Accept: application/xml` (some day)

#### Body
Each POST/PUT request contains JSON that describes object to be created/updated. Will be described for each applicable request.

### Response format
[JSON-API](http://jsonapi.org) structure is used.

### API versions
#### URI-based
`GET /v1/someaction`

`GET /v2/sameaction`

## Structure

### Global
#### Get category info (v1)
`GET /v1/categories/{category id}`

### Product subsystem (v1)
#### Get product information
`GET /v1/products/{pid}`

#### Get product list for category (v1)
`GET /v1/category/{category id}/products`

### Search subsystem
#### Search for product (v2)
`GET /v1/search/products/{query}/offset/{offset}/limit/{limit}`

#### Search for content (v3+)
`GET /v1/search/content/{query}/offset/{offset}/limit/{limit}`

#### Search everywhere (v3+)
`GET /v1/search/{all}/{query}/offset/{offset}/limit/{limit}`

#### Get search suggestions (v3+)
`GET /v1/search/suggestions/{term}/{quantity}`

### Cart/Checkout subsystem
#### Get cart (v1)
`GET /v1/cart`

#### Add or update product to cart (v1)
`PUT /v1/cart/product/{id}/{quantity}`

Updates number of product items in cart using REPLACE approach. New quantity replaces the existing one. 

#### Remove product from cart (v1)
`DELETE /v1/cart/product/{id}`

#### Apply coupon (v3+)
`PUT /v1/cart/coupon/{id}`

#### Remove coupon (v3+)
`DELETE /v1/cart/coupon/{id}`

#### Get available shipping methods (v2+)
`GET /v1/cart/shippingmethods`

#### Choose a shipping methods (v2+)
`PUT /v1/cart/shippingmethods/{id}`

#### Get available payment methods (v2+)
`GET /v1/cart/paymentmethods`

#### Get available payment methods (v2+)
`PUT /v1/cart/paymentmethods/{id}`

### Orders subsystem
#### Create order (v1)
`POST /v1/orders`

_Order object format is TBD._

#### Get orders list (v2+)
`GET /v1/orders`

#### Get order details (v1)
`GET /v1/orders/{id}/{email}`

#### Cancel order
`DELETE /v1/orders/{id}` (v1)

### Recommendations subsystem
#### Get recommendations for a product (v3+)
`GET /v1/recommendations/{type}/product/{id}`

#### Get recommendations for a cart (v3+)
`GET /v1/recommendations/{type}/cart`

### My Account subsystem
#### Account
##### Create an account (v2+)
`POST /v1/accounts`

_Account object format is TBD._

##### Get account details (v2+)
`GET /v1/accounts/{id}`

##### Remove an account (v2+)
`DELETE /v1/accounts/{id}`

##### Update an account (v2+)
`PUT /v1/accounts/{id}` or `PATCH /v1/accounts/{id}`

_Account object format is TBD._

##### Reset password (v2+)
`POST /v1/accounts/{id}/password/reset`

_Reset password object format is TBD._

##### Update password (v2+)
`POST /v1/accounts/{id}/password/update`

_Update password object format is TBD._

#### Authentication

##### Sign in (v2+)
`PUT /v1/accounts/{id}/login`

##### Sign out (v2+)
`PUT /v1/accounts/{id}/logout`

#### Wishlist
##### Get a wishlist (v3+)
`GET /v1/wishlists/{id}`

##### Add/Update a product/quantity to a wishlist (v3+)
`PUT /v1/wishlists/{id}/product/{id}/{quantity}`

Updates number of product items in a wishlist using REPLACE approach. New quantity replaces the existing one. 

##### Remove a product from a wishlist (v3+)
`DELETE /v1/wishlist/{id}/product/{id}`