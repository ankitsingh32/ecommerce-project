# E-commerce Demo

A small storefront demo with HTML pages and JavaScript, plus an Express API for product, cart, order, and tracking routes.

## Project files

- index.html, shop.html, product.html, cart.html, track.html — storefront pages
- script.js, style.css — browser behavior and styling
- products.js.json — sample product catalog used by the API
- package.json — Express and CORS dependencies and start command
- server.js — Express API on port 5000

## Run the API

Install Node.js, then run:

    npm install
    npm start

The API stores cart and order data in memory, so it resets when the server restarts. It is a learning demo and does not include production payment processing or persistent order storage.

## Run the pages

Open index.html in a browser. Some API-backed behavior requires the server to be running at http://localhost:5000.
