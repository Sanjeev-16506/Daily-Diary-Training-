# Day 13: Order History & Admin Order APIs

- **Date:** Monday, 06 July 2026
- **Project:** ShopNest (E-Commerce Website)
- **Tech Stack:** Express.js, Mongoose, JWT

## Work Done
1. Created `GET /api/orders/myorders` to fetch the logged-in user's past orders.
2. Created Admin-only APIs to view all orders and update delivery status (`Pending` → `Shipped` → `Delivered`).

## Key Learnings
- Filtering records by authenticated user ID and updating order lifecycle states.
