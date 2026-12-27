# Bakistry Planet

Bakistry Planet is a responsive, six-page bakery website built with semantic HTML5 and CSS. It introduces the bakery, showcases its products and gives visitors sample contact and registration forms.

## Pages

| Page | File | What it contains |
| --- | --- | --- |
| Home | `index.html` | Bakery introduction, hero image, highlights and links to explore |
| About | `pages/about.html` | Bakery story, mission and values |
| Services | `pages/vision.html` | Three sample products and order enquiry link |
| Gallery | `pages/gallery.html` | Six bakery photos with captions |
| Contact | `pages/feedback.html` | Sample address, email, phone, hours and contact form |
| Food to Your Mood | `pages/food-to-your-mood.html` | Select a mood to get a matching bakery treat suggestion |
| Registration | `pages/registration.html` | Registration form with name, email, password and interests |

## Project files

- `index.html` — Home page
- `pages/` — The five linked information and form pages
- `pages/food-to-your-mood.html` — Interactive mood-based treat suggestions
- `pages/registration.html` — Bakery community registration form
- `images/bakistry-planet-mark.svg` — Original bakery-and-Saturn logo mark used across the site
- `images/heart-cake-pinterest.jpg` — Heart-shaped cake photo used on Home, from the supplied Pinterest reference
- `images/galaxy-cupcakes.jpg` — User-provided Galaxy Cupcakes photo used in the gallery
- About page cake and pie images — Pinterest-hosted images linked to their source pins
- `css/styles.css` — Shared colors, typography, layout, forms and responsive styles

## Preview locally

From the repository root, start Python's built-in static server:

```powershell
python -m http.server 8000
```

Open <http://localhost:8000> in a browser. Press `Ctrl+C` in the terminal to stop the server. No npm install or build step is required. Internet access is needed for Google Fonts and remote Pinterest photos.

## Deploy with GitHub Pages

The Pages workflow publishes the repository root, including `index.html`, on pushes to `main`. It can also be run manually from `main` in the Actions tab. The `github-pages` environment currently allows deployments only from `main`, so changes on another branch cannot deploy until they are on `main`. In **Settings → Pages → Build and deployment**, set the source to **GitHub Actions** if it is not already selected. After a successful deployment, GitHub shows the site URL in the workflow run and Pages settings.

All page, stylesheet and local image links are relative, so they also work when the site is served from the repository's GitHub Pages subpath.

## Forms and sample details

The contact and registration forms are front-end demonstrations only. They do not send or store submissions, and the registration form does not create accounts. The contact address, phone number and email are sample project details. Do not enter real passwords or sensitive information.

## Responsive layout

The shared stylesheet adapts the navigation, page layouts, product cards, gallery and forms for mobile and desktop widths. For project screenshots, open each of the six pages at desktop width, capture the page header, main content and footer, then repeat at a mobile width to show the responsive layout.

## Image credits

Most bakery photos are loaded from Unsplash image URLs and require an internet connection. The original Bakistry Planet logo is a local SVG mark used in page headers and footers, inspired by bakery and Saturn motifs. The Home heart cake, Supernova Swirls photo and Veloria Doughs image are stored locally in `images/`. About page treat images and the Space-Cadet Squares, Tarte Clair de Lune and Nightfall Boule gallery photos load from Pinterest image URLs; About page images link to their source pins, while the Gallery page has no Pinterest click-through links. Internet access is required to display Pinterest-hosted images. The website is a student demonstration project.
