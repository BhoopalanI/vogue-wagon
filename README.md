# Vogue Wagon

Website for Vogue Wagon: a fashion subscription with a personal stylist, fitted outfits, professional laundry and ironing, and pickup and delivery.

## About the site

- One self-contained `index.html` file (HTML, CSS and JavaScript inline). No build step.
- Single-page app with hash routes: `#home`, `#how`, `#plans`, `#services`, `#contact`.
- Responsive, with a collapsing menu below 860px. Follows the system light or dark mode.
- Fonts load from Google Fonts (Cormorant Garamond, Manrope).

## Run locally

Open `index.html` in a browser, or serve the folder:

```
npx serve .
```

## Before launch

- Replace the placeholder phone, email and hours on the Contact page.
- Check the FAQ answers against your actual policies.
- The contact form is a demo: it checks the fields and shows a thank-you, but sends nothing. Connect it to a form service (for example Formspree or Netlify Forms) or your own backend in the submit handler at the bottom of `index.html`.
- Plan prices and set counts are in the `plans` array in the script.

## Deploy

Any static host works: GitHub Pages (Settings → Pages → deploy from branch, root), Netlify or Vercel.
