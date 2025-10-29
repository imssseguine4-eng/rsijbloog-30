# Risij.uk Static Blog - GreenSoul Theme

This is a pure HTML and CSS static blog created for Risij.uk. It is designed to be a fast, SEO-friendly, and responsive platform to share information about weekly supermarket offers, with all content in French.

## Project Overview

*   **Frameworks:** None. This project uses pure, semantic HTML5 and modern CSS3.
*   **Styling:** Custom CSS using Flexbox and Grid for a responsive, mobile-first layout. No CSS frameworks or libraries are used.
*   **Dependencies:** None, except for the "Merriweather" font loaded from Google Fonts for better typography.
*   **Language:** French
*   **Theme:** GreenSoul (Light, natural, clean)
*   **Font:** Merriweather (Serif)
*   **Tone of Voice:** Friendly & Casual

## File Structure

The project is organized into several HTML files and a single CSS file for styling:

```
/
|-- index.html             # Homepage (Accueil)
|-- offers.html            # Offers landing page (Offres)
|-- news.html              # News/Blog landing page (Actualités)
|-- about.html             # About Us page (À propos)
|-- contact.html           # Contact page
|
|-- styles.css             # All CSS styles for the entire site
|
|-- aldi-offers.html       # Article page for Aldi
|-- asda-offers.html       # Article page for Asda
|-- co-op-offers.html      # Article page for Co-op
|-- costco-offers.html     # Article page for Costco
|-- farmfoods-offers.html  # Article page for Farmfoods
|-- iceland-offers.html    # Article page for Iceland
|-- lidl-offers.html       # Article page for Lidl
|-- morrisons-offers.html  # Article page for Morrisons
|-- sainsburys-offers.html # Article page for Sainsbury's
|-- spar-offers.html       # Article page for Spar
|-- tesco-offers.html      # Article page for Tesco
|-- waitrose-offers.html   # Article page for Waitrose
|
`-- README.md              # This file
```

## How to Use

1.  **Clone/Download:** Get all the files and place them in a single folder.
2.  **View:** Open `index.html` in any modern web browser to view the homepage.
3.  **Navigation:** All pages are linked together through the navigation menu, article links, and footer links.
4.  **Deployment:** These files can be deployed to any static web hosting service (like Netlify, Vercel, GitHub Pages, or a traditional web server) without any build process.

## Design Choices

*   **Mobile-First:** The CSS is written to support small screens by default and then scales up for larger screens using media queries.
*   **CSS Variables:** The `styles.css` file uses CSS custom properties (variables) for the color scheme and font families, making it easy to change the theme.
*   **Semantic HTML:** Tags like `<header>`, `<nav>`, `<main>`, `<article>`, `<aside>`, and `<footer>` are used to improve accessibility and SEO.
*   **Accessibility:** Efforts were made to ensure good color contrast, keyboard-navigable links, and semantic structure.