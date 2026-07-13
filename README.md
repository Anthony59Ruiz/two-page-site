# Summit Comfort Heating & Cooling — Demo Site

A simple, responsive two-page marketing website for a **fictional HVAC company**,
built with plain HTML and CSS (no build step, no dependencies).

**🌐 Live site:** https://anthony59ruiz.github.io/two-page-site/

Deployed automatically to GitHub Pages via [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml)
on every push to `main`.

> ⚠️ Summit Comfort is not a real business. All names, prices, reviews, phone
> numbers, and addresses are fictional and for demonstration only.

## Pages

| Page | File | Purpose |
| --- | --- | --- |
| **Landing** | `index.html` | Hero, service overview, how-it-works, testimonial, and calls-to-action. |
| **Services & Pricing** | `services.html` | À-la-carte service pricing, maintenance plan tiers, FAQ, and an online **booking** form. |

The booking call-to-action lives at `services.html#booking`. The form is a
front-end demo — it shows a success state on submit and does **not** send data.

## Run it

No server needed — just open the file:

```bash
open index.html        # macOS
```

Or serve it locally:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Structure

```
.
├── index.html      # Landing page
├── services.html   # Services & Pricing + booking form
├── styles.css      # Shared styles (design tokens, layout, components)
└── README.md
```

## Customizing

- **Brand & colors:** edit the CSS variables in `:root` at the top of `styles.css`.
- **Copy, prices, contact info:** edit the HTML directly.
- **Booking:** wire the form in `services.html` to a real endpoint (e.g. Formspree,
  Netlify Forms, or your own API) by replacing the `handleBooking` script.
