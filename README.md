# Vestu — E-Commerce Platform

> **Completed:** Second Semester, Third Year (Spring 2025)  
> **Status:** Archived time capsule — untouched, just pure nostalgia.

Our first full-stack web application. Learning **Node.js**, **Express**, and **MongoDB** from scratch, reverse-engineering how real marketplaces work, and building a platform where people can browse products, manage carts, place orders, and run an admin dashboard — all while figuring out JWT authentication, REST APIs, and Mongoose schemas for the first time.

Writing this README years later just to look back on those college days and give this little piece of history a proper home.

---

## Course Context

This was our **third year, second semester** project — the biggest jump yet. From static HTML to Access databases to Flutter, and now a full-stack Node.js app with a real API, authentication, and a cloud database.

We set out to reverse-engineer a marketplace: understand how listings, carts, checkout, user profiles, and admin panels fit together, then build our own from the ground up.

---

## About the Project

**Vestu** is a full-stack e-commerce web application built with **Node.js**, **Express.js**, **MongoDB**, and **vanilla JavaScript**. Users can browse products, filter by category, search, add items to cart, place orders, leave reviews, and manage their profiles. Admins get a protected dashboard for managing the product catalog and monitoring orders.

No frameworks on the frontend — just HTML, CSS, JavaScript, and a lot of late nights.

---

## Features

### Home Page & Navigation *(Nouran)*
- Featured products & hero section
- Category browsing & responsive navbar
- Footer with helpful links

### Product Listing & Search *(Menna)*
- Grid-based product catalog
- Category filters & keyword search
- Links to detailed product views

### Product Details *(Marvi)*
- Detailed product info: price, size, colors
- Add to cart functionality
- Review section

### Cart Functionality *(Shahd)*
- Add, update, and remove items
- Quantity, size, and color management
- Checkout shortcut

### User Authentication *(Abdo)*
- Register and login securely with JWT
- Access protected routes
- Session-based UI state

### Checkout System *(Malak)*
- Shipping and payment info collection
- Order submission

### Profile & Orders *(Merna)*
- Edit user details
- View order history and statuses

### Admin Dashboard *(Haggag)*
- Admin-only routes with middleware protection
- Product and order management

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | HTML, CSS, JavaScript (Vanilla) |
| **Backend** | Node.js, Express.js |
| **Auth** | JWT (JSON Web Tokens) + bcrypt |
| **Database** | MongoDB Atlas + Mongoose |

---

## Project Structure

```
/Vestu
├── BackEnd/
│   ├── controllers/        # Route logic (auth, cart, order, product, admin, category, user)
│   ├── middleware/          # Auth & admin middleware
│   ├── models/             # Mongoose schemas (User, Product, Cart, Order, Review, Category)
│   ├── routes/             # API route definitions
│   └── app.js              # Entry point
│
├── FrontEnd/
│   ├── images/             # Product & UI images
│   ├── admindashboard.html # Admin panel
│   ├── authP.html          # Login / Register
│   ├── cart.html           # Shopping cart
│   ├── checkout.html       # Checkout flow
│   ├── index.html          # Homepage
│   ├── product.html        # Single product view
│   ├── products.html       # Product listing
│   ├── profile.html        # User profile
│   ├── profile-styles.css  # Profile page styles
│   └── styles.css          # Main stylesheet
│
├── package.json
└── .env                    # Environment variables (not committed)
```

---

## Running It Locally

1. Clone the repo and install dependencies:
   ```bash
   git clone https://github.com/3bdo-Gamal/Vestu.git
   cd Vestu
   npm install
   ```

2. Create a `.env` file in the root directory:
   ```env
   Mongo_URI=your_mongodb_connection_string
   JWT_SECRET=your_jwt_secret_key
   PORT=3000
   ```

3. Start the server:
   ```bash
   npm start
   ```

4. Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## API Endpoints

### Auth
- `POST /api/auth/register` — Register new user *(Abdo)*
- `POST /api/auth/login` — Authenticate user *(Abdo)*

### User
- `GET /api/user/profile` — Get user info *(Merna)*
- `PUT /api/user/profile` — Update profile *(Merna)*

### Products
- `GET /api/products` — Get all products *(Menna)*
- `GET /api/products/:id` — Product by ID *(Marvi)*
- `POST /api/products/:id/reviews` — Add review *(Marvi)*

### Cart
- `GET /api/cart` — View cart *(Shahd)*
- `POST /api/cart` — Add to cart *(Shahd)*
- `PUT /api/cart/:itemId` — Update cart item *(Shahd)*
- `DELETE /api/cart/:itemId` — Remove item *(Shahd)*

### Orders
- `POST /api/orders` — Place order *(Malak)*
- `GET /api/orders/user` — User orders *(Merna)*

### Admin
- `GET /api/admin/products` — View all products *(Haggag)*
- `POST /api/admin/products` — Add new product *(Haggag)*
- `PUT /api/admin/products/:id` — Update product *(Haggag)*
- `DELETE /api/admin/products/:id` — Delete product *(Haggag)*

---

## Data Models

| Model | Key Fields |
|---|---|
| **User** | username, email, password, cart, orders |
| **Product** | name, description, price, category, images, reviews |
| **Cart** | productId, quantity, size, color |
| **Order** | userId, products, shippingAddress, paymentMethod, paymentId, status |
| **Review** | userId, rating, comment, createdAt |
| **Category** | name |

---

## The Team

| Name | Responsibility |
|---|---|
| **Abdelrahman Gamal** | User Authentication |
| **Malak Matter** | Checkout Flow |
| **Marvi Atef** | Product Details |
| **Menna Ramadan** | Product Listing & Search |
| **Merna Elia** | Profile & Orders |
| **Mohamed Haggag** *(Leader)* | Admin Dashboard & Project Lead |
| **Nouran Mohamed** | Home Page & Navigation |
| **Shahd Mostafa** | Cart Functionality |

---

*Second semester, third year, 2025 — First full-stack app, REST APIs, and great vibes.* 🛒
