# API Documentation - ShopHub E-Commerce

## Base URL
```
http://localhost:8000/api
```

## Authentication
Most endpoints require user authentication. Authentication is handled via user login which returns user data stored in browser localStorage.

## Response Format
All endpoints return JSON responses.

### Success Response
```json
{
  "data": {},
  "message": "Success"
}
```

### Error Response
```json
{
  "error": "Error message",
  "detail": "Detailed error information"
}
```

---

## Endpoints

### 1. User Management

#### Register New User
```
POST /users/register/
```

**Request Body:**
```json
{
  "username": "john_doe",
  "email": "john@example.com",
  "first_name": "John",
  "last_name": "Doe",
  "password": "securepassword123",
  "password_confirm": "securepassword123"
}
```

**Response (201):**
```json
{
  "message": "User registered successfully"
}
```

**Errors:**
- 400: Passwords don't match, user already exists

---

#### Login User
```
POST /users/login/
```

**Request Body:**
```json
{
  "username": "john_doe",
  "password": "securepassword123"
}
```

**Response (200):**
```json
{
  "id": 1,
  "username": "john_doe",
  "email": "john@example.com",
  "first_name": "John",
  "last_name": "Doe",
  "message": "Login successful"
}
```

**Errors:**
- 400: Missing username or password
- 401: Invalid credentials
- 404: User not found

---

#### Get User Profile
```
GET /users/profile/
```

**Headers:**
```
Authentication: Bearer <user_id>
```

**Response (200):**
```json
{
  "id": 1,
  "username": "john_doe",
  "email": "john@example.com",
  "first_name": "John",
  "last_name": "Doe"
}
```

---

### 2. Products

#### List All Products
```
GET /products/
```

**Query Parameters:**
- `page` (optional): Page number for pagination (default: 1)
- `page_size` (optional): Items per page (default: 10)

**Response (200):**
```json
{
  "count": 50,
  "next": "http://localhost:8000/api/products/?page=2",
  "previous": null,
  "results": [
    {
      "id": 1,
      "name": "Laptop",
      "description": "High-performance laptop",
      "price": "999.99",
      "stock": 10,
      "image": "/media/products/laptop.jpg",
      "created_at": "2024-01-01T10:00:00Z"
    }
  ]
}
```

---

#### Get Product Details
```
GET /products/{id}/
```

**Response (200):**
```json
{
  "id": 1,
  "name": "Laptop",
  "description": "High-performance laptop for work and gaming",
  "price": "999.99",
  "stock": 10,
  "image": "/media/products/laptop.jpg",
  "created_at": "2024-01-01T10:00:00Z"
}
```

**Errors:**
- 404: Product not found

---

### 3. Shopping Cart

#### Get User's Cart
```
GET /cart/get_cart/
```

**Headers:**
```
Authentication: Bearer <user_id>
```

**Response (200):**
```json
{
  "id": 1,
  "items": [
    {
      "id": 1,
      "product": {
        "id": 1,
        "name": "Laptop",
        "description": "High-performance laptop",
        "price": "999.99",
        "stock": 10,
        "image": "/media/products/laptop.jpg",
        "created_at": "2024-01-01T10:00:00Z"
      },
      "quantity": 1,
      "subtotal": "999.99"
    }
  ],
  "total": "999.99",
  "created_at": "2024-01-01T10:00:00Z",
  "updated_at": "2024-01-01T11:00:00Z"
}
```

---

#### Add Item to Cart
```
POST /cart/add_to_cart/
```

**Headers:**
```
Authentication: Bearer <user_id>
```

**Request Body:**
```json
{
  "product_id": 1,
  "quantity": 2
}
```

**Response (200):**
```json
{
  "id": 1,
  "items": [...],
  "total": "1999.98",
  "created_at": "2024-01-01T10:00:00Z",
  "updated_at": "2024-01-01T12:00:00Z"
}
```

**Errors:**
- 404: Product not found
- 400: Insufficient stock

---

#### Update Cart Item Quantity
```
POST /cart/update_cart_item/
```

**Headers:**
```
Authentication: Bearer <user_id>
```

**Request Body:**
```json
{
  "cart_item_id": 1,
  "quantity": 3
}
```

**Response (200):** Updated cart object

**Errors:**
- 404: Cart item not found
- 400: Insufficient stock

---

#### Remove Item from Cart
```
POST /cart/remove_from_cart/
```

**Headers:**
```
Authentication: Bearer <user_id>
```

**Request Body:**
```json
{
  "cart_item_id": 1
}
```

**Response (200):** Updated cart object

**Errors:**
- 404: Cart item not found

---

#### Clear Entire Cart
```
POST /cart/clear_cart/
```

**Headers:**
```
Authentication: Bearer <user_id>
```

**Response (200):**
```json
{
  "id": 1,
  "items": [],
  "total": "0.00",
  "created_at": "2024-01-01T10:00:00Z",
  "updated_at": "2024-01-01T13:00:00Z"
}
```

---

### 4. Orders

#### Get User's Orders
```
GET /orders/get_orders/
```

**Headers:**
```
Authentication: Bearer <user_id>
```

**Response (200):**
```json
{
  "count": 5,
  "results": [
    {
      "id": 1,
      "user": {
        "id": 1,
        "username": "john_doe",
        "email": "john@example.com",
        "first_name": "John",
        "last_name": "Doe"
      },
      "status": "delivered",
      "items": [
        {
          "id": 1,
          "product": {...},
          "quantity": 2,
          "price": "999.99",
          "subtotal": "1999.98"
        }
      ],
      "total_amount": "1999.98",
      "shipping_address": "123 Main St",
      "shipping_city": "New York",
      "shipping_zip": "10001",
      "created_at": "2024-01-01T10:00:00Z",
      "updated_at": "2024-01-05T15:00:00Z"
    }
  ]
}
```

---

#### Create New Order
```
POST /orders/create_order/
```

**Headers:**
```
Authentication: Bearer <user_id>
```

**Request Body:**
```json
{
  "shipping_address": "123 Main St",
  "shipping_city": "New York",
  "shipping_zip": "10001"
}
```

**Response (201):**
```json
{
  "id": 2,
  "user": {...},
  "status": "pending",
  "items": [
    {
      "id": 1,
      "product": {...},
      "quantity": 1,
      "price": "999.99",
      "subtotal": "999.99"
    }
  ],
  "total_amount": "999.99",
  "shipping_address": "123 Main St",
  "shipping_city": "New York",
  "shipping_zip": "10001",
  "created_at": "2024-01-10T14:00:00Z",
  "updated_at": "2024-01-10T14:00:00Z"
}
```

**Errors:**
- 400: Cart is empty, missing shipping information

---

#### Get Order Details
```
GET /orders/get_order_detail/?order_id={id}
```

**Headers:**
```
Authentication: Bearer <user_id>
```

**Response (200):** Order object (see Create Order response)

**Errors:**
- 404: Order not found

---

## Order Status Values

- `pending` - Order placed, awaiting processing
- `processing` - Order is being prepared
- `shipped` - Order has been shipped
- `delivered` - Order has been delivered
- `cancelled` - Order has been cancelled

---

## Error Codes

| Code | Meaning |
|------|---------|
| 200 | OK - Request successful |
| 201 | Created - Resource created successfully |
| 400 | Bad Request - Invalid parameters |
| 401 | Unauthorized - Authentication required |
| 404 | Not Found - Resource not found |
| 500 | Server Error - Internal server error |

---

## Rate Limiting

Currently, no rate limiting is implemented. For production, implement rate limiting to prevent abuse.

---

## CORS

The API accepts requests from:
- http://localhost:3000
- http://localhost:8000
- http://127.0.0.1:8000

---

## Authentication Notes

- Authentication is simple user ID-based (for demo purposes)
- In production, implement JWT (JSON Web Tokens) or OAuth 2.0
- Always use HTTPS in production
- Never expose sensitive data in URLs
- Implement token expiration for security

---

## Example Client Code

### JavaScript/Fetch

```javascript
// Login
const loginResponse = await fetch('http://localhost:8000/api/users/login/', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    username: 'john_doe',
    password: 'securepassword123'
  })
});
const user = await loginResponse.json();
localStorage.setItem('user', JSON.stringify(user));

// Add to cart
const cartResponse = await fetch('http://localhost:8000/api/cart/add_to_cart/', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${user.id}`
  },
  body: JSON.stringify({
    product_id: 1,
    quantity: 2
  })
});
const updatedCart = await cartResponse.json();
console.log(updatedCart);
```

---

## Pagination

List endpoints support pagination with the following parameters:
- `page`: Page number (1-indexed)
- `page_size`: Items per page

Example:
```
GET /products/?page=2&page_size=20
```

Response includes:
- `count`: Total number of items
- `next`: URL to next page
- `previous`: URL to previous page
- `results`: Array of items

---

## Testing API Endpoints

### Using cURL

```bash
# Get all products
curl http://localhost:8000/api/products/

# Login
curl -X POST http://localhost:8000/api/users/login/ \
  -H "Content-Type: application/json" \
  -d '{"username":"john_doe","password":"securepassword123"}'

# Add to cart (requires authentication)
curl -X POST http://localhost:8000/api/cart/add_to_cart/ \
  -H "Content-Type: application/json" \
  -d '{"product_id":1,"quantity":2}' \
  -H "Authorization: Bearer 1"
```

### Using Postman

1. Import requests from API endpoints above
2. Set base URL to `http://localhost:8000/api`
3. Use `Authorization` header for authenticated requests
4. Set body to raw JSON format

---

## Future Enhancements

- JWT authentication
- OAuth 2.0 support
- API versioning
- Webhook support
- Rate limiting
- Request logging
- Caching strategy
- GraphQL endpoint
- API key management
