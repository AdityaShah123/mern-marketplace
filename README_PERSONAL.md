# MERN Stack E-Commerce Platform

A full-stack e-commerce application built with the MERN stack (MongoDB, Express, React, Node.js). This project showcases comprehensive development of a production-ready online shopping platform with user authentication, product catalog, shopping cart, and payment processing.

## Project Overview

A complete e-commerce solution demonstrating:
- **User Authentication** with secure JWT token management
- **Product Catalog** with filtering, sorting, and search
- **Shopping Cart** with persistent storage
- **Order Management** with tracking and history
- **Payment Integration** with Stripe
- **Admin Dashboard** for product and order management
- **Responsive UI** optimized for all devices
- **RESTful API** with comprehensive endpoints

## Features Implemented

- User registration and authentication  
- Product browsing and detailed product views  
- Advanced search and filtering functionality  
- Shopping cart management  
- Order creation and checkout process  
- Stripe payment gateway integration  
- Order history and tracking  
- User profile management  
- Admin panel for inventory management  
- Product review and rating system  
- Wishlist functionality  
- Email notifications  

## Technical Stack

**Frontend:**
- React.JS - UI framework
- Redux/Redux Toolkit - State management
- Material-UI/Bootstrap - Component library
- Axios - HTTP client
- Responsive design patterns

**Backend:**
- Node.js - Runtime environment
- Express.js - Web framework
- MongoDB - NoSQL database
- Mongoose - ODM library
- JWT - Authentication

**Additional Technologies:**
- Stripe API - Payment processing
- Nodemailer - Email service
- Bcrypt - Password hashing
- CORS - Cross-origin requests
- Environment configuration

## Architecture

### Frontend Structure
```
src/
├── components/     # Reusable React components
├── pages/          # Page components
├── redux/          # State management
├── services/       # API calls
├── hooks/          # Custom hooks
└── utils/          # Helper functions
```

### Backend Structure
```
backend/
├── routes/         # API endpoints
├── controllers/    # Business logic
├── models/         # Database schemas
├── middleware/     # Authentication, validation
├── config/         # Configuration files
└── utils/          # Helper functions
```

## What I Learned

- Full-stack JavaScript development
- React component architecture and hooks
- State management with Redux
- Express.js server development
- MongoDB database design
- RESTful API principles and best practices
- JWT authentication and authorization
- Payment gateway integration
- Frontend-backend communication
- Responsive web design
- Error handling and validation
- Environment configuration management

## My Contributions

- Complete frontend application with React
- Redux store setup and management
- Backend server with Express
- MongoDB database schema design
- User authentication system
- Product management modules
- Shopping cart implementation
- Order processing workflow
- Stripe payment integration
- Admin dashboard
- API endpoint development
- Error handling throughout stack
- Security implementations

## Key API Endpoints

```
Authentication:
POST   /api/auth/register
POST   /api/auth/login
POST   /api/auth/logout

Products:
GET    /api/products
GET    /api/products/:id
POST   /api/products (admin)
PUT    /api/products/:id (admin)
DELETE /api/products/:id (admin)

Orders:
POST   /api/orders
GET    /api/orders/:id
GET    /api/myorders
PUT    /api/orders/:id/pay

Users:
GET    /api/users/:id
PUT    /api/users/:id
GET    /api/users (admin)
```

## Installation & Setup

```bash
# Install backend dependencies
cd backend
npm install

# Install frontend dependencies
cd frontend
npm install

# Set up environment variables in backend/config/.env
PORT=your_port
DB_URI=your_mongodb_uri
JWT_SECRET=your_secret_key
STRIPE_API_KEY=your_stripe_key
STRIPE_SECRET_KEY=your_stripe_secret
```

## Running the Application

```bash
# Start backend (from backend directory)
npm start

# Start frontend (from frontend directory)
npm start
```

## Real-World Applications

- Independent e-commerce stores
- Multi-vendor marketplaces
- B2C retail platforms
- Product discovery services
- Inventory management systems

## Security Implementations

- Password hashing with Bcrypt
- JWT for stateless authentication
- CORS configuration for API security
- Input validation and sanitization
- Secure payment processing
- Environment variable management

