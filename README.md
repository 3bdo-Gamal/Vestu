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

## A Note on the Code

You'll find charming relics everywhere in this codebase — a `.env` file committed to the repo with the MongoDB password and a 500-character JWT secret right there for the world to see, `node_modules/` tracked in git because nobody thought to add a `.gitignore`, and an auth page called `authP.html` (nobody remembers what the P stands for).

The commit messages tell their own story: `Vestu`, `logInSuccess🐱‍💻`, `logToken&pageRightStart`, `pChanges`, `deletingOldFront`, `npm,express,bagrab a puch`, `ppcart`, `cartPage🛒`, `changeC`, and finally — the last commit on discussion day — just `"last"`. One PR branch is called `Mennaaaaaaaaaa`. Another is called `hagag`.

Inside the code, someone left an Arabic comment in the category controller saying `علشان اعمل تيست عليهااااااااا` ("so I can testttttttt it"), and in the product controller there's a block of commented-out code with the note `مين عمل كومنت لدول ؟؟؟` ("who commented these out???") — a question that was never answered.

The project itself lived across two different repos because somewhere along the way we decided to start fresh on a new one instead of continuing where we started. The frontend is served with `express.static` out of a folder literally called `FrontEnd/`, and the backend has seven controllers, seven route files, and two middleware files that were mostly written in a 48-hour sprint before the discussion day.

If you look at the git log, you'll see the whole team pushing commits at 2 AM, 3 AM, 5 AM — Abdo wiring up the cart at 2:11 AM, Merna finishing the checkout page at 11:55 AM on the last day, and the final `"last"` commit landing at 2:53 PM, just hours before we had to present.

None of it is meant to be refactored or cleaned up. It's a snapshot of our third year — our first full-stack app, our first real REST API, our first time dealing with JWT tokens and Mongoose schemas, pulling all-nighters to wire everything together, and having a great time doing it.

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
