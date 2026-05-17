# QUICK START GUIDE - ShopHub E-Commerce

## Prerequisites
- Python 3.8+
- A code editor or IDE
- A web browser
- Command line/terminal access

## Backend Setup (5 minutes)

### Windows:
1. Open terminal in `backend/` directory
2. Run `setup.bat`
3. Follow the prompts to create superuser
4. Run `python manage.py runserver`

### macOS/Linux:
1. Open terminal in `backend/` directory
2. Run `bash setup.sh`
3. Follow the prompts to create superuser
4. Run `python manage.py runserver`

### Manual Setup:
```bash
# Create virtual environment
python3 -m venv venv

# Activate it
# Windows: venv\Scripts\activate
# macOS/Linux: source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Create database
python manage.py makemigrations store
python manage.py migrate

# Create admin user
python manage.py createsuperuser

# Start server
python manage.py runserver
```

Backend runs on: http://localhost:8000
Admin panel: http://localhost:8000/admin

## Frontend Setup (2 minutes)

### Option 1: Using Python
```bash
cd frontend
python -m http.server 8001
```

### Option 2: Using Node.js
```bash
cd frontend
npx http-server -p 8001
```

Frontend runs on: http://localhost:8001

## First Time Usage

1. **Start Backend:**
   - Terminal 1: `cd backend && python manage.py runserver`

2. **Start Frontend:**
   - Terminal 2: `cd frontend && python -m http.server 8001`

3. **Open Browser:**
   - Go to http://localhost:8001

4. **Add Sample Products:**
   - Go to http://localhost:8000/admin
   - Login with superuser credentials
   - Click "Products"
   - Click "Add Product"
   - Fill in details and save

5. **Register Account:**
   - Click "Register" on the website
   - Fill in account details
   - Login with new account

6. **Start Shopping:**
   - Browse products
   - Add to cart
   - Checkout with shipping info
   - View orders

## Sample Products to Add

1. **Laptop**
   - Price: $999.99
   - Stock: 10
   - Description: High-performance laptop for work and gaming

2. **Wireless Mouse**
   - Price: $29.99
   - Stock: 50
   - Description: Ergonomic wireless mouse with 2.4GHz connection

3. **USB-C Cable**
   - Price: $12.99
   - Stock: 100
   - Description: Fast charging USB-C cable, supports 65W charging

4. **4K Monitor**
   - Price: $399.99
   - Stock: 15
   - Description: 4K Ultra HD Monitor with HDR support

5. **Mechanical Keyboard**
   - Price: $89.99
   - Stock: 25
   - Description: RGB Mechanical Gaming Keyboard

## Troubleshooting

### Port Already in Use
- Backend: Change port with `python manage.py runserver 8080`
- Frontend: Change port with `python -m http.server 8080`

### Module Not Found Error
- Ensure virtual environment is activated
- Run `pip install -r requirements.txt` again

### CORS Errors
- Check frontend URL in browser
- Verify backend is running on http://localhost:8000
- Restart both servers

### Products Not Showing
- Add products through admin panel
- Clear browser cache (Ctrl+Shift+Delete)
- Check browser console for errors

## Key Features to Try

✅ User Registration and Login
✅ Browse Products
✅ View Product Details
✅ Add Items to Cart
✅ Update Cart Quantities
✅ Proceed to Checkout
✅ Place Orders
✅ View Order History
✅ Admin Panel for Product Management

## Next Steps

1. Customize CSS in `frontend/css/style.css`
2. Add more products through admin panel
3. Customize product images
4. Deploy to production
5. Integrate payment gateway (Stripe, PayPal)
6. Add email notifications
7. Implement product search
8. Add reviews and ratings

## Production Checklist

- [ ] Change Django SECRET_KEY
- [ ] Set DEBUG = False
- [ ] Use PostgreSQL instead of SQLite
- [ ] Set up HTTPS/SSL
- [ ] Configure ALLOWED_HOSTS
- [ ] Set up environment variables
- [ ] Configure email backend
- [ ] Set up CDN for media files
- [ ] Add payment gateway
- [ ] Set up database backups
- [ ] Configure error logging
- [ ] Set up monitoring and alerts

## Support

For detailed documentation, see README.md
For API documentation, see backend/API_DOCS.md
