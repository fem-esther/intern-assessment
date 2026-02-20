# Frontend Intern Assessment: E-commerce Product Page

## Objective
Before diving into Vue.js, we want to ensure you have a solid grasp of fundamental frontend technologies: **HTML, Tailwind CSS, and Vanilla JavaScript**.

Your task is to complete a responsive, interactive E-commerce Product Listing page with a functional Shopping Cart, using **only** HTML, Tailwind CSS, and Vanilla JavaScript.

## Features to Implement

### 1. UI & Layout (HTML & Tailwind CSS)
- **Responsive Product Grid**: Display a list of products. On mobile, show 1 column; tablet, 2 columns; desktop, 3 or 4 columns.
- **Product Card**: Each card should have an image, title, price, and an "Add to Cart" button. Add some hover effects to the card or button.
- **Shopping Cart Sidebar**: A sidebar (or an off-canvas menu) that displays items added to the cart. It should slide in from the right when the "Cart" button in the header is clicked.

### 2. Interactivity (Vanilla JavaScript)
- **Dynamic Rendering**: You must render the products dynamically from a JavaScript array of objects (see `src/products.js`), instead of hardcoding the HTML into `index.html`.
- **Add to Cart**: Clicking "Add to Cart" on a product should add it to the cart, update the cart item count in the header, and render it in the cart sidebar.
- **Cart Management**: 
  - Inside the cart, users should be able to increase or decrease the quantity of an item.
  - Users should be able to remove an item completely.
  - Show the total price of all items in the cart at the bottom of the sidebar.
- **Local Storage (Bonus)**: Save the cart state in the browser's `localStorage` so that if the page is refreshed, the cart items persist.

## Getting Started

1. The project is already scaffolded with Vite and Tailwind.
2. Run `npm install` to install dependencies.
3. Run `npm run dev` to start the development server.
4. Edit `index.html`, `src/style.css`, and `src/main.js` to build the app. There are comments in `src/main.js` to guide you! Good luck!
