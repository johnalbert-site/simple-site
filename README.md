# THREADFORM T-shirt Storefront

A responsive, front-end T-shirt e-commerce demo built with HTML, CSS, and vanilla JavaScript. It includes product categories, cart management, quantity controls, and a demo checkout flow.

## Run locally
Open `index.html` in a browser.

## Run with Docker
From this folder:

```bash
docker build -t threadform-store .
docker run --name threadform-store -p 8080:80 -d threadform-store
```

Then visit http://localhost:8080.

## Important
This is currently a front-end demo. Cart and checkout run in the browser only. It does not save orders to a database, send email, or collect real payments. For a production store, connect a backend, database, inventory/order management, and a payment gateway.
