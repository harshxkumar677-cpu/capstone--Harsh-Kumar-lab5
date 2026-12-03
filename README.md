# Foodie – Food Delivery Website

**Web Dev I · Lab Assignment 5 · Capstone – Responsive Website Project**
**Theme:** Food Delivery App
**Built with:** HTML5 + CSS3 only (Flexbox and Grid). No JavaScript.

## Description of sections implemented

| Section | What it contains |
|---|---|
| Header / Nav | Logo, primary navigation (internal links), Login / Sign Up buttons, "Skip to main content" link, CSS-only hamburger menu on mobile |
| Hero | Headline, tagline, "Order Now" button, hero image, location + category search form |
| Browse by Category | 6 category cards (Pizza, Burgers, Sushi, Indian, Chinese, Desserts) in a CSS Grid |
| Featured Restaurants | 4 restaurant cards with image, cuisine, rating and delivery time |
| Featured Menu Items | 6 dish cards with price and "Add to cart" button, plus **category filter chips** (pure CSS, using radio inputs and sibling selectors) |
| Promo Offers | 3 offer cards |
| Testimonials | 3 customer reviews |
| Get the App + FAQ | App download buttons, accordion FAQ (`<details>`), phone image |
| Contact / Sign-up form | Labelled inputs with `required` and placeholders, select, textarea, checkbox |
| Footer | Link columns, SVG social icons, contact links, copyright |

## Breakpoints and layout techniques

- **Large desktop (≥ 1400px):** wider container and slightly larger root font size
- **Desktop (≥ 1024px):** full multi-column layouts
- **Laptop/tablet (≤ 1024px):** categories become 3 columns, restaurants become 2 columns
- **Tablet (≤ 768px):** all grids become single column, header items stack into a hamburger menu
- **Mobile (≤ 480px):** smaller root font size, 2-column category grid, full-width buttons

Techniques used:
- **Flexbox:** header, navigation, search bar, footer, card internals
- **CSS Grid:** category grid, restaurant/dish/promo/testimonial cards, hero, app and contact layouts
- **CSS variables** in `:root` for colours, fonts, spacing, radius and shadows
- **Relative units:** `rem`, `%`, `fr`, `clamp()`
- **Keyframe animations:** hero text slide-in and hero image fade-in
- **Transitions:** `transition: all 0.25s ease` on buttons, cards, links and form fields
- **Accessibility:** semantic tags (`header`, `nav`, `main`, `section`, `article`, `aside`-style blocks, `footer`), alt text on every image, labels on every form field, `aria-label` on the nav toggle, visible focus styles, `prefers-reduced-motion` support

## How to open

**Locally:** download or clone the repository and double-click `index.html` to open it in any browser.
**GitHub Pages (optional):** Settings → Pages → Deploy from branch → `main` / root. Link: _add your link here_

## Folder structure

```
capstone-naman-lab5/
├── index.html
├── style.css
├── README.md
└── images/        (SVG illustrations for hero, categories, restaurants, dishes, avatars)
```

## Notes

The images are lightweight SVG illustrations so the site works fully offline. You can replace them with real food photos (for example from Unsplash) by changing the `src` of the `<img>` tags.
