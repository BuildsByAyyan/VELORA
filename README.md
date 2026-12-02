# VELORA — Modern Clothing Brand Website

## Project Overview
VELORA is a four-page e-commerce storefront for a modern fashion brand, built as an ICT university group project using **HTML5 and CSS3 only**—with **no JavaScript** anywhere in the codebase.

## Project Objectives
- Design a clean, responsive fashion storefront across desktop, tablet, and mobile screens.
- Practice semantic HTML5, CSS Grid, Flexbox, custom properties, transitions, keyframe animations, and media queries.
- Implement responsive navigation, accordions, and validated forms without JavaScript.
- Keep the entire codebase compact and maintainable (under 1,000 lines collectively).

## Brand Introduction
VELORA stands for modern elegance, confidence, and comfort—focusing on quality fabrics, comfortable fits, contemporary silhouettes, and fair pricing in PKR. The wordmark is built purely with HTML and CSS (Georgia serif, wide letter-spacing, and a beige-gold "O").

**Color Palette:** Deep Black `#171717`, Off White `#F8F7F4`, Charcoal `#303030`, Beige `#D8C3A5`, Soft Grey `#EAEAEA`.

## Technologies Used
- **HTML5:** semantic structure, forms, built-in input validation, and native `<details>`/`<summary>` accordions
- **CSS3:** Grid, Flexbox, CSS custom properties, hover transitions, keyframe animations, and responsive media queries
- **Zero JavaScript:** no scripts, external frameworks, libraries, or backend code

## Website Features
- CSS-only responsive navigation bar (checkbox toggle menu on mobile)
- Smooth hover effects on product cards, collection tiles, buttons, and social icons
- 27 product cards across 4 categories with uniform aspect ratios (`object-fit: cover`)
- Product selection controls using checkboxes, radio pills, and dropdown menus
- Order and contact forms with required fields, email validation, phone pattern validation (`03XXXXXXXXX`), and length checks
- CSS-only accordions for ordering steps and customer-support FAQs
- Responsive layouts tailored for desktop, tablet, and mobile devices

## Pages
1. **`index.html` (Home):** hero section, brand introduction, 6 featured collection tiles, trending products, "Why Choose Us", promotional banner, and footer.
2. **`shop.html` (Shop):** Men's (8), Women's (8), Winter (6), and Accessories (5) product catalogue with prices in PKR, sizes, colors, selection checkboxes, and a selection panel linking to the order page.
3. **`order.html` (Order):** customer details form, product/size/color/quantity controls, Submit and Reset buttons, and a "How to Order" accordion.
4. **`contact.html` (Contact Us):** business contact details, working hours, contact form, social links, and a customer-support FAQ accordion.

## Project Folder Structure
```text
VELORA/
├── index.html
├── shop.html
├── order.html
├── contact.html
├── README.md
├── css/
│   └── style.css
└── images/
    ├── accessories/   (5 product images)
    ├── banners/       (7 collection & promo banners)
    ├── branding/      (1 lifestyle image)
    ├── hero/          (1 hero banner)
    ├── men/           (8 product images)
    ├── winter/        (6 product images)
    └── women/         (8 product images)
```

## Installation and How to Run
No installation or build step is required:
1. Clone this repository (`git clone https://github.com/BuildsByAyyan/VELORA.git`) or download and extract the ZIP from GitHub.
2. Open `index.html` in any modern web browser (Chrome, Edge, Firefox, or Safari).
3. Keep the folder structure intact so all relative stylesheet and image paths load properly.

## Image Assets
All 36 product, banner, hero, and branding images are custom-generated assets created for this project with no third-party licensing restrictions. To replace them with real photography, crop images to **4:5** (product cards and collection tiles) or **16:9** (hero and promo banners) and save them over the existing files using the exact same file names—no HTML or CSS changes are needed.

## Browser Compatibility
Tested in Chromium-based browsers and compatible with modern Chrome, Edge, Firefox, and Safari (uses standard CSS Grid, Flexbox, and custom properties).

## Technical Limitations
- Pure HTML and CSS cannot persist cart state across pages, so selections on `shop.html` are not carried automatically to `order.html`.
- Pure HTML and CSS cannot compute live order totals; dynamic pricing and cart calculations would require JavaScript.
- Forms use `mailto:` actions, which open the visitor's default email client rather than saving submissions to a server.
- Social media icons link to general platform homepages.

## Future Improvements
- Add JavaScript for a persistent shopping cart and live price calculations.
- Connect a backend database for order management and payment processing.
- Replace generated illustrations with licensed studio photography.
- Add individual product detail pages, search/filtering, and customer accounts.

## Team Members & Contributions
| Member | GitHub | Contributions |
| --- | --- | --- |
| Ayyan Amir (Member 1) | [@BuildsByAyyan](https://github.com/BuildsByAyyan) | Shared stylesheet (`css/style.css`), home page (`index.html`), hero/branding/banner assets, and initial winter images (`coat.jpg`, `jacket.jpg`) |
| Muhammad Ibrahim (Member 2) | [@ibrahimzah007](https://github.com/ibrahimzah007) | Shop catalog page (`shop.html`), men's collection images (8), and women's collection images (8) |
| Member 3 | [@usmansaleem1302](https://github.com/usmansaleem1302) | Order page (`order.html`), contact page (`contact.html`), project documentation (`README.md`), accessories images (5), and remaining winter images (4) |

## Academic Project Information
- **Course:** ICT — Web Design Group Project (HTML5 & CSS3)
- **Repository:** [BuildsByAyyan/VELORA](https://github.com/BuildsByAyyan/VELORA)
- **Codebase Size:** 449 lines total across `index.html` (55), `shop.html` (75), `order.html` (49), `contact.html` (39), `css/style.css` (140), and `README.md` (91) — well within the 1,000-line limit.
