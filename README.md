# Fresh Cart

React e-commerce front end: catalogue, product details, cart, wishlist, checkout and order history, with signup, login and password reset by emailed code.

## Features

- Home page with a category slider, featured brands and recent products
- Products listing, product details, brand pages and category pages
- Cart and wishlist state shared through React context
- Checkout and an "all orders" history
- Auth flow: register, login, forgot password -> verify code -> update password, with protected routes around the shopping pages
- Server state through TanStack Query, form validation with Formik and Yup, toasts with react-hot-toast, carousels with react-slick

## Stack

React 18, Vite, React Router (`createBrowserRouter`), TanStack Query 5, axios, Formik and Yup, Tailwind CSS 3, Flowbite, react-hot-toast, react-slick

## API

The app talks to the Route academy e-commerce API at `https://ecommerce.routemisr.com/api/v1` (products, categories, brands, cart, orders, auth). The base URL sits in the source, so there is no `.env` to set up.

## Run it

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # production build to dist/
```

## Notes

- The auth token is kept in `localStorage` and read by the user, cart and order contexts.
- Built as a practice project while learning React; it uses explicit context providers and per-feature hooks rather than a state library.
