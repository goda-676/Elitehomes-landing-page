# EliteHomes - Real Estate Landing Page

A responsive real estate landing page built with Bootstrap 5 and a little pure CSS.

## Sections

- Navbar with a Properties mega menu
- Home (hero with property search form and stats)
- Featured Properties
- Services (tabs: Buying, Selling, Renting, Investing, Commercial)
- Testimonials (carousel)
- Frequently Asked Questions (accordion)
- Contact (cards, information, message form)
- Footer

## Technologies

- HTML5
- Bootstrap 5.3.9 (grid, navbar, dropdown, tabs, carousel, accordion, forms, utilities)
- Font Awesome 7.3.1 (icons)
- Pure CSS (transition, transform, ::before, ::after, custom colors)
- A short JavaScript block for the mega menu position and image fallback

## Project Structure

```
Quiz Route/
    index.html
    README.md
    css/
        bootstrap.css
        all.min.css
        style.css
        media.css
    js/
        bootstrap.bundle.js
    Images/
    webfonts/
```

## CSS Files

| File | Purpose |
|---|---|
| bootstrap.css | Bootstrap framework |
| all.min.css | Font Awesome icons |
| style.css | Main project styles and the Properties mega menu |
| media.css | Responsive styles and size adjustments |

Load order in `index.html`: bootstrap.css, all.min.css, style.css, media.css.

## How to Run

1. Keep the folder structure exactly as shown above.
2. Open `index.html` in a browser (or use the Live Server extension in VS Code).

## Notes

- Fonts are loaded from Google Fonts (Inter), so an internet connection is needed for them.
- The `webfonts` folder must stay next to the `css` folder so the icons load.
- The page is responsive from mobile to large desktop screens.
