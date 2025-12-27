# Minimal E‑Commerce – React + Vite + Redux Toolkit

A minimal e‑commerce web app built with React, Vite, Redux Toolkit, and Tailwind CSS.  
It has a product grid on the home page, product detail page, cart, and wishlist (heart icon) to practice modern Redux patterns and basic e‑commerce flows.

## Features

- Product listing in a responsive grid layout
- Product detail page with image, description, and price
- Add to Cart from product card and product detail
- Add to / remove from Wishlist with heart icon
- Cart page with:
  - Quantity increase / decrease
  - Remove item
  - Clear cart
  - Order summary (items count + total amount)
- Wishlist page with:
  - Remove from wishlist
  - Move to cart
- Global state management with Redux Toolkit
- Styling with Tailwind CSS
- Routing with React Router

## Tech Stack

- **Vite** – React app bundler and dev server
- **React** – UI library
- **React Router** – Client-side routing
- **Redux Toolkit** – Global state management (cart + wishlist)
- **React Redux** – Bindings between React and Redux store
- **Tailwind CSS** – Utility-first CSS framework

## What I Learned

- Creating and organizing Redux Toolkit slices:
  - `cartSlice` for cart items, quantities, and totals
  - `wishlistSlice` for wishlist items
- Using `configureStore` to combine multiple slices
- Using `useDispatch` and `useSelector` to interact with the Redux store
- Designing reusable components:
  - `ProductCard` for grid view
  - `ProductDetail` for single product view
  - `Navbar` with cart and wishlist counters
- Managing derived state (total quantity and total amount) in Redux
- Navigating between pages with React Router (`Home`, `ProductDetail`, `Cart`, `Wishlist`)

## Getting Started

### Prerequisites

- Node.js (LTS recommended)
- npm or yarn or pnpm

### Installation

1. Clone the Repo:

```bash
git clone https://github.com/pratham-prog861/ecommerce-react-redux.git
```

2. Install dependencies:

```bash
npm install
```

or

```bash
yarn install
```

or

```bash
pnpm install
```

3. Run in Development:

```bash
npm run dev
```

or

```bash
yarn dev
```

or

```bash
pnpm dev
```


4. Open the URL shown in the terminal (usually `http://localhost:5173`).

## Project Structure

```bash
├── src
│   ├── App.jsx
│   ├── main.jsx
│   ├── index.css
│   ├── components
│   │   ├── Navbar.jsx
│   │   ├── ProductCard.jsx
│   │   └── ProductDetail.jsx
│   ├── data
│   │   └── products.js
│   ├── pages
│   │   ├── Cart.jsx
│   │   ├── Home.jsx
│   │   ├── Wishlist.jsx
│   ├── store
│   │   ├── slices
│   │   │   ├── cartSlice.js
│   │   │   └── wishlistSlice.js
│   │   └── store.js
├── index.html
├── package.json
├── README.md
└── vite.config.js
```

## License

This project is licensed under the MIT License.

## Possible Next Steps

- Persist cart and wishlist to `localStorage`
- Load products from an API instead of a static file
- Add search / filters / categories
- Add authentication and user-specific data
- Integrate a payment provider (Stripe test mode, etc.)
- Add a checkout page

---

Built as a learning project to practice Redux Toolkit and modern React patterns with a simple e‑commerce UI.
