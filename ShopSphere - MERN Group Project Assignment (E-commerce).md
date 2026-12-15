# ShopSphere - Multi-Vendor E-commerce Marketplace

MERN Stack Group Project Assignment (E-commerce Industry)

| Item | Details |
| --- | --- |
| Project type | Full Stack Web Application (MERN) |
| Category | E-commerce / Retail-Tech |
| Team size | 3 to 4 students |
| Duration | 4 weeks |
| Difficulty | Intermediate |
| Core scope | Only topics taught in class |
| Advanced features | Optional bonus. AI and research are allowed |

## 1. Project Overview

Imran runs a small shop that sells handmade bags and accessories. Today he takes orders on WhatsApp, writes them in a notebook and forgets to update stock. Twice last month he sold a bag that was already finished.

Kavya wants to buy a gift. She wants to see photos, compare prices, read reviews from real buyers, save items for later and know exactly when her parcel will arrive.

Your task is to build **ShopSphere**, a marketplace where many sellers sell and many customers buy. Sellers open a store, list products with photos, manage stock and process orders. Customers search products, fill a cart, check out with a saved address and track their orders. An admin approves sellers and keeps the marketplace clean.

Your goal is not just to finish a website. Your goal is to build a product that you can confidently demo in a placement interview and put on your resume.

## 2. Problems Your Application Must Solve

- Customers cannot easily search, filter and compare products.
- Sellers lose track of stock and sell products that are not available.
- Orders are managed in notebooks and chats, so status is never clear.
- Customers do not trust products without genuine reviews.
- Prices can be misused if the client is allowed to decide the price.
- Product photos and store logos are scattered and not stored properly.

## 3. Scope Rule (Please Read)

**Core requirements** (sections 4 to 10) use only what we have already covered in class:

- Route parameters, query parameters, pagination, sorting and search APIs
- MVC folder structure, middleware and error handling
- Authentication with bcrypt and JWT, role-based access
- Request validation
- File uploading with Multer and Cloudinary
- React with React Router, Axios and Context API

Core features are **mandatory**. No marks are given for bonus features if the core is incomplete.

**Advanced features** (section 15) are optional. You are free to use AI tools and do your own research to build them. This is where you can make your project stand out.

**Payments:** the core project has no real payment gateway. Use Cash on Delivery and a **Mock Online Payment** (a Pay Now button that simply marks the order as paid). A real test-mode gateway is an advanced feature.

All prices are in Indian Rupees.

## 4. User Roles and Permissions

| Feature | Customer | Seller | Admin |
| --- | --- | --- | --- |
| Register and login | Yes | Yes | Login only (created by seed script) |
| Browse, search and view products | Yes | Yes | Yes |
| Update own profile and photo | Yes | Yes | Yes |
| Manage addresses | Yes | No | No |
| Cart, wishlist and checkout | Yes | No | No |
| Place, view and cancel own orders | Yes | No | No |
| Review a purchased product | Yes | No | No |
| Create and edit own store | No | Yes | No |
| Add, edit and manage own products | No | Yes | No |
| View and process orders of own products | No | Yes | No |
| Approve sellers | No | No | Yes |
| Manage categories | No | No | Yes |
| Block users, disable any product | No | No | Yes |
| View platform statistics and all orders | No | No | Yes |

A user can choose Customer or Seller at registration. The Admin role must never be selectable from the registration form or API body.

## 5. Functional Requirements (Modules)

### Module 1: Authentication and Authorization

- Register with name, email, password and role (customer or seller).
- Login and receive a JWT. Get current user. Change password.
- Passwords hashed with bcrypt. Password must never appear in any response.
- `protect` middleware for login check and `authorize(...roles)` middleware for role check.
- Blocked users must not be able to login or use an old token.
- Rate limiting on login and register routes.
- Frontend: protected routes, role-based routes and navigation, auth persists after page refresh, auto logout on expired token.

### Module 2: Profile and Addresses

- Update name, phone and profile photo (image, Cloudinary). Old photo must be deleted from Cloudinary when replaced or removed.
- A customer can save multiple addresses (name, phone, address line, city, state, pincode).
- Exactly one address is the default. Customer can change the default. Deleting the default address makes another address the default.

### Module 3: Categories (Master Data)

- Admin can create, edit and delete categories (for example Fashion, Electronics, Home, Books).
- Public category list for filters and the product form.
- A category that has products cannot be deleted.

### Module 4: Seller Store and Approval

- A seller creates and edits **one store**: store name, description, contact email, city and logo (Cloudinary).
- A new seller is **Pending**. The admin can **Approve** or **Reject** the seller.
- Pending or rejected sellers can set up their store but cannot create products.
- Public store page showing the store details and its active products with pagination.

### Module 5: Product Management (Seller)

A product has: title, description, brand, category, price (MRP), discount percent, stock, tags, 1 to 5 images and active or inactive status. The final selling price is calculated as price minus discount.

- Seller can create, edit, activate or deactivate products and update stock.
- Seller can add more images and remove images (maximum 5, minimum 1). Removed images must be deleted from Cloudinary.
- My Products page with search, status filter, low stock filter (stock 5 or less) and pagination.
- Deleting a product follows business rule BR12.

### Module 6: Product Search and Discovery (Public)

The product listing API must support all of these together:

| Query param | Purpose |
| --- | --- |
| `q` | Search in title, brand and tags |
| `category` | Filter by category id |
| `brand` | Filter by brand |
| `minPrice`, `maxPrice` | Filter by final selling price |
| `minRating` | Minimum average rating |
| `inStock` | true to hide out-of-stock products |
| `seller` | Filter by store |
| `sort` | newest, price\_low, price\_high, rating, discount |
| `page`, `limit` | Pagination (limit capped at 50) |

Standard response format for every list API:

```json
{
  "success": true,
  "data": [],
  "pagination": { "page": 1, "limit": 12, "total": 96, "totalPages": 8, "hasNext": true, "hasPrev": false }
}
```

The public listing shows only active products of approved, non-blocked sellers.

### Module 7: Wishlist

- Customer can add and remove products from a wishlist.
- Wishlist page with pagination. A product that was deleted or disabled must not break the page.

### Module 8: Shopping Cart

- The cart is stored in the **database** (not only in the browser), so it stays after login on another device.
- Add a product with quantity. Adding the same product again increases its quantity.
- Update quantity, remove an item, clear the cart.
- The cart API returns every item with current price, current stock and a warning flag if the product became unavailable or the quantity is more than the stock, plus the cart total.
- The cart count must show in the navbar.

### Module 9: Checkout and Orders

**Checkout**

- Customer selects a saved address and a payment method (Cash on Delivery or Mock Online Payment) and places the order.
- The server re-checks every cart item (active, seller approved, stock available) and takes prices from the database, never from the client.
- If any item fails, no order is created and the response lists the problem items.
- The cart is split into **one order per seller** (like split shipments on big marketplaces). All orders from one checkout share a `checkoutId`.
- Each order stores a snapshot of items (name, image, price, quantity) and of the shipping address, so old orders never change when products or addresses change later.
- Stock is reduced when the order is placed.

```json
{
  "success": false,
  "message": "Some items cannot be ordered",
  "problems": [
    { "productId": "...", "title": "Leather Tote Bag", "reason": "Only 2 left in stock" }
  ]
}
```

**Customer side**

- My Orders with status filter, date sorting and pagination.
- Order detail with items, address, payment status and a status timeline.
- Cancel an order while it is Placed or Confirmed, with a reason.

**Seller side**

- Orders of own store with status filter, search by order number and pagination.
- Move the order forward: Confirmed, Shipped, Delivered. Cancel with a reason before it is shipped.

**Order status flow**

`Placed` -> `Confirmed` -> `Shipped` -> `Delivered`

`Placed` or `Confirmed` -> `Cancelled`

Delivered and Cancelled are final. Steps cannot be skipped. Every change is stored in a status history with date and who changed it.

**Payment status**

`Pending` -> `Paid` -> `Refunded`. Rules are in BR10.

### Module 10: Reviews and Ratings

- A customer can review a product only after receiving it (BR11): rating 1 to 5 and a comment.
- One review per customer per product. Customer can edit or delete their own review. Admin can delete any review.
- The product's average rating and review count update on every add, edit and delete.
- Public review list on the product page with pagination. Show a Verified Purchase tag.

### Module 11: Dashboards

All numbers must come from real database records. Hardcoded statistics will lose marks.

- **Customer account overview:** total orders, delivered, cancelled, items in cart, items in wishlist and the latest 3 orders.
- **Seller dashboard:** total products, active products, low-stock products, order counts by status, total revenue (sum of items total of Delivered orders) and the latest 5 orders.

### Module 12: Admin Panel

- Platform statistics: total users, customers, sellers, pending sellers, products, orders, orders by status and total sales value of Delivered orders.
- User management: list with search, role filter and pagination. Block and unblock users.
- Seller approval queue with approve and reject.
- Product moderation: list all products and disable any product.
- View all orders with filters (read only).

### Module 13: Quality and Security (applies to all modules)

- Request validation on every POST, PUT and PATCH route (express-validator, Joi or Zod).
- Centralised error handler. Correct HTTP status codes (400, 401, 403, 404, 409, 500).
- Invalid ObjectId and duplicate key errors must return a clean message, not a crash.
- Helmet, CORS configured for your frontend URL, and secrets only in `.env`.
- Frontend must show loading state, empty state, error message and success message on every page.
- Confirmation dialog before delete, remove and cancel actions.

## 6. Mandatory Business Rules

These are the heart of the project. Your viva will focus on them.

| No. | Rule |
| --- | --- |
| BR1 | Only Approved sellers can create products. Products of pending, rejected or blocked sellers are hidden and cannot be ordered. |
| BR2 | A seller can manage only their own products and orders. A customer can see only their own cart, addresses, wishlist and orders. Others must get 403. |
| BR3 | Only customers can use cart, wishlist, checkout and reviews. Sellers and admins cannot. A customer cannot create products or stores. |
| BR4 | Cart quantity can never be more than the available stock. The same product appears only once in a cart. |
| BR5 | At checkout, prices, discounts, stock and product status are read from the database. Any price sent by the client is ignored. If one item is invalid, nothing is ordered. |
| BR6 | Checkout creates one order per seller with a shared `checkoutId`. Items and the shipping address are stored as snapshots. |
| BR7 | Stock is reduced when the order is placed and is restored when the order is cancelled. Two customers must not be able to buy the last item together (overselling). |
| BR8 | Shipping fee is calculated on the server per order. If the items total is 500 or more, shipping is free, otherwise it is 40. Order total = items total + shipping fee. |
| BR9 | Order status moves only forward as described in Module 9. A customer can cancel only while Placed or Confirmed. A seller can cancel before Shipped, with a reason. Delivered and Cancelled are final. |
| BR10 | Cash on Delivery: payment is Pending and becomes Paid when the order is Delivered. Mock Online: payment is Paid at placement and becomes Refunded if the order is cancelled. |
| BR11 | A review is allowed only if the customer has a Delivered order that contains that product, and only once per product. Product rating is recalculated on every change. |
| BR12 | A product that has never been ordered can be deleted completely (images removed from Cloudinary, removed from carts and wishlists). A product that has orders is only archived (hidden), because old orders must stay valid. |
| BR13 | Price must be greater than 0, discount between 0 and 90 percent, stock a whole number 0 or more. A product needs at least 1 and at most 5 images. |
| BR14 | A customer has exactly one default address. The address used at checkout must belong to that customer. |
| BR15 | A blocked user cannot login and cannot use an existing token. A category with products cannot be deleted. |

Hint for BR7: look into updating stock with a condition in a single query (for example `findOneAndUpdate` with `stock: { $gte: quantity }` and `$inc`). Think about what happens if the second item of a checkout fails after the first one was already reduced, and write down how you handle it.

## 7. API Requirements

You must build **at least 50 routes**. The table below lists 58 routes you should aim for. You may rename routes, but keep them RESTful and consistent.

| No. | Method | Route | Access |
| --- | --- | --- | --- |
|  | **Auth and Users** |  |  |
| 1 | POST | `/api/auth/register` | Public |
| 2 | POST | `/api/auth/login` | Public |
| 3 | GET | `/api/auth/me` | Logged in |
| 4 | PUT | `/api/auth/change-password` | Logged in |
| 5 | PUT | `/api/users/profile` | Logged in |
| 6 | PUT | `/api/users/avatar` | Logged in |
| 7 | DELETE | `/api/users/avatar` | Logged in |
|  | **Addresses** |  |  |
| 8 | GET | `/api/addresses` | Customer |
| 9 | POST | `/api/addresses` | Customer |
| 10 | PUT | `/api/addresses/:id` | Customer (owner) |
| 11 | DELETE | `/api/addresses/:id` | Customer (owner) |
| 12 | PATCH | `/api/addresses/:id/default` | Customer (owner) |
|  | **Categories** |  |  |
| 13 | GET | `/api/categories` | Public |
| 14 | POST | `/api/categories` | Admin |
| 15 | PUT | `/api/categories/:id` | Admin |
| 16 | DELETE | `/api/categories/:id` | Admin |
|  | **Seller Store** |  |  |
| 17 | GET | `/api/seller/store` | Seller |
| 18 | PUT | `/api/seller/store` | Seller |
| 19 | PUT | `/api/seller/store/logo` | Seller |
| 20 | GET | `/api/stores/:id` | Public |
|  | **Products** |  |  |
| 21 | GET | `/api/products` | Public |
| 22 | GET | `/api/products/my` | Seller |
| 23 | GET | `/api/products/:id` | Public |
| 24 | POST | `/api/products` | Approved seller |
| 25 | PUT | `/api/products/:id` | Seller (owner) |
| 26 | POST | `/api/products/:id/images` | Seller (owner) |
| 27 | DELETE | `/api/products/:id/images/:imageId` | Seller (owner) |
| 28 | PATCH | `/api/products/:id/stock` | Seller (owner) |
| 29 | PATCH | `/api/products/:id/status` | Seller (owner) |
| 30 | DELETE | `/api/products/:id` | Seller (owner) |
|  | **Reviews** |  |  |
| 31 | GET | `/api/products/:id/reviews` | Public |
| 32 | POST | `/api/products/:id/reviews` | Customer (buyer only) |
| 33 | PUT | `/api/reviews/:id` | Customer (owner) |
| 34 | DELETE | `/api/reviews/:id` | Customer (owner) or Admin |
|  | **Wishlist** |  |  |
| 35 | GET | `/api/wishlist` | Customer |
| 36 | POST | `/api/wishlist/:productId` | Customer |
| 37 | DELETE | `/api/wishlist/:productId` | Customer |
|  | **Cart** |  |  |
| 38 | GET | `/api/cart` | Customer |
| 39 | POST | `/api/cart` | Customer |
| 40 | PATCH | `/api/cart/items/:productId` | Customer |
| 41 | DELETE | `/api/cart/items/:productId` | Customer |
| 42 | DELETE | `/api/cart` | Customer |
|  | **Orders** |  |  |
| 43 | POST | `/api/orders` | Customer |
| 44 | GET | `/api/orders/my` | Customer |
| 45 | GET | `/api/orders/seller` | Seller |
| 46 | GET | `/api/orders/:id` | Customer (owner), Seller (owner) or Admin |
| 47 | PATCH | `/api/orders/:id/cancel` | Customer (owner) or Seller (owner) |
| 48 | PATCH | `/api/orders/:id/status` | Seller (owner) |
|  | **Dashboards** |  |  |
| 49 | GET | `/api/dashboard/customer` | Customer |
| 50 | GET | `/api/dashboard/seller` | Seller |
|  | **Admin** |  |  |
| 51 | GET | `/api/admin/stats` | Admin |
| 52 | GET | `/api/admin/users` | Admin |
| 53 | PATCH | `/api/admin/users/:id/status` | Admin |
| 54 | GET | `/api/admin/sellers` | Admin |
| 55 | PATCH | `/api/admin/sellers/:id/approval` | Admin |
| 56 | GET | `/api/admin/products` | Admin |
| 57 | PATCH | `/api/admin/products/:id/status` | Admin |
| 58 | GET | `/api/admin/orders` | Admin |

Hint: write static routes like `/products/my`, `/orders/my` and `/orders/seller` before the `/:id` routes.

## 8. Suggested Database Collections

Design your own schema. These are the minimum collections and key fields.

| Collection | Key fields |
| --- | --- |
| User | name, email (unique), password, role, isBlocked, phone, avatar {url, publicId}, sellerStatus (for sellers: Pending, Approved, Rejected) |
| Address | user, fullName, phone, line1, city, state, pincode, isDefault |
| Category | name (unique), description |
| Store | owner (unique), name, description, contactEmail, city, logo {url, publicId} |
| Product | seller, store, category, title, description, brand, price, discountPercent, stock, tags\[\], images \[{url, publicId}\], isActive, isArchived, ratingAverage, ratingCount |
| Cart | user (unique), items \[{product, quantity}\] |
| Wishlist | user (unique), products\[\]. Alternative: a wishlist array inside User |
| Order | orderNumber, checkoutId, customer, seller, items \[{product, title, image, price, quantity}\], shippingAddress (snapshot), itemsTotal, shippingFee, totalAmount, paymentMethod, paymentStatus, status, statusHistory \[{status, changedAt, changedBy}\], cancelReason, cancelledBy |
| Review | product, customer, order, rating, comment |

Required indexes: unique email on User, unique (product, customer) on Review, unique user on Cart, and a text or regular index on Product fields used in search.

Tip: store money as numbers rounded to 2 decimals and always calculate totals on the server.

Recommended folder structure:

```
shopsphere/
  server/  config, models, controllers, routes, middleware, validators, utils, app.js, server.js, seed.js
  client/  src/api, context (auth, cart), components, pages, routes
```

## 9. Required Screens

| Area | Screens |
| --- | --- |
| Public | Home with categories and featured products, Product listing with filters, Product detail with image gallery and reviews, Store page, Login, Register, 404 page |
| Customer | Cart, Checkout (address, payment method, order summary), Order success, My Orders, Order detail with timeline and cancel, Wishlist, Addresses, Profile, Write review |
| Seller | Dashboard, Store setup, My Products, Add and Edit product with multi-image upload, Orders list, Order detail with status update |
| Admin | Dashboard, Manage users, Seller approvals, Categories, Product moderation, All orders |

Design expectations: clean shopping interface, responsive layout, product cards with discount badge and stock state, filter sidebar on the listing page, colour-coded order status badges and consistent form validation messages.

## 10. Technical Requirements

| Layer | Requirement |
| --- | --- |
| Frontend | React, React Router, Axios, Context API (auth and cart), Tailwind CSS or Bootstrap |
| Backend | Node.js, Express, REST APIs, MVC structure, middleware |
| Database | MongoDB with Mongoose |
| Auth | bcrypt and JWT |
| Files | Multer and Cloudinary. Images only JPG, PNG, WEBP, max 5 MB each |
| Validation | express-validator, Joi or Zod |
| Tools | Git and GitHub, Postman, `.env` files with `.env.example` |
| Deployment | Frontend on Vercel or Netlify. Backend on Render or Railway. Database on MongoDB Atlas |

You must also provide a **seed script** that creates 1 admin, at least 6 categories, 3 approved sellers with stores, 1 pending seller, 3 customers and at least 30 sample products with images. Put the test login details in your README so the evaluator can log in immediately.

## 11. Group Work Rules

Every member must build a **vertical slice** (backend and frontend of their modules). Do not split the team into only frontend and only backend people. Interviewers ask each person about the full flow of what they built.

Suggested split for a team of 4:

| Member | Modules |
| --- | --- |
| Member 1 | Authentication, profiles, addresses, admin users and seller approval |
| Member 2 | Categories, seller store, products, image uploads, product search, admin product moderation |
| Member 3 | Wishlist, cart, checkout, stock handling, customer orders and cancellation |
| Member 4 | Seller orders and status workflow, payment status, reviews, dashboards, admin stats and orders |

For a team of 3, merge Member 1 and Member 2 work as agreed with the instructor.

Git rules:

- The `main` branch is protected. Nobody pushes directly to it.
- One branch per feature, for example `feature/checkout`.
- Every merge happens through a Pull Request reviewed by at least one teammate.
- Meaningful commit messages. Minimum 15 commits per member.
- Contribution is checked from GitHub history and Pull Requests.

One member should own the shared pieces first (project setup, error handler, auth middleware, axios setup) and finish them in the first 3 days so that everyone can build on them.

## 12. Development Plan

| Week | Goal |
| --- | --- |
| Week 1 | Team and role split, wireframes, database schema, GitHub repo, backend skeleton, authentication, protected routes in React, categories, addresses |
| Week 2 | Seller store and approval, product CRUD with multi-image upload, product search with filters and pagination, product pages in React |
| Week 3 | Wishlist, cart, checkout with order splitting and stock control, order status workflow, reviews, dashboards, admin panel |
| Week 4 | Validation, error handling, business rule testing, Postman collection, deployment, README, demo video |

## 13. Submission Checklist

- GitHub repository link with clean commit history and Pull Requests.
- Live frontend link and live backend link.
- README with project description, tech stack, setup steps, environment variables list, test accounts and screenshots.
- Postman collection with all routes, including negative tests (401, 403, 404, 409) and a checkout that fails because of low stock.
- Database schema or ER diagram.
- Demo video of 3 to 5 minutes showing all three roles and a full order from cart to delivery.
- Team presentation and individual viva.
- AI usage declaration (see section 15).

## 14. Evaluation (100 Marks)

| Area | Marks |
| --- | --- |
| UI/UX design and responsiveness | 10 |
| React development (components, routing, context, state) | 15 |
| Backend and API development | 15 |
| Database design and relationships | 10 |
| Authentication, authorization and security | 10 |
| Business rules and checkout logic (BR1 to BR15) | 15 |
| Cloudinary and file handling | 5 |
| Git workflow and teamwork | 5 |
| API testing and deployment | 5 |
| Presentation and viva | 10 |
| **Total** | **100** |

**Bonus:** up to 10 extra marks for advanced features, only if the core is complete.

**Individual marks:** the team score is adjusted for each member based on viva and GitHub contribution. A member who cannot explain their own modules will lose marks even if the team project is excellent.

## 15. Advanced Features (Optional, AI and Research Allowed)

The core project is complete without these. If you finish early and want a project that stands out, pick one or two and do them well rather than adding many half-done features.

**Ideas**

- Real online payment in test mode (Razorpay or Stripe) with payment verification
- Coupon codes and discount rules
- MongoDB transactions to make checkout all-or-nothing
- Returns, refunds and replacement requests
- Product variants such as size and colour
- Invoice PDF and order confirmation email (Nodemailer)
- Real-time order tracking with Socket.IO
- AI product description generator for sellers
- Similar product recommendations (simple tag matching or AI based)
- Search suggestions and better search with MongoDB Atlas Search
- Admin and seller analytics charts with MongoDB aggregation and Recharts
- Refresh tokens with httpOnly cookies
- Swagger API documentation
- Automated tests with Jest and Supertest
- Docker setup and CI/CD with GitHub Actions
- Redis caching for product listing

**Rules for using AI and research**

- You are free to use ChatGPT, Claude, Gemini, Copilot or any other tool, for the core as well as the advanced features.
- You must understand every line you submit. In the viva you may be asked to explain or modify any part of your code live.
- AI makes mistakes. Test everything. Check that every package it suggests really exists.
- Never paste your `.env` secrets, API keys or database password into any AI tool.
- Add an **AI Usage Declaration** in your README: which feature, which tool, what you asked, and what you changed or fixed yourself.
- Every advanced feature must be documented in the README with a short explanation of how it works.

## 16. How to Show This Project on Your Resume

Add the live link, GitHub link and demo video link. Write only what you really built, and be ready to explain it. Replace the numbers in brackets with your real numbers.

**Sample resume entry**

ShopSphere - Multi-Vendor E-commerce Marketplace | MERN Stack | Live | GitHub

- Built a multi-vendor marketplace (Customer, Seller, Admin) with React, Node.js, Express and MongoDB, exposing \[58\]+ REST APIs secured with JWT authentication and role-based authorization.
- Implemented checkout that validates stock and prices on the server, splits a cart into per-seller orders and prevents overselling with conditional stock updates.
- Designed an order lifecycle (Placed to Delivered) with status history, cancellation rules, stock restore and payment status handling.
- Built product search with filtering, sorting and pagination using MongoDB query operators and query parameters.
- Integrated Cloudinary for multi-image product uploads, store logos and profile photos with automatic cleanup of removed files.
- Deployed frontend on \[Vercel\] and backend on \[Render\]; documented and tested APIs with Postman; collaborated in a team of \[4\] using GitHub feature branches and pull requests.

Interview tip: be ready to answer why prices must come from the database and not from the client, how you stop two customers from buying the last item, why orders store snapshots, and what you would improve next.

## 17. Final Words

A customer should be able to find a product, trust it because of real reviews, pay and track the parcel without confusion. A seller should open the dashboard in the morning and see exactly what to pack and what is running out. If your project does this smoothly, with clean code and strict business rules, it is already stronger than most college projects.

Build it. Test it. Deploy it. Be proud to show it.
