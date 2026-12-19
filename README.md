# Gaurav Chhajer | Software Engineer

A responsive profile card showcasing my work in full stack web development, REST API integration, and product prototyping. [index.html](index.html) contains all the HTML, CSS, JavaScript, and SVG artwork.

## Run locally

Download the repository and open `index.html` in a browser. No build step, dependencies, or local server are required.

## Explore the card

- **Theme** follows your system preference until you choose light or dark mode. The card remembers your choice when browser storage is available.
- **Landscape** changes from day to night when you toggle the theme. The animations respect reduced-motion preferences.
- **Skills** open one at a time to reveal a description and proficiency bar. Use Tab to move between controls, Enter or Space to activate a button, and Escape to close the panel and return focus to its button.
- **Contact** links open GitHub, LinkedIn, or your email app. The Copy email button announces the result to screen readers.

## Customize

Edit `index.html` and refresh the browser to see changes.

- Update the initials, name, role, bio, and contact links in the profile section. Copy email reads the address from the `mailto:` link.
- Edit each skill button's `data-description` and `data-level` attributes. The current percentages are examples. Use a number from 0 to 100.
- Keep the page title, description, Open Graph tags, and Twitter card tags in sync when changing the profile.

## Browser checks

Tested in Microsoft Edge at 320, 375, 768, and 1440 pixels in both themes. Checks covered horizontal overflow, contrast, keyboard navigation, focus restoration, theme persistence, and skill interactions. Clipboard tests simulated both the Clipboard API and its fallback.
