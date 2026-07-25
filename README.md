# AI Ready Pilipinas — Landing Page

Landing page for **AI Ready Pilipinas**, the Philippine implementation of the
**AI Ready ASEAN** programme of the ASEAN Foundation, supported by Google.org
through the AI Opportunity Fund 3.0 and coordinated regionally by AVPN.
Implemented in the Philippines by **SmartCT**, September 2026 – July 2028.

> **Status: mock-up.** This is a draft landing page prepared for the
> Milestone 1 submission and is still subject to change. The final URL and
> the AVPN gateway integration are to follow. Brand marks are typeset in CSS
> as stand-ins — no image assets are used yet.

## What's on the page

- Hero and programme overview
- The four training tracks: AI Para sa Guro, AI Ready Iskolar (Gemini and
  DeepMind tracks), and AI Para sa Mananaliksik
- Training modules (Google Gemini and Google DeepMind course lists)
- The registration journey, from the AI Opportunity Fund gateway through to
  the SmartCT completion certificate
- A progress dashboard placeholder and partner bar

## Structure

```
├── index.html                    # single-page site
├── static/assets/css/styles.css  # all styling; brand marks and geometry in CSS
└── CNAME                         # custom domain: aireadyph.smartct.org
```

## Development

The site is plain HTML and CSS with no build step. To preview locally, serve
the folder with any static file server, e.g.:

```sh
python3 -m http.server 8000
```

then open <http://localhost:8000>.

Web fonts (Poppins, Inter) load from Google Fonts, so an internet connection
is needed for full-fidelity rendering.

## Deployment

Deployed as a static site (GitHub Pages) on the custom domain
`aireadyph.smartct.org` via the `CNAME` file.
