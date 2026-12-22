# PLAYZONE — PlayStation storefront + demo admin

## Pages
- `index.html` — Home
- `products.html` — API products with search, platform filter and sorting
- `details.html?id=1` — Product details
- `cart.html` — Cart (localStorage)
- `wishlist.html` — Wishlist (localStorage)
- `contact.html` — Demo contact form
- `admin-login.html` — Demo admin sign-in
- `admin.html` — Add, edit, delete and refresh products through MockAPI

## Run
Open this folder in VS Code and use Live Server. Internet access is required for MockAPI, AOS and Google Fonts.

## MockAPI
Endpoint: https://686519fe5b5d8d03397fb476.mockapi.io/ap/v1/products

The app reads and writes `title`, `img` (array), `price`, `rating`, `desc`, `isStock`, and `id`.

## Demo credentials
Username: `Programmist`
Password: `Admin.$12$`

## Security warning
This is a frontend-only demonstration. The username/password are visible in JavaScript and can be bypassed by a visitor who inspects the code. Do not use this login to protect real private data or production admin operations. A real admin panel needs server-side authentication and authorization.

Checkout and contact form are demo-only and are not connected to payment or email services.
