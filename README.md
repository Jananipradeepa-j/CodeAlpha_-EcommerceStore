# ShopHub E-Commerce Site

A complete e-commerce platform built with Django backend and vanilla HTML/CSS/JavaScript frontend.

## Features

✅ **User Management**
- User registration and login
- User authentication
- Profile management

✅ **Product Catalog**
- Product listings with pagination
- Product details page
- Stock management
- Product search and filtering

✅ **Shopping Cart**
- Add/remove items from cart
- Update item quantities
- Real-time cart count updates
- Cart persistence

✅ **Order Processing**
- Checkout with shipping information
- Order creation and management
- Order history
- Order status tracking

✅ **Responsive Design**
- Mobile-friendly interface
- Clean and intuitive UI
- Modern styling

## Project Structure

```
ecommerce-site/
├── backend/
│   ├── manage.py
│   ├── requirements.txt
│   ├── db.sqlite3
│   ├── ecommerce/
│   │   ├── __init__.py
│   │   ├── settings.py
│   │   ├── urls.py
│   │   └── wsgi.py
│   └── store/
│       ├── __init__.py
│       ├── admin.py
│       ├── apps.py
│       ├── models.py
│       ├── serializers.py
│       ├── views.py
│       ├── urls.py
│       └── migrations/
└── frontend/
    ├── index.html
    ├── product-detail.html
    ├── cart.html
    ├── checkout.html
    ├── orders.html
    ├── login.html
    ├── register.html
    ├── order-confirmation.html
    ├── css/
    │   └── style.css
    └── js/
        ├── config.js
        ├── auth.js
        ├── product.js
        ├── product-detail.js
        ├── cart.js
        ├── login.js
        ├── register.js
        ├── checkout.js
        └── orders.js
```

## Installation & Setup

### Backend Setup

1. **Create a virtual environment:**
   ```bash
   cd backend
   python -m venv venv
   
   # Activate virtual environment
   # On Windows:
   venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Create database migrations:**
   ```bash
   python manage.py makemigrations store
   python manage.py migrate
   ```

4. **Create a superuser (admin):**
   ```bash
   python manage.py createsuperuser
   ```
   Follow the prompts to create an admin user.

5. **Add sample products (optional):**
   ```bash
   python manage.py shell
   ```
   Then run:
   ```python
   from store.models import Product
   
   products = [
       Product(name="Laptop", description="High-performance laptop", price=999.99, stock=10),
       Product(name="Wireless Mouse", description="Ergonomic wireless mouse", price=29.99, stock=50),
       Product(name="USB-C Cable", description="Fast charging USB-C cable", price=12.99, stock=100),
       Product(name="Monitor", description="4K Ultra HD Monitor", price=399.99, stock=15),
       Product(name="Keyboard", description="Mechanical gaming keyboard", price=89.99, stock=25),
   ]
   
   for product in products:
       product.save()
   
   exit()
   ```

6. **Run the development server:**
   ```bash
   python manage.py runserver
   ```
   The backend will be available at `http://localhost:8000`

   Admin panel: `http://localhost:8000/admin`

### Frontend Setup

1. **Open a terminal in the frontend directory:**
   ```bash
   cd frontend
   ```

2. **Start a simple HTTP server:**
   
   **Option 1: Using Python 3**
   ```bash
   python -m http.server 8001
   ```
   
   **Option 2: Using Python 2**
   ```bash
   python -m SimpleHTTPServer 8001
   ```
   
   **Option 3: Using Node.js (if installed)**
   ```bash
   npx http-server -p 8001
   ```

3. **Open your browser:**
   Navigate to `http://localhost:8001`

## API Endpoints

### Authentication
- `POST /api/users/register/` - Register new user
- `POST /api/users/login/` - Login user
- `GET /api/users/profile/` - Get current user profile

### Products
- `GET /api/products/` - List all products
- `GET /api/products/{id}/` - Get product details

### Cart
- `GET /api/cart/get_cart/` - Get user's cart
- `POST /api/cart/add_to_cart/` - Add item to cart
- `POST /api/cart/update_cart_item/` - Update cart item quantity
- `POST /api/cart/remove_from_cart/` - Remove item from cart
- `POST /api/cart/clear_cart/` - Clear entire cart

### Orders
- `GET /api/orders/get_orders/` - List user's orders
- `POST /api/orders/create_order/` - Create new order
- `GET /api/orders/get_order_detail/` - Get order details

## Usage

1. **Register/Login:**
   - Navigate to the Login page
   - Create a new account or login with existing credentials

2. **Browse Products:**
   - View all products on the home page
   - Click on a product to see details

3. **Shopping Cart:**
   - Click "Add to Cart" to add products
   - View and manage cart items

4. **Checkout:**
   - Go to cart and click "Proceed to Checkout"
   - Fill in shipping information
   - Review order and confirm

5. **View Orders:**
   - Navigate to "Orders" page to view order history
   - See order status and details

## Database Models

### User
- Uses Django's built-in User model
- Extended with authentication and profile functionality

### Product
- `name` - Product name
- `description` - Product description
- `price` - Product price
- `stock` - Available stock quantity
- `image` - Product image
- `created_at` - Creation timestamp
- `updated_at` - Last update timestamp

### Cart
- `user` - Foreign key to User
- `created_at` - Creation timestamp
- `updated_at` - Last update timestamp

### CartItem
- `cart` - Foreign key to Cart
- `product` - Foreign key to Product
- `quantity` - Item quantity

### Order
- `user` - Foreign key to User
- `status` - Order status (pending, processing, shipped, delivered, cancelled)
- `total_amount` - Order total
- `shipping_address` - Shipping address
- `shipping_city` - Shipping city
- `shipping_zip` - Shipping ZIP code
- `created_at` - Creation timestamp
- `updated_at` - Last update timestamp

### OrderItem
- `order` - Foreign key to Order
- `product` - Foreign key to Product
- `quantity` - Item quantity
- `price` - Item price at time of order

## Customization

### Styling
- Modify `frontend/css/style.css` to change colors, fonts, and layout

### Backend Configuration
- Edit `backend/ecommerce/settings.py` for Django settings
- Add environment variables for sensitive data (in production)

### API Configuration
- Update `frontend/js/config.js` to change API base URL

## Security Notes

⚠️ **For Production:**
1. Change `SECRET_KEY` in settings.py
2. Set `DEBUG = False`
3. Use HTTPS
4. Use environment variables for sensitive data
5. Set up proper CORS configuration
6. Use a production-grade database (PostgreSQL)
7. Implement proper authentication (JWT, OAuth)
8. Add CSRF protection
9. Implement rate limiting
10. Set up error logging and monitoring

## Troubleshooting

### CORS Errors
- Ensure backend server is running on `http://localhost:8000`
- Check `CORS_ALLOWED_ORIGINS` in `settings.py`

### Cart Not Loading
- Clear browser cache
- Check browser console for errors
- Ensure user is logged in

### Products Not Displaying
- Verify products exist in admin panel
- Check network tab in browser dev tools
- Ensure backend server is running

## Future Enhancements

- Payment gateway integration (Stripe, PayPal)
- Email notifications
- Product reviews and ratings
- Search and advanced filtering
- Wishlist feature
- Admin dashboard
- Inventory management
- Order tracking
- Email verification
- Two-factor authentication

## License

This project is open source and available under the MIT License.

## Support

For issues or questions, please create an issue or contact support.
