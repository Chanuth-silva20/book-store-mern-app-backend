# Book Store MERN Application

A full-stack web application for managing a bookstore built with the MERN stack (MongoDB, Express.js, React.js, Node.js). This application allows users to browse books, manage their cart, place orders, and provides admin functionality for book and order management.

## 🚀 Features

### User Features
- **Browse Books**: View all available books with detailed information
- **Single Book View**: Detailed view of individual books
- **User Authentication**: Login and registration system using Firebase
- **Shopping Cart**: Add books to cart and manage quantities
- **Order Management**: Place orders and view order history
- **Responsive Design**: Mobile-friendly interface built with Tailwind CSS

### Admin Features
- **Admin Dashboard**: Comprehensive admin panel with statistics
- **Book Management**: Add, edit, and delete books
- **Order Tracking**: View and manage customer orders
- **Revenue Analytics**: Visual charts showing sales data
- **User Management**: Manage user accounts and permissions
- **Statistics Overview**: Total orders, sales, trending books data

## 🛠️ Tech Stack

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - Database with Mongoose ODM
- **JWT** - Authentication and authorization
- **bcrypt** - Password hashing
- **CORS** - Cross-origin resource sharing

### Frontend
- **React.js** - Frontend framework
- **Redux Toolkit** - State management
- **React Router** - Client-side routing
- **Tailwind CSS** - Styling framework
- **Firebase** - Authentication service
- **Chart.js** - Data visualization
- **Axios** - HTTP client
- **Vite** - Build tool and development server

## 📁 Project Structure

```
book-store-mern-app-backend/
├── api/                          # Backend application
│   ├── index.js                  # Main server file
│   ├── package.json              # Backend dependencies
│   └── src/
│       ├── books/                # Book-related functionality
│       │   ├── book.controller.js
│       │   ├── book.model.js
│       │   └── book.route.js
│       ├── orders/               # Order management
│       │   ├── order.controller.js
│       │   ├── order.model.js
│       │   └── order.route.js
│       ├── users/                # User authentication
│       │   ├── user.model.js
│       │   └── user.route.js
│       ├── stats/                # Admin statistics
│       │   └── admin.stats.js
│       └── middleware/           # Custom middleware
│           └── verifyAdminToken.js
├── frontend/                     # Frontend application
│   ├── package.json              # Frontend dependencies
│   ├── index.html                # Main HTML file
│   ├── vite.config.js            # Vite configuration
│   └── src/
│       ├── components/           # Reusable components
│       ├── pages/                # Page components
│       ├── redux/                # State management
│       ├── routers/              # Route configurations
│       ├── context/              # React contexts
│       ├── firebase/             # Firebase configuration
│       └── utils/                # Utility functions
└── README.md
```

## 🚀 Getting Started

### Prerequisites
- Node.js (v14 or higher)
- MongoDB
- Firebase account (for authentication)

### Environment Variables

Create a `.env` file in the `api` directory with the following variables:

```env
DB_URL=your_mongodb_connection_string
JWT_SECRET_KEY=your_jwt_secret_key
PORT=5000
```

Create a `.env` file in the `frontend` directory for Firebase configuration:

```env
VITE_FIREBASE_API_KEY=your_firebase_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_firebase_auth_domain
VITE_FIREBASE_PROJECT_ID=your_firebase_project_id
# ... other Firebase config variables
```

### Installation & Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd book-store-mern-app-backend
   ```

2. **Backend Setup**
   ```bash
   cd api
   npm install
   npm run start:dev
   ```

3. **Frontend Setup**
   ```bash
   cd frontend
   npm install
   npm run dev
   ```

4. **Access the Application**
   - Frontend: http://localhost:5173
   - Backend: http://localhost:5000

## 📚 API Endpoints

### Books
- `GET /api/books` - Get all books
- `GET /api/books/:id` - Get single book
- `POST /api/books/create-book` - Create new book (Admin only)
- `PUT /api/books/edit/:id` - Update book (Admin only)
- `DELETE /api/books/:id` - Delete book (Admin only)

### Orders
- `POST /api/orders` - Create new order
- `GET /api/orders/email/:email` - Get orders by user email

### Authentication
- `POST /api/auth/admin` - Admin login

### Admin Statistics
- `GET /api/admin` - Get admin dashboard statistics

## 🔐 Authentication

The application uses a hybrid authentication system:
- **Firebase Authentication** for user registration and login
- **JWT tokens** for admin authentication and API authorization
- **Role-based access control** for admin features

## 📊 Admin Dashboard Features

- **Revenue Chart**: Visual representation of monthly sales
- **Statistics Cards**: Quick overview of key metrics
- **Book Management**: CRUD operations for books
- **Order Management**: View and track customer orders
- **User Dashboard**: User-specific data and management

## 🎨 Frontend Features

- **Responsive Design**: Mobile-first approach with Tailwind CSS
- **Component-based Architecture**: Reusable React components
- **State Management**: Redux Toolkit for global state
- **Route Protection**: Private routes for authenticated users
- **Loading States**: User-friendly loading indicators
- **Error Handling**: Comprehensive error management

---

For any questions or support, please open an issue on the repository.
