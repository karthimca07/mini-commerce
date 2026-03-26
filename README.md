# mini-commerce
 end‑to‑end Mini‑Commerce app

# Repo structure
mini-commerce/
├── frontend/
│   ├── src/
│   ├── Dockerfile
│
├── backend/
│   ├── app/
│   ├── requirements.txt
│   ├── Dockerfile
│
├── deploy/
│   ├── docker-compose.yml
│   ├── k8s/
│       ├── frontend.yaml
│       ├── backend.yaml
│       ├── postgres.yaml
│       ├── ingress.yaml

# Architecture (3‑Tier, clean separation)

[ React Frontend ]
        |
   (HTTP/REST)
        |
[ Python API (FastAPI) ]
        |
     (SQL)
        |
[ PostgreSQL ]

# Core business flow
  Browse products → Add to cart → Checkout → Create order → View order status

# Database schema
products
---------
id (uuid)
name
description
price
currency
stock
created_at

carts
------
id
user_id
status (ACTIVE | CHECKED_OUT)

cart_items
-----------
id
cart_id
product_id
quantity

orders
-------
id
user_id
total_amount
status (CREATED | CONFIRMED | SHIPPED | CANCELLED)
created_at

order_items
------------
id
order_id
product_id
price
quantity

# Backend API

## Product APIs
GET  /products
GET  /products/{id}

## Cart APIs
POST /cart
POST /cart/items
GET  /cart/{id}

## Order APIs
POST /orders
GET  /orders/{id}
GET  /orders?user_id=

# Frontend pages (React)
/products → catalog grid
/cart → cart summary
/checkout → confirm order
/orders → order history
/orders/:id → order details

