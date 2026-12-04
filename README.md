# Paradise Nursery – e-plantShopping

**Paradise Nursery** is an online plant shop built as a shopping cart web application with **React**, **Redux Toolkit** and **Vite**, as the final project of the course *Developing Front-End Apps with React* (IBM / Coursera).

## Features

- **Landing page** with a background image, the company name and a **Get Started** button, plus an **About Us** section describing the company.
- **Product listing page** with 30 houseplants grouped into 5 categories (Air Purifying, Aromatic Fragrant, Insect Repellent, Medicinal, Low Maintenance). Each plant shows a thumbnail, name, description and price.
- **Add to Cart** buttons that add the plant to the cart, become disabled after the plant is added, and update the cart icon count.
- **Navbar** with links to **Home**, **Plants** and **Cart**, shown on both the product listing and the cart page.
- **Shopping cart page** showing each plant's thumbnail, name, unit price and subtotal, plus the total cart amount. Buttons let you increase or decrease the quantity, delete an item, continue shopping, or check out (shows "Coming Soon").

## Tech stack

- React 18
- Redux Toolkit and React Redux (cart state in `CartSlice.jsx`)
- Vite

## Project structure

| File | Purpose |
| --- | --- |
| `src/App.jsx` | Landing page and switching to the product list |
| `src/AboutUs.jsx` | Company information |
| `src/ProductList.jsx` | Navbar, plant categories and Add to Cart buttons |
| `src/CartItem.jsx` | Shopping cart page |
| `src/CartSlice.jsx` | Redux slice: `addItem`, `removeItem`, `updateQuantity` |
| `src/store.js` | Redux store |

## Run locally

```bash
npm install
npm run dev
```

Then open the URL that Vite prints in the terminal.
