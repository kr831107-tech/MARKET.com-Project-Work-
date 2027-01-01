# MARKET.com – Trial Shopping Website

## Project Overview

MARKET.com is a front-end demonstration of an online shopping website. It allows users to browse products, filter products by category, add or remove products from a shopping cart, calculate the cart subtotal, and view a sample order confirmation.

**Important:** This is an educational project only. No real orders are placed and no payments are processed.

## Main Features

- Animated opening screen with a Skip option.
- Website header and shopping cart.
- Product catalogue containing 16 sample products.
- Seven product categories:
  - All
  - Electronics
  - Fashion
  - Home
  - Books
  - Sports
  - Toys
- Product cards displaying names, prices, ratings and discounts.
- Add-to-cart and remove-from-cart functionality.
- Automatic cart subtotal calculation.
- Sample order confirmation page.
- Responsive layout for smaller screens.
- Dark mode colour adjustments.
- Keyboard support for closing the cart.

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Creates the structure of the website. |
| CSS3 | Controls the design, colours, layout and animations. |
| JavaScript | Handles product display, filtering and shopping cart functionality. |

No external frameworks or libraries are required.

## Project Structure

The project is organised into the following file:

MARKET.com/
└── MARKET_human_readable.html

The HTML file contains:
- HTML markup for the website structure.
- CSS styling inside the style element.
- JavaScript functionality inside the script element.

This README file contains the project documentation.

## How to Run the Project

1. Download MARKET_human_readable.html.
2. Save the file on your computer.
3. Double-click the HTML file.
4. Open it using Google Chrome, Microsoft Edge or Firefox.
5. Click Skip or wait for the opening animation to finish.
6. Browse products using the category filters.
7. Click Add to Cart to add a product.
8. Open the cart to view selected products.
9. Check the automatically calculated subtotal.
10. Click Place Your Order to view the sample confirmation.
11. Click Continue Shopping to return to the product catalogue.

An internet connection is not required to run the current version.

## How the Website Works

### 1. Product Catalogue

The website uses a JavaScript products array to store product information.

Each product contains details such as:

- ID: Unique product identification number.
- Name: Name of the product.
- Category: Category to which the product belongs.
- Price: Current product price.
- Old Price: Previous displayed price.
- Rating: Sample customer rating.
- Review Count: Number of sample reviews.
- Discount: Discount information.
- Icon: Emoji representing the product.

The catalogue contains 16 sample products.

### 2. Product Categories

Users can select categories to filter the products.

The category filter displays only the products belonging to the selected category.

Selecting All displays the complete product catalogue.

### 3. Shopping Cart

The shopping cart allows users to add and remove products.

JavaScript maintains the cart using a Set that stores product IDs.

The Set prevents the same product from being added more than once.

### 4. Cart Total

The website automatically calculates the subtotal using the prices of the selected products.

The price formatting function displays amounts in Indian Rupees (₹).

### 5. Order Confirmation

When the user clicks Place Your Order, the website displays a confirmation page.

The confirmation page contains:
- Order confirmation message.
- Selected product details.
- Product prices.
- Final total amount.
- Developer information.

This is only a demonstration. No actual order or payment is processed.

## Important JavaScript Functions

| Function | Description |
|---|---|
| formatPrice() | Formats prices in Indian Rupees. |
| displayProducts() | Displays products on the website. |
| changeCart() | Adds or removes products from the cart. |
| calculateCartTotal() | Calculates the cart subtotal. |
| updateCart() | Updates the shopping cart information. |
| openCart() | Opens the shopping cart. |
| closeCart() | Closes the shopping cart. |
| placeOrder() | Displays the sample order confirmation. |

## Customisation

The website can be customised by editing the following sections:

- Website Name: Change the MARKET.com title in the HTML.
- Products: Add or modify products in the JavaScript products array.
- Prices: Update the current and previous product prices.
- Colours: Modify the CSS colour variables.
- Categories: Update the category names and filtering logic.
- Layout: Modify CSS Grid, Flexbox and responsive design properties.
- Developer Details: Change the developer information in the footer and confirmation section.

## Testing Checklist

- [ ] Website opens successfully in a browser.
- [ ] Opening animation works correctly.
- [ ] Skip button works correctly.
- [ ] All 16 products are displayed.
- [ ] Category filters work correctly.
- [ ] Products can be added to the cart.
- [ ] Duplicate products are prevented.
- [ ] Products can be removed from the cart.
- [ ] Cart item count updates correctly.
- [ ] Subtotal is calculated correctly.
- [ ] Empty cart message is displayed.
- [ ] Order confirmation screen works.
- [ ] Continue Shopping button works.
- [ ] Website layout works on smaller screens.

## Current Limitations

- Product information is stored directly in JavaScript.
- No database is connected.
- Cart information is not permanently saved.
- There is no customer registration or login system.
- There is no real payment gateway.
- No real orders are placed.
- Product ratings and reviews are sample information.
- There is no real delivery or inventory tracking system.

## Future Improvements

The project can be improved by adding:

- Product search functionality.
- Product quantity controls.
- Price sorting and filtering.
- Customer registration and login.
- Database connectivity.
- Product images and detailed product pages.
- Persistent shopping cart storage.
- Secure payment gateway integration.
- Real order tracking.
- Admin dashboard for product management.

## Learning Outcomes

This project helped demonstrate the practical use of HTML, CSS and JavaScript.

The main concepts covered include:

- HTML elements and semantic structure.
- CSS styling and colour management.
- CSS Grid and Flexbox.
- Responsive web design.
- CSS animations.
- JavaScript arrays and objects.
- JavaScript Set.
- DOM manipulation.
- Event listeners.
- Product filtering.
- Shopping cart management.
- Basic mathematical calculations.

## Developer Information

**Project Name:** MARKET.com – Trial Shopping Website

**Developed By:** Krishna Rai

**Admission Number:** 2026B01010562

**Project Type:** Front-End Web Development Project

**Technologies:** HTML5, CSS3 and JavaScript

---

This project is developed for educational and demonstration purposes.
