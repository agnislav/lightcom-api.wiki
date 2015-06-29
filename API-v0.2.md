# API Overview

**Status**: In progress

## Common things
### Request format
#### URI
##### API version
`GET /v1/someaction`

`GET /v2/sameaction`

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
#### Get category info
`GET /v1/categories/{category id}`

#### Get subcategories for category
`GET /v1/categories/{category id}/subcategories`

#### Get products for category
`GET /v1/categories/{category id}/products`

### Product subsystem
#### Get all products
`GET /v1/products`

#### Get product information
`GET /v1/products/{pid}`

### Cart/Checkout subsystem
#### Get cart
`GET /v1/cart`

#### Add or update product to cart
`PUT /v1/cart/product/{id}`

Updates number of product items in cart using REPLACE approach. New quantity replaces the existing one. 

#### Remove product from cart
`DELETE /v1/cart/product/{id}`

### Orders subsystem
#### Create order
`POST /v1/orders`

_Order object format is TBD._

#### Get order details
`GET /v1/orders/{id}`

#### Cancel order
`DELETE /v1/orders/{id}` 
