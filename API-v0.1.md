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

#### Get products for category
`GET /v1/categories/{category id}/products`

```javascript
// GET http://localhost:3000/v1/categories/cat1/products

response = {
  "links": {
    "self": "http://localhost:3000/v1/categories/cat1-subcat1/products"
  },
  "data": [
    {
      "type": "products", 
      "id": "product2"
    }, {
      "type": "products", 
      "id": "product3"
    }
  ]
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
  }
  ,
  "data": {
    "id": "product1", "type": "products", "attributes": {/* SKIPPED FOR NOW */}
    }
    ,
    "links": {
      "self": "http://localhost:3000/v1/products/product1"
    }
    ,
    "relationships": {
      "categories": {
        "data": [
          {
            "type": "categories", 
            "id": "cat1"
            /* TODO?: add links object with self: http://localhost:3000/v1/categories/cat1 */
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
