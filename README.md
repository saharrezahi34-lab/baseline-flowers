# Baseline Flowers — website concept

## Project overview
A multi-page, responsive, browser-only concept website for Baseline Flowers in south Phoenix. The project uses plain HTML5, CSS3 and Vanilla JavaScript. The source brief is the authority for business facts; unconfirmed information remains visibly marked for confirmation.

## Features
- Ten HTML pages: Home, Shop, Product, Order Request, Sympathy, Weddings & Events, Our Story, Delivery & FAQ, Contact / Visit and 404. A Favorites page is also included as the required saved-items panel.
- Product catalogue stored centrally in `js/products.js`.
- Shop occasion/colour/price filters, sorting, shareable query strings, live count and reset/no-results states.
- Product detail route using `product.html?id=...`, size selection, favourites saved to localStorage and related products.
- Four-step order request, ZIP check, date validation, Saturday notice, 200-character card message, summary and local success state.
- Shared ZIP-checking function used by delivery and order pages.
- Phoenix-local open/closed status, seasonal banner, keyboard-accessible mobile menu, FAQ accordion and wedding gallery lightbox.
- Google Maps embed and directions link.
- Scroll-triggered reveal motion, page entrance transitions, refined hover states, and a compact sticky-header treatment.
- Reduced-motion support and native pointer behavior; the custom cursor is intentionally omitted because the original client brief prohibits it.

## Technologies
- HTML5
- CSS3
- Vanilla JavaScript (ES6)
- Google Fonts (Cormorant Garamond and Inter)
- Google Maps embed

No framework, backend, API, database, AI feature, payment service or server-side form submission is used.

## Project structure
```text
baseline-flowers/
├── 404.html
├── contact.html
├── delivery.html
├── favorites.html
├── index.html
├── order.html
├── product.html
├── shop.html
├── story.html
├── sympathy.html
├── weddings.html
├── robots.txt
├── sitemap.xml
├── README.md
├── css/
│   └── style.css
├── js/
│   ├── main.js
│   └── products.js
├── assets/
│   ├── favicon.svg
│   └── images/ (local labelled SVG image placeholders)
└── screenshots/
    └── README.md
```

## Installation and local run
1. Extract the project folder.
2. Open a terminal in `baseline-flowers/`.
3. Start a static server, for example `python -m http.server 8000`.
4. Visit `http://localhost:8000/`.

A static server is recommended because the site is designed as a multi-page static project. No package installation is needed.

## Catalogue, filters and sorting
All product records live in `js/products.js`. Each product has an ID, name, occasion, colour, description, price placeholder, local image path and featured flag. The shop reads that array and filters it in the browser. Current prices are deliberately not numeric; price-range and price-sort controls are present but cannot meaningfully sort until client-approved prices are added. When prices are confirmed, add a numeric `priceValue` to each record and update the visible price text. Filter state is reflected in the URL query string for sharing.

## Favourites and localStorage
The heart action stores product IDs in `localStorage` under `baseline-favorites`. The header count updates across pages and `favorites.html` renders saved products. Storage is local to the current browser/device and is not synchronised between devices.

## ZIP checker
The shared `checkDeliveryZip()` function in `js/main.js` validates five-digit input and compares it with a JavaScript ZIP array. The same function is called by the Delivery page and the Order Request. The array is intentionally empty until the client confirms exact delivery ZIP codes. Until then, the checker explains that coverage is unconfirmed and offers pickup as a possible alternative. No ZIP codes have been invented.

## Order request
The four-step form validates required fields, checks the delivery ZIP for delivery requests, prevents past dates, blocks Sundays and shows a Saturday short-hours note. It counts the card message to 200 characters and displays a summary before a local success screen. It does not send data anywhere and does not take payment. The message says: “We will call you to confirm the price and payment.”

## Responsive breakpoints
- Up to 1100px: condensed navigation and three-column product grid.
- Up to 850px: mobile navigation, single-column editorial heroes and stacked content.
- Up to 560px: compact mobile typography, two-column catalogue and form refinements.

## Accessibility
Semantic page landmarks, one H1 per page, skip link, visible keyboard focus, associated form labels, native validation, aria-live result/counter messages, keyboard-operated navigation, Escape-to-close menu/lightbox, button-based FAQ accordion and reduced-motion support are included. A full WCAG audit is still required before production.

## SEO
Each page has a unique title and description, Open Graph tags, a local favicon, semantic headings and descriptive image alternatives. Florist JSON-LD is included on Home and Contact. `sitemap.xml` and `robots.txt` contain a clearly marked placeholder host and must be updated with the real deployment domain. The meta descriptions should be reviewed for the required 140–160 character target before launch.

## Visual interaction upgrade
The shared stylesheet adds refined button sheen, understated navigation underlines, image zoom, card lift, animated FAQ expansion, a lightbox transition, and page entrance motion. `initMotion()` in `js/main.js` applies IntersectionObserver reveals to sections and cards, adds a scrolled-header state, and marks the current navigation link. Motion is disabled or reduced when the visitor requests reduced motion. The original brief explicitly says “No custom mouse cursor”, so the native cursor is retained even though a later design request suggested a custom one.

## Deployment
Upload the folder to a static host such as Netlify, Vercel static hosting, GitHub Pages or Cloudflare Pages. After a domain is assigned, replace `YOUR-LIVE-DOMAIN.example` in `sitemap.xml` and `robots.txt`, update the Open Graph image URL if needed, then submit the sitemap to search tools. No live URL or GitHub repository is claimed in this handoff because no account authorisation or deployment has been performed.

## The 15 original website problems and how this concept addresses them
1. **Three phone numbers:** the build uses only the confirmed main number, `(602) 437-1230`.
2. **Phone not tappable:** displayed phone links use `tel:+16024371230`.
3. **Unconfirmed Facebook / Instagram:** no social URLs are published.
4. **Broken Google+ link:** no Google+ link is included.
5. **Public Admin / Customer logins:** no login links or account controls are included.
6. **Stray Search, @ and JavaScript notice text:** none of those fragments are included in the new page content.
7. **Misspelled product URL:** the product uses the correctly named `product.html` route and stable product IDs.
8. **Missing prices:** every catalogue item visibly displays `[Price – confirm with client]` rather than an invented price.
9. **Hidden Japanese-American flower-farm history:** a dedicated Our Story page covers the post-war beginnings, seven families, Baseline Road fields, changes to the land, the Nakagawa family and community support. Founding year remains `[Confirm with client]`.
10. **Missing trust elements:** the Best of Phoenix 2022 award is shown, and three clearly marked review placeholders are provided without fabricated testimonials.
11. **Unclear delivery details:** a Delivery & FAQ page and shared ZIP checker are included; fees and cut-off times remain `[Confirm with client]`.
12. **Insufficient wedding information:** a Weddings & Events page includes general service information, a six-image gallery/lightbox and consultation form.
13. **No map:** Google Maps embeds and directions links are included on Home and Contact.
14. **Keyword-stuffed homepage H1:** the homepage uses the short human headline “Flowers that bring moments to life.”
15. **Sympathy mixed into general shopping:** a separate quiet Sympathy page offers gentle guidance and the four specified categories.

## Asset and verification status — read before presenting as production-ready
The execution environment used for this revision did not have outbound network access for downloading and optimising Unsplash/Pexels photography. To avoid fabricating photographs or falsely claiming stock-photo rights, the `assets/images/` files remain **clearly labelled SVG placeholders, not photographs**. Replace them with licensed, locally saved WebP flower photographs under 200 KB each, with accurate alt text and intrinsic dimensions, before client presentation or deployment. The historic image blocks are labelled placeholders as requested.

The original website desktop/mobile “before” captures, redesigned live-site “after” captures and Lighthouse desktop/mobile screenshots are not included: they could not be truthfully captured in this environment. See `screenshots/README.md`. No Lighthouse scores, device tests, production deployment, GitHub repository or live website URL are claimed. Run real browser tests at 375px, 768px and 1280px+, complete a WCAG contrast/accessibility audit, confirm the ZIP list and prices with the client, then capture the required screenshots and Lighthouse reports.

The current price filters and price sorting intentionally have no effect until actual numeric prices are confirmed; this avoids inventing prices. The delivery ZIP array is empty until the client supplies a confirmed list. The contact and wedding forms are local demonstrations and do not send or store submissions.


## Visual refinement update

- The visual system includes restrained page-arrival transitions, viewport-triggered reveals, layered hover feedback, image zoom, header scroll treatment, and an optional desktop-only rounded pointer. The pointer is disabled for touch devices and users who request reduced motion.
- Floral imagery now uses high-resolution Unsplash CDN image URLs with responsive crop and quality parameters. These are remote image assets, not locally downloaded WebP files; an internet connection is required to display them. Before commercial launch, confirm image licensing/attribution requirements and download approved images into the local assets folder as optimized WebP files.
- Pinterest was treated as visual inspiration rather than an image-hosting source. Pinterest images should not be copied or hotlinked without permission from their copyright holders.
- Historical photographs remain clearly marked placeholders and have not been replaced with invented historical imagery.
