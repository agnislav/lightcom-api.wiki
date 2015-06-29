**Status**: In progress

## Common information
[JSON-API](http://jsonapi.org) structure is used.

[JSON-API package](https://github.com/ethanresnick/json-api) is used (thanks to @ethanresnick).

## Request
### URI
#### API version
`GET /v1/someaction`

`GET /v2/sameaction`

#### Resource(s) request
Examples inlined as comments under Response section

### Headers
TBD

### Body
API v0.1 serves only few GET requests. No body here.

## Response

### Catalog subsystem
#### Get all categories
`GET /v1/categories`

```javascript
// GET http://localhost:3000/v1/categories

response = {
  "links": {"self": "http://localhost:3000/v1/categories"},
  "data": [{
    "id": "cat1",
    "type": "categories",
    "attributes": {"name": "Category 1"},
    "links": {"self": "http://localhost:3000/v1/categories/cat1"},
    "relationships": {/* SKIPPED. See "Get category information" for the full object */},
  }, {
    "id": "cat2",
    "type": "categories",
    "attributes": {"name": "Category 2"},
    "links": {"self": "http://localhost:3000/v1/categories/cat2"},
    "relationships": {/* SKIPPED. See "Get category information" for the full object */},
  }, {
    "id": "cat1-subcat1",
    "type": "categories",
    "attributes": {"name": "Subcategory 1"},
    "links": {"self": "http://localhost:3000/v1/categories/cat1-subcat1"},
    "relationships": {/* SKIPPED. See "Get category information" for the full object */},
  }]
}
```

#### Get category information
`GET /v1/categories/{category id}`

```javascript
// GET http://localhost:3000/v1/categories/cat1-subcat1

response = {
  "links": {"self": "http://localhost:3000/v1/categories/cat1-subcat1"},
  "data": {
    "id": "cat1-subcat1",
    "type": "categories",
    "attributes": {
      "name": "Subcategory 1"
    },
    "links": {
      "self": "http://localhost:3000/v1/categories/cat1-subcat1"
    },
    "relationships": {
      "parentCategory": {
        "data": {
          "type": "categories", 
          "id": "cat1"
        },
        "links": {
          "related": "http://localhost:3000/v1/categories/cat1-subcat1/parentCategory",
          "self": "http://localhost:3000/v1/categories/cat1-subcat1/relationships/parentCategory"
        }
      },
      "subcategories": {
        "data": [],
        "links": {
          "related": "http://localhost:3000/v1/categories/cat1-subcat1/subcategories",
          "self": "http://localhost:3000/v1/categories/cat1-subcat1/relationships/subcategories"
        }
      },
      "products": {
        "data": [
          {
            "type": "products", 
            "id": "product2"
          }, {
            "type": "products", 
            "id": "product3"
          }
        ],
        "links": {
          "related": "http://localhost:3000/v1/categories/cat1-subcat1/products",
          "self": "http://localhost:3000/v1/categories/cat1-subcat1/relationships/products"
        }
      }
    }
  }
}
```

#### Get subcategories for category
`GET /v1/categories/{category id}/subcategories`

```javascript
// GET http://localhost:3000/v1/categories/cat1/subcategories

response = {
  "links": {
    "self": "http://localhost:3000/v1/categories/cat1/subcategories"
  },
  "data": [{
    "type": "categories", "id": "cat1-subcat1"
  }]
}
```

#### Get category information including products
`GET /v1/categories/{category id}?include=products`

```javascript
// GET http://localhost:3000/v1/categories/cat1?include=products

response = {
  "links": {"self": "http://localhost:3000/v1/categories/cat1?include=products"},
  "data": {/* THE SAME OBJECT AS LISTED IN "GET CATEGORY INFORMATION" SECTION */},
  "included": [{ 
    /* THE SAME OBJECT AS LISTED IN "GET PRODUCT INFORMATION" SECTION */
    "id": "product1",
    "type": "products",
    "attributes": {
      "name": "Product #1",
      "description": "Description for the product",
      "price": {"currency": "USD", "value": 1.99, "format": "$[[value]]"}
    },
    "links": {"self": "http://localhost:3000/v1/products/product1"},
    "relationships": {
      "categories": {
        "data": [{"type": "categories", "id": "cat1"}],
        "links": {
          "related": "http://localhost:3000/v1/products/product1/categories",
          "self": "http://localhost:3000/v1/products/product1/relationships/categories"
        }
      }
    }
  }]
}
```

### Product subsystem
#### Get all products
`GET /v1/products`

```javascript
// GET /v1/products

response = {
  "links": {
    "self": "http://localhost:3000/v1/products"
  }
  ,
  "data": [
    {
      "id": "product1",
      "type": "products",
      "attributes": {/* SKIPPED. See "Get product information" for full object */},
      "links": {"self": "http://localhost:3000/v1/products/product1"},
      "relationships": {/* SKIPPED. See "Get product information" for full object */}
    }, {
      "id": "product2",
      "type": "products",
      "attributes": {/* SKIPPED. See "Get product information" for full object */},
      "links": {"self": "http://localhost:3000/v1/products/product2"},
      "relationships": {/* SKIPPED. See "Get product information" for full object */}
    }, {
      "id": "product3",
      "type": "products",
      "attributes": {/* SKIPPED. See "Get product information" for full object */},
      "links": {"self": "http://localhost:3000/v1/products/product3"},
      "relationships": {/* SKIPPED. See "Get product information" for full object */}
    }
  ]
}
```

#### Get product information
`GET /v1/products/{pid}`

```javascript
// GET /v1/products/product1

response = {
  "links": {
    "self": "http://localhost:3000/v1/products/product1"
  },
  "data": {
    "id": "product1", 
    "type": "products", 
    "attributes": {/* SKIPPED */},
    "links": {
      "self": "http://localhost:3000/v1/products/product1"
    },
    "relationships": {
      "categories": {
        "data": [
          {
            "type": "categories", 
            "id": "cat1"
          }
        ], 
        "links": {
          "related": "http://localhost:3000/v1/products/product1/categories",
          "self": "http://localhost:3000/v1/products/product1/relationships/categories"
        }
      }
    }
  }
}
```

#### Get products for particular category
`GET /v1/products?filter[simple][categories]={category id}`

```javascript
// GET http://localhost:3000/v1/products?filter[simple][categories]=cat1

response = {
  "links": {"self": "http://localhost:3000/v1/products?filter[simple][categories]=cat1"},
  "data": [{ /* PRODUCT OBJECT */ }]
}
```