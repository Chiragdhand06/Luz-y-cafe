# Luz y Café

A responsive café website for **Luz y Café**, a cozy coffee shop in Ludhiana, Punjab. The project is built with plain HTML, CSS, and JavaScript so it can be opened directly in a browser or deployed as a static site with GitHub Pages.

## Features

- Warm, responsive café landing page with hero section and image gallery
- Full food and drinks menu organized by category
- Add-to-cart experience with quantity controls and persisted cart data
- Checkout flow for pickup or delivery orders
- Table reservation form with client-side validation and WhatsApp handoff
- Contact information and mobile-friendly bottom navigation
- No build step or backend required

## Project files

| File | Description |
| --- | --- |
| `index.html` | Main entry point for the website and GitHub Pages |
| `cafe landing.html` | Original landing page source |
| `menu.html` | Standalone full menu page |
| `style.css` | Shared responsive styles and component layout |

## Run locally

Open `index.html` in any modern browser. For the best local development experience, serve the folder with a simple static server, for example:

```bash
python -m http.server 8000
```

Then visit <http://localhost:8000>.

## Deploy with GitHub Pages

1. Push the repository to GitHub.
2. Open **Settings → Pages** in the repository.
3. Select **Deploy from a branch**, choose `main`, and select the `/ (root)` folder.
4. Save and open the published URL shown by GitHub.

## Notes

- Menu and gallery photos are loaded from Unsplash and Pexels, so an internet connection is needed for those images.
- Cart data is stored in the browser's `localStorage`; it is not connected to a payment or order-management backend.
- Update the contact details, opening hours, prices, and WhatsApp number in the HTML before production use.

## License

This project is provided for personal and educational use. Replace third-party images with assets you have permission to use before commercial deployment.
