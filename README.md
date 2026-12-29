<img src="assets/header.svg" alt="Online store. Products, cart and checkout in Django." width="100%">

An online store built with Django. Shoppers can browse products, fill a cart and check out, with or without an account.

## What you can do

* Browse products and add them to a cart
* Change quantities without reloading the page
* Check out as a guest or with an account
* Skip the shipping form when everything in the cart is digital

## Run it

```bash
git clone https://github.com/Jaideep0/ecommerce.git
cd ecommerce
pip install django pillow
python3 manage.py migrate
python3 manage.py runserver
```

Then open http://127.0.0.1:8000.

## How it works

A guest's cart is kept in a browser cookie. A signed in customer's cart is stored in the database. The same pages work for both.

```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : places
    ORDER ||--o{ ORDER_ITEM : contains
    PRODUCT ||--o{ ORDER_ITEM : "appears in"
    ORDER ||--o| SHIPPING_ADDRESS : "ships to"
```

## What I practised

* Modelling customers, products and orders
* Updating the cart with JavaScript and a Django endpoint
* Checking the order total on the server at checkout

This is a learning project. It is not set up to take real payments.
