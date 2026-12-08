# contact-card

Business-card contact pages for Enterlabs, served by the Cloudflare Worker `enterlabs`.

| Person | Page |
| --- | --- |
| David Jendra, COO & Co-Founder | `public/david/index.html` → `/david` |
| Indi Bintang, Commercial Lead | `public/indi/index.html` → `/indi` |
| Claudio Perlini, CEO & Co-Founder | `public/claudio/index.html` → `/claudio` |

`/` redirects to enterlabs.ai. Unknown paths show `public/404.html`.

## Deploy
From this folder: `npx wrangler login` once, then `npx wrangler deploy`. Config is in `wrangler.jsonc`.
To redeploy on every push instead, connect the Worker to the repo (Cloudflare → Workers & Pages → enterlabs →
Settings → Build) with root directory `contact-card`.

## Add or edit a person
- Edit: change the text in `public/<name>/index.html` and push. The QR keeps working because the path stays the same.
- Add: copy a folder, e.g. `public/david` → `public/budi`, edit it, push, then make a QR (below).

## QR codes
```
pip install segno
python tools/make_qr.py https://<your-domain>/david
```
Use the SVG for print, at least 2.5 cm wide, with the white margin kept.
Never rename a path (`/david`, `/indi`) or change the domain after cards are printed.
