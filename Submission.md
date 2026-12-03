# CSS Assignment Submission

**Name**: Daniel Ike-mbah
**Assignment** number: 3.1
**GitHub repository URL**: [https://github.com/Ike-mbah]
**Live preview URL**: [(https://ike-mbah.github.io/Css-selector-Live-website/)]
**Compulsory platform**: LinkedIn & X
**Direct social post URL**: [(https://lnkd.in/p/eCny_GBb)]

## What I built

I transformed my Module 02 personal portfolio HTML page into a styled webpage using an external `style.css` file. I styled the typography, navigation bar, focus-area list, profile figure, links, buttons, and overall spacing, and added a 3-product section (`Laptop`, `Keyboard`, `Mouse`) featuring one highlighted item and one out-of-stock disabled button.

## What I learnt (at least three points)

1. **Separating structure from design:** Linking an external `style.css` file keeps HTML focused on semantic content while controlling layout, colors, and typography in one place.

2. **CSS specificity in action:** ID (`#products`) and class (`.featured`) selectors override general element rules (`article`, `button`) when styling specific components.

3. **Targeting elements without extra classes:** Using descendant (`#products button`), child (`article > h3`), structural pseudo-classes (`:first-of-type`, `:last-of-type`), state pseudo-classes (`:hover:not(:disabled)`), and pseudo-elements (`::first-letter`) keeps HTML clean.

## Biggest problem and how I fixed it

Initially, hovering over the out-of-stock Mouse button still triggered the active button hover color. I fixed this by chaining `:hover:not(:disabled)` on `#products button` so only enabled buttons respond to cursor hover.

## Evidence

- Screenshots: <img src="./Screenshots/before screen.png" alt="Before Website Screenshot"> and <img src="./Screenshots/after screenshot.png" alt="After Website Screenshot">

- Required exercise/game proof: <img src="./Screenshots/css diner complete.png" alt="CSS Diner Completion"> (all 32 levels completed)

- Relevant report file: `ANSWERS.md`
