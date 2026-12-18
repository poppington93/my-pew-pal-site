# mypewpal.org

Static site for the My Pew Pal app. No build step: open `index.html`, or run
`python3 -m http.server` here and visit http://localhost:8000.

The look follows the app's sketchbook style: night-sky navy, cream paper,
torn-paper edges, Fredoka for titles (OFL, `fonts/OFL-Fredoka.txt`) and
Atkinson Hyperlegible for body text.

- `css/site.css` is shared by every page.
- `img/shots/` holds the App Store 6.9-inch screenshots (Drive: "store media
  2026-12-03" > iphone69), resized to 540 x 1173 WebP. Replace them when the
  store art changes and keep the file names in order.
- `img/levi/` comes from the app repo (Pew-Pal-Expo, `assets/art/levi`). The
  site uses the cartoon Levi art only, not the painted story pictures.
- `privacy.html` and `support.html` carry the policy text from the
  Sermon-Sidekick repo (`portal/pewpal-privacy.html`, `portal/pewpal-support.html`).
  Change the wording there and here together.
- Links to `privacy` and `support` have no `.html`; GitHub Pages and Cloudflare
  both serve the clean URL.
