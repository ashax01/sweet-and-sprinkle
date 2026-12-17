# Sweet & Sprinkle – Pick 'n' Mix Box Builder
**Live Deployed Website:** [View Sweet & Sprinkle Live](https://ashax01.github.io/sweet-and-sprinkle/)  
**GitHub Repository:** [View Source Code on GitHub](https://github.com/ashax01/sweet-and-sprinkle)


Sweet & Sprinkle is a responsive, interactive online pick 'n' mix sweet shop built for customers to freely choose and create custom treats. Users can browse nine classic sweet varieties, customise their mix in 50g steps up to 2kg, choose their packaging, and view a live price calculation and itemised order receipt.

## Table of Contents

* [Project Goals & User Stories](#project-goals--user-stories)
* [Features](#features)
* [Design Choices](#design-choices)
* [Technologies Used](#technologies-used)
* [Testing & Bugs Fixed](#testing--bugs-fixed)
* [Deployment](#deployment)
* [Credits & Acknowledgements](#credits--acknowledgements)

## Project Goals & User Stories

### Customer Goals
* **As a customer**, I want to browse available sweets easily on my phone or laptop.
* **As a customer**, I want to add or remove sweets in 50g scoops and see my total weight and price update live.
* **As a customer**, I want to choose my preferred packaging (jar, window box, or pouch) and see a clear summary of my order before confirming.

### Developer Goals
* **As a developer**, I want to build a clean, responsive two-page application using semantic HTML5, CSS3, and vanilla JavaScript.
* **As a developer**, I want to prevent invalid orders (such as 0g empty boxes or weights over 2kg) with clear on-screen feedback.

## Features

* **Landing Page & Navigation (`index.html`):** Clean hero banner introducing Sweet & Sprinkle with a direct call-to-action button into the mix builder.
* **Interactive Pick 'n' Mix Grid (`build.html`):** Nine sweet varieties arranged in a responsive 3x3 grid with circular icon badges and `+` / `-` buttons for 50g quantity steps.
* **Live Weight & Proportional Price Calculator (`js/script.js`)**: Updates individual card weights, total box weight (capped at 2000g), and running cost (`£4.00` for 300g, `£7.00` for 500g, `£13.00` for 1kg, `£26.00` for 2kg, plus 75p per 50g step in between them).
* **Packaging Selector & Itemised Order Confirmation:** Validates that at least 50g is selected, reads the chosen radio button packaging option, and generates an itemised order summary on screen.
* **Custom 404 Error Page (`404.html`):** Catches broken links and guides visitors safely back to the homepage.


## MoSCoW Prioritization

* **Must-Have (Core MVP):** Responsive 3x3 sweet grid, 50g `+` / `-` weight controls, live price calculator, packaging selector, and empty-cart validation.
* **Should-Have:** Proportional 75p-per-50g step pricing between bundle deals, 2kg maximum box limit, and an itemised order receipt on screen.
* **Could-Have (Future Enhancements):** Dietary filter badges (Vegan / Halal / Gluten-Free) , custom gift note input, and local storage to save a customer's box on page refresh.


## Design Choices

* **Colour Scheme:**
  * `#ff006f` (Vivid raspberry Pink) – Used for the brand logo, primary call-to action buttons, and sidebar accent border.
  * `#5141ff` (Electric Violet blue) – Used for navigation hover states, eyebrow subheadings, and confirmation text.
  * `#1a252f` (Dark Charcoal) – Used for body copy to maintain high contrast and readability against the `#fbfbfe` off-white background creating the flexibility for all.
* **Responsive Layout:** Built with CSS Grid (`grid-template-columns: 2fr 1fr`) on desktop, automatically stacking into a single column below `768px` for mobile screens.

### Wireframes
Before building the site properly, I made basic low-fidelity wireframes in Figma for both desktop and mobile screens to plan out where everything would sit:

* **Home Page (Desktop & Mobile):**
  ![Home Desktop Wireframe](images/home-wireframe.png)
  ![Home Mobile Wireframe](images/home-mobile-wireframe.png)
* **Mix Builder Page (Desktop & Mobile):**
  ![Builder Desktop Wireframe](images/builder-wireframe.png)
  ![Builder Mobile Wireframe](images/builder-mobile-wireframe.png)


**Changes Made From Initial Wireframes:**
* Switched the mobile sweet cards from one big stacked list into a compact `3x3` grid after testing on mobile view so people don't have to scroll ages to pick sweets.
* Added an Occasion Gifts & Event Candy Carts section underneath the homepage welcome card fill the space nicely , show off, bring attention to party/event orders.
* Changed the fonts to Google Fonts (`Poppins` and `Nunito`) and deepened the pink shade to `#d6005d` after DevTools flagged low contrast.



## Technologies Used

* **HTML5:** Semantic structure (`header`, `nav`, `main`, `section`, `footer`) and custom `data-sweet` attributes.
* **CSS3:** Custom `:root` colour variables, CSS Grid, Flexbox, and responsive media queries.
* **JavaScript (ES6):** DOM manipulation (`querySelectorAll`, `getElementById`), event listeners, loops, and conditional pricing logic.
* **VS Code, Git & GitHub:** Code editing, version control, and GitHub Pages hosting.



## Testing & Bugs Fixed

### Manual & Responsive Testing
* Tested all `+` and `-` quantity buttons across all nine sweet cards to confirm accurate 50g increments and zero-gram floor protection.
* Tested empty-box submission (`0g`), 2kg maximum weight cap (`2000g`), and packaging radio selections in Chrome and Edge DevTools.
* Verified mobile (`375px`), tablet (`768px`), and desktop (`1440px`) layouts using browser device emulation.

### Bugs Fixed During Development
* **HTML Structure & Viewport:** Fixed a `charset` typo, corrected mobile viewport `initial-scale` from `0.1` to `1.0`, fixed the broken navigation link to `build.html`, and moved `<footer>` inside `<body>`.
* **Grid Alignment on 9th Card:** Fixed a misplaced closing `</div>` tag above the Foam Bananas card that caused it to stretch full-width outside the 3x3 grid.
* **Hero Button Spacing:** Separated `.hero p` from `.hero h1` in `css/style.css` to add a `20px` bottom margin above the main call-to-action button.
* **Proportional Pricing Tiers:** Updated the JavaScript pricing logic to add 75p per 50g between bundle weights and capped total box weight at 2000g.
* **WCAG AA Colour Contrast:** During testing, the pink price pills and hero text had insufficient contrast against the background. Adjusted the text and background colour values to meet WCAG AA accessibility standards.
* **Typography & Readability:** Updated the hero heading font from Fredoka to Poppins Extra-Bold and tightened the line-height and font-weight to improve visual hierarchy and readability across screen sizes.
* **Mobile Navbar & 3x3 Grid Layout:** On narrow mobile viewports (`375px`), navigation links wrapped awkwardly and single-column sweet cards required excessive scrollings.   
 Updated the `@media (max-width: 600px)` rules to stack the navbar cleanly and display a compact `3x3` sweet selection grid.
* **Google Fonts Stylesheet URL & Duplicate `</head>` Tag:** Fixed an incomplete Google Fonts `<link>` path that prevented `Poppins` and `Nunito` from loading on mobile browsers, and removed a duplicate closing `</head>` tag for `index.html`.
* **Mobile Browser CSS Caching on GitHub Pages:** Verified live stylesheet updates after pushing to GitHub Pages by testing with cache-busting query strings (`?v=...`) and private browsing tabs.
* **Root File Structure (`404.html` & `README.md`):** Noticed `404.html` and `README.md` were accidentally placed inside subfolders (`404.html/404.html` and `README.md/README.md`), preventing GitHub Pages from serving the custom 404.htl page and displaying the README on the repository homepage. Moved both files to the root directory and updated relative image paths.





### Functional Testing Table

### Functional Testing Table

| User Story / Feature Tested | Action Taken | Expected Result | Actual Result | Result |
| :--- | :--- | :--- | :--- | :--- |
| Empty Mix Validation | Click **Confirm Mix** at 0g | Displays red warning asking user to add at least 50g first | Red warning shown and order stopped | Pass |
| Exact 2 kg (2,000g) Limit | Add sweets up to 2,000g and click **Confirm Mix** | Accepts exact 2,000g mix and confirms at £26.00 | Confirmed 2,000g order cleanly | Pass |
| Exceeding 2 kg Limit | Reach 2,000g and click `+` again | Stops at 2,000g and displays clear limit warning | Blocked 2,050g scoop and showed limit message | Pass |
| Multi-Sweet Itemised Receipt | Select Cola Bottles (150g), Fizzy Cherries (200g), and Window Box. then click **Confirm Mix** | Lists each sweet and weight, packaging, total weight (350g), and price (£4.75) | Displayed full itemised sweet list, packaging, weight, and price | Pass |
| Reset Box Button | Add sweets and click **Reset Box** | Resets all sweet cards, total weight, price, and messages back to 0g / £0.00 | Everything reset to zero immediately | Pass |
| Keyboard & Screen Reader Access | Tab through buttons and check `+` / `-` `aria-label` descriptions | Visible focus outline on buttons and clear sweet labels for each button | Focus outline visible and descriptive labels working | Pass |
| Custom 404 Page Recovery | Open `404.html` and click **Back to Home** | Loads custom 404 page and returns cleanly to `index.html` | Returned to homepage cleanly | Pass |


### Validation & Lighthouse Checks

* **W3C HTML & CSS Validators:** Checked `index.html`, `build.html`, and `css/style.css` for valid syntax and proper tag nesting.
* **JavaScript (JSHint):** Checked `js/script.js` with ES6 enabled; zero critical errors found.
* **Chrome Lighthouse Audit:** Checked Performance, Accessibility, Best Practices , and SEO across desktop and mobile views (high contrast `#1a252f` text and semantic landmarks ensure strong accessibility).
**WCAG AA Colour Contrast Warnings**
   * **Issue:** Chrome DevTools Lighthouse/Issues flagged insufficient contrast (`3.83:1`) for the original bright raspberry pink (`#ff006f`) on white backgrounds and on `.price-pill` badges (`3.47:1`).
   * **Fix:** Darkened `--brand-pink` in `:root`  `#d6005d` (`4.58:1` contrast ratio) and updated `.price-pill` text to `#b8004f` to meet WCAG AA accessibility standards.



## Deployment

### Deploying to GitHub Pages
1. Open the repository on GitHub (`ashax01/sweet-and-sprinkle`) and click **Settings**.
2. Select **Pages** from the left-hand menu under **Code and Automation**.
3. Under **Branch**, select **`main`** and folder **`/ (root)`**, then click **Save**.
4. Refresh the page after 1–2 mins to access the live deployed URL (`https://github.io`).

### Running Locally in VS Code
1. Clone or download the repository and open the folder in Visual Studio Code.
2. Right-click `index.html` and select **Open with Live Server** to preview the site locally and see if any bugs.



## Credits & Acknowledgements

* **Code Institute:** Course materials and Project 2 guidelines for HTML5, CSS3, and JavaScript DOM manipulation.
* **W3Schools & MDN Web Docs:** Reference documentation for CSS Grid, Flexbox, media queries, and JavaScript event listeners.
* **Stack Overflow:** Community troubleshooting examples for CSS grid alignment and DOM event handling.
* **AI Study Tools:** Used as learning aid to clarify JavaScript concepts and help debug layout and pricing logic issues.
* **Images & Media:** Hero pick-and-mix sweet imagery sourced from [Unsplash](https://images.unsplash.com/photo-1576712967455-c8d22580e9be?q=80&w=1170&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D) (free Unsplash licence).
* **Icons & Symbols:** Standard Unicode emoji characters used for sweet card icons. 



 
