# VELORA - Premium Clothing Brand Website

## Project Overview
VELORA is a four-page e-commerce storefront for a fictional modern fashion brand, built as a university web-design project using **HTML5 and CSS3 only. The project uses no JavaScript anywhere.**

## Project Objectives
- Design a professional, responsive fashion storefront.
- Practise semantic HTML5, CSS Grid, Flexbox, transitions, animations and media queries.
- Implement navigation, accordions and form controls without scripting.
- Keep the whole codebase compact (1,000 lines maximum, collectively).

## Brand Introduction
VELORA stands for modern elegance, confidence and comfort. The brand focuses on quality fabric, comfortable fits, current style and honest pricing in PKR. The logo is a text logo built with HTML and CSS (Georgia serif, wide letter-spacing, gold "O").

Palette: Deep Black `#171717`, Off White `#F8F7F4`, Charcoal `#303030`, Beige `#D8C3A5`, Soft Grey `#EAEAEA`.

## Technologies Used
- HTML5 (semantic elements, forms, built-in validation, `details`/`summary`)
- CSS3 (Grid, Flexbox, custom properties, transitions, keyframe animations, media queries)
- No JavaScript, frameworks, libraries or backend code

## Website Features
- CSS-only responsive navigation (checkbox menu on mobile)
- Hover effects on cards, tiles, buttons and social icons
- 27 product cards across 4 categories with consistent image sizes (`object-fit`)
- Product selection with checkboxes, radio buttons and dropdowns
- Order and contact forms with required fields, email, phone pattern and length validation
- CSS-only accordions (order instructions and customer-support FAQs)
- Responsive layouts for desktop, laptop, tablet and phone

## Pages
1. **index.html (Home):** hero, brand introduction, six featured collections, trending products, "Why Choose Us", promotional banner and footer.
2. **shop.html (Shop):** Men's, Women's, Winter and Accessories catalogue with product cards (name, description, PKR price, sizes, colors, Select and Add to Order) and a selection panel linking to the order page.
3. **order.html (Order):** customer details form, product, size, color and quantity controls, Submit and Reset buttons, order summary and "How to Order" accordion.
4. **contact.html (Contact Us):** contact form, business details (placeholders), working hours, social links and a support FAQ.

## Project Folder Structure
```
Clothing-Brand/
  index.html
  shop.html
  order.html
  contact.html
  css/style.css
  images/ hero/ men/ women/ winter/ accessories/ banners/ branding/
  README.md
```

## Installation and How to Run
No installation is needed. Extract the ZIP, open the `Clothing-Brand` folder and double-click `index.html` in any modern browser. Keep the folder structure unchanged so image paths work.

## Image Sources and Credits
The sandbox used to build this project had no access to Unsplash or Pexels, so the 36 images are **original illustrations generated with Python (Pillow)** by the project author. They carry no third-party licence.
To use real photography, download licensed photos from Unsplash or Pexels, crop them to 4:5 (products and collection tiles) or 16:9 (hero, banners), and save them over the existing files **using the same file names**. No code changes are required. Credit each photographer here.

## Browser Compatibility
Tested in Chromium. Expected to work in current Chrome, Edge, Firefox and Safari (uses CSS Grid, Flexbox and custom properties).

## Technical Limitations
- HTML and CSS cannot store a shopping cart, so selections on the Shop page are **not** carried to the Order page. Customers re-enter them.
- HTML and CSS cannot calculate, so the order page **does not show a live total**. It documents the formulas instead: Item Total = Price x Quantity; Grand Total = Sum of Item Totals + Delivery (PKR 250). Live calculation would need JavaScript and permission to relax the no-JavaScript rule.
- Forms use `mailto:` actions, which open the visitor's email app. They are not saved on a server.
- Contact details and social links are placeholders.

## Future Improvements
- Add JavaScript (with approval) for a working cart and live totals.
- Add a backend for order storage and payments.
- Replace illustrations with licensed photography.
- Add product detail pages, search and customer accounts.

## Academic Project Information
Course: Web Development / HTML & CSS  |  Student: ____________  |  Roll No.: ____________  |  Instructor: ____________  |  Submission date: ____________

## Verified Line Count
Collective total of index.html, shop.html, order.html, contact.html, css/style.css and this README.md: **440 lines** (checked with `wc -l`; limit 1,000).
