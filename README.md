# Simple E-commerce Store

This project is a simple e-commerce store built with a Node.js backend and a static frontend.

## Project Structure

- `backend/`
  - `database.js` - database connection and setup.
  - `server.js` - Express server configuration and app startup.
  - `routes/`
    - `auth.js` - authentication routes.
    - `orders.js` - order-related routes.
    - `products.js` - product-related routes.

- `frontend/`
  - `index.html` - home page.
  - `product.html` - product details page.
  - `cart.html` - shopping cart page.
  - `login.html` - login page.
  - `register.html` - registration page.
  - `css/style.css` - frontend styling.
  - `js/app.js` - frontend JavaScript logic.

## Features

- Product browsing
- User authentication
- Shopping cart functionality
- Order creation and management

## Setup and Run

1. Install dependencies for the backend:

```bash
cd backend
npm install
```

2. Start the backend server:

```bash
cd backend
node server.js
```

3. Open the frontend files in a browser or serve them from a static server.

### Running the frontend

- Open `frontend/index.html` directly in your browser.
- Or use a static file server such as `Live Server` in VS Code or `http-server`.
- If the backend is running, frontend pages can call the API at `http://localhost:3000/api/...`.

## Backend Details

- Uses `express` to create API routes.
- Uses `cors` so the frontend can connect from a different origin.
- Supports authentication, products, and orders APIs.

## Frontend Details

- Static HTML/CSS/JavaScript files are in `frontend/`.
- `js/app.js` contains client-side logic for cart handling and API communication.
- `css/style.css` defines the page styles.

## API Endpoints

- `POST /api/auth/login` - user login
- `POST /api/auth/register` - user registration
- `GET /api/products` - get product list
- `GET /api/products/:id` - get product details
- `POST /api/orders` - create a new order
- `GET /api/orders` - get orders for a user

## Notes

- Ensure any required backend configuration is set in `backend/database.js` before running.
- If you want to serve both backend and frontend together, add `express.static` support in `backend/server.js` and point it to the `frontend/` folder.
- `npm run dev` is not currently configured unless you add a `dev` script to `backend/package.json`.
