# Product Catalog REST API

## Setup Instructions

1. **Configure Database**
   Edit `.env` file with your database credentials:
   ```
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=your_database_name
   DB_USERNAME=your_username
   DB_PASSWORD=your_password
   ```

2. **Run Migrations**
   ```bash
   php artisan migrate
   ```

3. **Start Development Server**
   ```bash
   php artisan serve
   ```

## API Endpoints

All endpoints are prefixed with `/api` and return JSON responses.

### 1. List All Products
- **URL:** `GET /api/products`
- **Success Response:** 200 OK
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "name": "Product Name",
      "description": "Product description",
      "price": "99.99",
      "stock": 50,
      "created_at": "2025-11-23T10:00:00.000000Z",
      "updated_at": "2025-11-23T10:00:00.000000Z"
    }
  ]
}
```

### 2. Get Single Product
- **URL:** `GET /api/products/{id}`
- **Success Response:** 200 OK
- **Error Response:** 404 Not Found
```json
{
  "success": false,
  "message": "Product not found"
}
```

### 3. Create New Product
- **URL:** `POST /api/products`
- **Headers:** `Content-Type: application/json`
- **Body:**
```json
{
  "name": "New Product",
  "description": "Product description (optional)",
  "price": 99.99,
  "stock": 100
}
```
- **Success Response:** 201 Created
```json
{
  "success": true,
  "message": "Product created successfully",
  "data": {
    "id": 1,
    "name": "New Product",
    "description": "Product description",
    "price": "99.99",
    "stock": 100,
    "created_at": "2025-11-23T10:00:00.000000Z",
    "updated_at": "2025-11-23T10:00:00.000000Z"
  }
}
```
- **Validation Error Response:** 422 Unprocessable Entity

### 4. Update Product
- **URL:** `PUT /api/products/{id}`
- **Headers:** `Content-Type: application/json`
- **Body:** (all fields optional)
```json
{
  "name": "Updated Product Name",
  "description": "Updated description",
  "price": 149.99,
  "stock": 75
}
```
- **Success Response:** 200 OK
```json
{
  "success": true,
  "message": "Product updated successfully",
  "data": {
    "id": 1,
    "name": "Updated Product Name",
    "description": "Updated description",
    "price": "149.99",
    "stock": 75,
    "created_at": "2025-11-23T10:00:00.000000Z",
    "updated_at": "2025-11-23T10:30:00.000000Z"
  }
}
```
- **Error Response:** 404 Not Found

### 5. Delete Product
- **URL:** `DELETE /api/products/{id}`
- **Success Response:** 200 OK
```json
{
  "success": true,
  "message": "Product deleted successfully"
}
```
- **Error Response:** 404 Not Found

## Testing Examples (cURL)

### List all products
```bash
curl http://localhost:8000/api/products
```

### Get single product
```bash
curl http://localhost:8000/api/products/1
```

### Create product
```bash
curl -X POST http://localhost:8000/api/products \
  -H "Content-Type: application/json" \
  -d "{\"name\":\"Laptop\",\"description\":\"High-performance laptop\",\"price\":999.99,\"stock\":20}"
```

### Update product
```bash
curl -X PUT http://localhost:8000/api/products/1 \
  -H "Content-Type: application/json" \
  -d "{\"price\":899.99,\"stock\":25}"
```

### Delete product
```bash
curl -X DELETE http://localhost:8000/api/products/1
```

## HTTP Status Codes Used

- **200 OK** - Successful GET, PUT, DELETE requests
- **201 Created** - Successful POST request
- **404 Not Found** - Resource not found
- **422 Unprocessable Entity** - Validation errors

## Validation Rules

- **name**: Required, string, max 255 characters
- **description**: Optional, string
- **price**: Required, numeric, minimum 0
- **stock**: Required, integer, minimum 0
