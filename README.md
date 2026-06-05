# AgroCraft - Farmer to Customer Marketplace Platform

A complete full-stack web application that connects farmers directly to customers, eliminating middlemen and ensuring fair pricing for both parties.

## 🌾 Project Overview

AgroCraft is a comprehensive marketplace platform with three main modules:
- **Farmer Module**: Manage products, track orders, and earnings
- **Customer Module**: Browse products, manage cart, and track orders
- **Admin Module**: Manage users, products, and orders

## 🛠️ Tech Stack

### Frontend
- **React 18** - UI library
- **Vite** - Build tool and dev server
- **React Router DOM** - Client-side routing
- **Axios** - HTTP client
- **Tailwind CSS** - Styling
- **React Hot Toast** - Notifications
- **React Icons** - Icon library

### Backend
- **Node.js** - Runtime
- **Express.js** - Web framework
- **MongoDB** - Database
- **Mongoose** - ODM
- **JWT** - Authentication
- **bcryptjs** - Password hashing
- **Multer** - File uploads
- **CORS** - Cross-origin requests

## 📁 Project Structure

```
AgroCraft/
├── server/
│   ├── models/
│   │   ├── Farmer.js
│   │   ├── Customer.js
│   │   ├── Product.js
│   │   ├── Order.js
│   │   ├── Cart.js
│   │   ├── Review.js
│   │   └── Admin.js
│   ├── controllers/
│   │   ├── farmerController.js
│   │   ├── customerController.js
│   │   ├── productController.js
│   │   ├── orderController.js
│   │   ├── cartController.js
│   │   ├── adminController.js
│   │   └── publicController.js
│   ├── routes/
│   │   ├── farmerRoutes.js
│   │   ├── customerRoutes.js
│   │   ├── adminRoutes.js
│   │   └── publicRoutes.js
│   ├── middleware/
│   │   ├── auth.js
│   │   └── multer.js
│   ├── config/
│   │   ├── db.js
│   │   └── jwt.js
│   ├── uploads/ (for product images)
│   ├── server.js
│   ├── .env
│   └── package.json
│
└── client/
    ├── src/
    │   ├── components/
    │   │   ├── Navbar.jsx
    │   │   └── Footer.jsx
    │   ├── pages/
    │   │   ├── Home.jsx
    │   │   ├── About.jsx
    │   │   ├── Contact.jsx
    │   │   ├── auth/
    │   │   │   ├── Login.jsx
    │   │   │   └── Register.jsx
    │   │   ├── farmer/
    │   │   │   ├── Dashboard.jsx
    │   │   │   ├── AddProduct.jsx
    │   │   │   ├── Products.jsx
    │   │   │   ├── OrderManagement.jsx
    │   │   │   └── Profile.jsx
    │   │   ├── customer/
    │   │   │   ├── Dashboard.jsx
    │   │   │   ├── Products.jsx
    │   │   │   ├── Cart.jsx
    │   │   │   ├── Checkout.jsx
    │   │   │   ├── OrderTracking.jsx
    │   │   │   └── Profile.jsx
    │   │   └── admin/
    │   │       ├── Dashboard.jsx
    │   │       ├── Users.jsx
    │   │       ├── Products.jsx
    │   │       └── Orders.jsx
    │   ├── context/
    │   │   ├── AuthContext.jsx
    │   │   └── CartContext.jsx
    │   ├── services/
    │   │   └── api.js
    │   ├── App.jsx
    │   ├── main.jsx
    │   ├── index.css
    │   └── app.jsx
    ├── index.html
    ├── vite.config.js
    ├── tailwind.config.js
    ├── .env
    └── package.json
```

## 🚀 Installation & Setup

### Prerequisites
- Node.js (v14+)
- MongoDB running locally or MongoDB Atlas connection string
- npm or yarn package manager

### Backend Setup

1. Navigate to server directory:
```bash
cd server
```

2. Install dependencies:
```bash
npm install
```

3. Create `.env` file with the following:
```env
MONGO_URI=mongodb://localhost:27017/agrocraft
JWT_SECRET=your_jwt_secret_key_here_change_in_production
PORT=5000
NODE_ENV=development
MULTER_UPLOAD_PATH=./uploads
```

4. Start the backend server:
```bash
npm run dev
```

The backend will run on `http://localhost:5000`

### Frontend Setup

1. Navigate to client directory:
```bash
cd client
```

2. Install dependencies:
```bash
npm install
```

3. Create `.env` file:
```env
VITE_API_BASE_URL=http://localhost:5000/api
```

4. Start the development server:
```bash
npm run dev
```

The frontend will run on `http://localhost:3000`

## 🔑 API Endpoints

### Farmer Routes `/api/farmer`
- `POST /register` - Register new farmer
- `POST /login` - Farmer login
- `GET /profile` - Get farmer profile
- `PUT /profile` - Update farmer profile
- `GET /dashboard` - Get dashboard stats
- `POST /product/add` - Add product
- `GET /products` - Get all farmer's products
- `GET /product/:id` - Get single product
- `PUT /product/:id` - Update product
- `DELETE /product/:id` - Delete product
- `GET /orders` - Get all orders
- `PUT /order/:id/status` - Update order status

### Customer Routes `/api/customer`
- `POST /register` - Register new customer
- `POST /login` - Customer login
- `GET /profile` - Get customer profile
- `PUT /profile` - Update customer profile
- `POST /cart/add` - Add to cart
- `GET /cart` - Get cart
- `PUT /cart/update` - Update cart quantity
- `POST /cart/remove` - Remove from cart
- `POST /cart/clear` - Clear cart
- `POST /order/create` - Create order
- `GET /orders` - Get customer orders
- `GET /order/:id` - Get single order
- `PUT /order/:id/cancel` - Cancel order

### Admin Routes `/api/admin`
- `POST /login` - Admin login
- `GET /dashboard` - Get admin dashboard stats
- `GET /farmers` - Get all farmers
- `PUT /farmer/:id/approve` - Approve farmer
- `DELETE /farmer/:id` - Remove farmer
- `GET /customers` - Get all customers
- `DELETE /customer/:id` - Remove customer
- `GET /products` - Get all products
- `DELETE /product/:id` - Remove product
- `GET /orders` - Get all orders

### Public Routes `/api/public`
- `GET /products` - Get all products (with filters)
- `GET /product/:id` - Get single product
- `GET /farmer/:farmerId/products` - Get farmer's products
- `POST /product/:id/review` - Add review

## 📋 Features

### Farmer Features
- ✅ Registration and authentication
- ✅ Product management (add, edit, delete)
- ✅ Dashboard with statistics
- ✅ Order management
- ✅ Order status tracking
- ✅ Profile management
- ✅ Product image uploads

### Customer Features
- ✅ Registration and authentication
- ✅ Browse and search products
- ✅ Filter by category and price
- ✅ Add to cart and manage cart
- ✅ Checkout with multiple delivery options
- ✅ Order tracking
- ✅ Payment method selection
- ✅ Order history

### Admin Features
- ✅ Dashboard with analytics
- ✅ User management (farmers and customers)
- ✅ Product management
- ✅ Order management
- ✅ Farmer verification/approval

## 🔐 Authentication

The application uses JWT (JSON Web Tokens) for authentication:
- Tokens are generated upon login
- Tokens are stored in localStorage
- Tokens are included in all authenticated requests
- Tokens expire after 30 days

## 🎨 UI Design

- Modern responsive design
- Green and white color palette (agricultural theme)
- Mobile-friendly interface
- Smooth animations and transitions
- Toast notifications for user feedback
- Loading states and error handling

## 💾 Database Models

### Farmer
```javascript
{
  fullName, email, phone, password,
  village, district, farmingType,
  totalProducts, totalEarnings, totalOrders,
  rating, isVerified
}
```

### Customer
```javascript
{
  name, email, phone, password, address,
  city, state, zipCode,
  totalOrders, totalSpent
}
```

### Product
```javascript
{
  farmerId, farmerName, village,
  productName, category, description,
  price, quantity, harvestDate,
  productImage, stockStatus, rating,
  reviews, totalSold
}
```

### Order
```javascript
{
  customerId, farmerId, products,
  deliveryAddress, city, state, zipCode,
  pickupOption, totalAmount,
  paymentMethod, paymentStatus,
  orderStatus, statusHistory
}
```

## 🧪 Testing

### Sample Credentials

**Farmer Account:**
- Email: farmer@example.com
- Password: password123

**Customer Account:**
- Email: customer@example.com
- Password: password123

**Admin Account:**
- Email: admin@example.com
- Password: admin123

## 📝 Sample Dummy Data

You can create sample data through the API using Postman or similar tools:

1. Register multiple farmers with different products
2. Register multiple customers
3. Add products through farmer dashboard
4. Create orders as customer
5. Track orders in real-time

## 🚀 Deployment

### Backend Deployment (Heroku/Railway)
1. Push to GitHub
2. Connect to deployment platform
3. Set environment variables
4. Deploy

### Frontend Deployment (Vercel/Netlify)
1. Build: `npm run build`
2. Deploy build folder
3. Set API base URL for production

## 📚 API Documentation

Detailed API documentation with examples is available in the project.

## 🔧 Configuration

### Environment Variables

**Backend (.env)**
```
MONGO_URI=mongodb://localhost:27017/agrocraft
JWT_SECRET=your_jwt_secret_key
PORT=5000
NODE_ENV=development
```

**Frontend (.env)**
```
VITE_API_BASE_URL=http://localhost:5000/api
```

## 🐛 Troubleshooting

### MongoDB Connection Issues
- Ensure MongoDB is running: `mongod`
- Check MongoDB URI in .env
- Verify network connectivity

### CORS Errors
- Ensure CORS is enabled in Express server
- Check API base URL in frontend .env

### Image Upload Issues
- Ensure uploads folder exists
- Check Multer configuration
- Verify file permissions

## 📞 Support

For issues and questions, please create an issue in the repository.

## 📄 License

MIT License - feel free to use this project for personal or commercial purposes.

## 👨‍💻 Authors

AgroCraft Development Team

## 🙏 Acknowledgments

Built with modern web technologies and best practices for a scalable, production-ready marketplace platform.

---

**Happy Farming! 🌾**
