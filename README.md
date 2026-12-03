# The Cleaning Agent — Website

Static, multi-page website for **The Cleaning Agent**: professional cleaning, landscaping and waste management in Port Moresby, Papua New Guinea. The business is 100% PNG-owned and IPA registered.

The site is plain HTML and CSS with a little JavaScript. It needs no build step and no dependencies.

## Pages

| File | Page |
| --- | --- |
| `index.html` | Home |
| `services.html` | Services overview |
| `commercial-cleaning.html` | Commercial cleaning |
| `residential-cleaning.html` | Residential cleaning |
| `landscaping.html` | Landscaping |
| `waste-management.html` | Waste management |
| `projects.html` | Recent projects (with category filter) |
| `about.html` | Mission, vision, values and management team |
| `contact.html` | Contact details and quote request form |

Shared styles are in `assets/site.css`, and the logo and photos are in `assets/`. Brand: Montserrat, Deep Blue `#1E3A6D`, Ocean Blue `#2F8FCC`, Sky Blue `#6EC1E4`, Fresh Green `#66B406`.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## Deploy

Any static host works. For **GitHub Pages**: go to Settings → Pages, choose *Deploy from a branch*, then pick `main` and the `/ (root)` folder.

## To do before going live

- **Quote form:** it currently opens the visitor's email app with the request pre-filled to `tcapng@gmail.com`. To receive submissions directly, point the form at a service such as Formspree or Netlify Forms.
- **Social links:** the Facebook and LinkedIn buttons link to the sites' home pages. Replace them with the business's own page URLs (search for `facebook.com` and `linkedin.com`).
- **Contact details:** confirm the phone, email and address. The brand guidelines list `info@thecleaningagent.com.pg` and the domain `thecleaningagent.com.pg`.
