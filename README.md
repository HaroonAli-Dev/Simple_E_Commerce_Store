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
npm start
```

3. Open the frontend files in a browser or serve them from a static server.

## Notes

- Make sure any required backend configuration is set in `backend/database.js` before running.
- If you need to serve the frontend through a local server, use a simple static server such as `Live Server` in VS Code or `http-server`.
