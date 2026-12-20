# SSRAY Global Private Limited: Website

Static company website (facility management, manpower and IT services). Plain HTML, CSS and JavaScript. No build step, no dependencies.

## Files
- `index.html`: the whole website (all pages are inside it and switch by URL hash)
- `favicon.svg`: browser tab icon
- `404.html`: not-found page
- `robots.txt`: search engine rules
- `.nojekyll`: lets GitHub Pages serve files as they are

## Run locally
Open `index.html` in a browser, or run `python3 -m http.server 8000` and visit http://localhost:8000

## Edit company details
Open `index.html`, search for `var COMPANY=`. Change email, phone, address, CIN, GST, PAN, Udyam and WhatsApp there. Leave GST, Udyam or WhatsApp empty to show "Available on request" or hide the WhatsApp button.

## Edit services
Search for `var FM=` (facility) and `var IT=` (IT) for the service list. Detail pages are the `A("fm",...)` and `A("it",...)` blocks.

## Deploy (free)
GitHub Pages: Settings > Pages > Deploy from branch > `main` / root. Netlify or Vercel: import the repo, no build command, publish directory `/`.

## Notes
- The enquiry form opens WhatsApp (wa.me) with the message pre-filled for the number in `COMPANY.whatsapp`; the visitor taps Send. Email is offered as a fallback.
- Fonts load from Google Fonts, so internet is needed for the intended look.
