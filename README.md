# obvertor-site

The website for **Obvertor** at <https://obvertor.com>: the home page, Mac pricing and checkout, support and the privacy policy.
This file is for whoever works on the site next, a person or an AI agent. The second half is a brief for linking to
Obvertor from other websites (a portfolio, for example).

## How the site works

- Plain static files, no build step. Edit a file, commit, push to `main`, and GitHub Pages publishes it in about a minute.
- `CNAME` holds the custom domain (`obvertor.com`). HTTPS is enforced; `www.obvertor.com` redirects to it.
- The Mac release is coming soon. New downloads and sales are paused. The Mac app is a private download delivered after a verified payment.
  Keep all app archives, customer records, private keys, Stripe credentials and activation codes off the public site.
  The website contains the public link to Stripe only after checkout is enabled.

| File | What it is |
|---|---|
| `index.html` | The home page. One file: styles in a `<style>` block, no framework. |
| `support.html`, `privacy.html` | Support page and privacy policy. Apple's App Store listing links to both: keep the URLs. |
| `404.html` | Shown for missing pages. |
| `img/` | Screenshots (`mac-*.jpg`, `iphone-*.jpg`, `ipad-*.jpg`), the social card `og.jpg` (1200 × 630) and `icon-1024.png`. |
| `favicon.svg`, `favicon.png`, `apple-touch-icon.png`, `icon.png` | The app icon as tab icon and header logo. |
| `robots.txt`, `sitemap.xml` | For search engines. Add new pages to `sitemap.xml` and update `lastmod`. |
| `google8b17550efa5dc3e4.html` | Google Search Console ownership file. **Do not delete it**: verification is lost if it goes. |
| `<meta name="msvalidate.01">` in `index.html` | Bing Webmaster Tools ownership tag. **Do not remove it**, for the same reason. |

## When a new Mac version ships

1. Prepare the signed, notarized package on the private delivery service. Confirm the correct price, account, payment processing, download and activation before launch. Check for previous public download links and release assets.
2. Update the Mac version and requirements in the hero, purchase section, JSON-LD and checkout intent event in `index.html`. Keep the Mac price consistent in text, metadata, structured data and Stripe.
3. In a separate deployment copy only, enable the `#buy-mac` link with the verified Stripe Payment Link after successful end-to-end checks. Keep the header and hero linked to `#purchase`. Check support and privacy pages before publishing.
4. Keep confirmation and activation pages separate from this public site. Do not put tracking scripts on them.

When the iPhone and iPad app is approved, replace the two "coming soon to the App Store" notes and the dashed
"Coming soon" box in the purchase section with the App Store link.

## Analytics

- **Google Analytics 4**, property "Obvertor", web stream `obvertor.com`, Measurement ID `G-6F5W9GP1W1`. It lives in the
  site owner's existing Google Analytics account, beside their other sites.
- The tag is in the `<head>` of `index.html`, `support.html` and `privacy.html`. A new page needs the same snippet.
- The `checkout_intent_mac` event counts attempts to open Stripe checkout from an enabled link. Use Stripe’s paid orders for sales figures. Never send order identifiers or license codes to Analytics.
- `privacy.html` has a "This website" section that says the site uses Google Analytics. The apps themselves have no
  analytics; keep that distinction if either changes.
- There is no cookie consent banner. If the site gets meaningful traffic from the EU or UK, add one (with Google's
  consent mode) or switch to a cookieless analytics tool.

## Search (SEO)

- **Google Search Console**: property `https://obvertor.com/` (URL prefix), verified by the HTML file above, in the same
  Google account. `sitemap.xml` is submitted. Indexing of the home page was requested on 2026-12-04.
- Each page has a unique `<title>`, a meta description and a canonical link. The home page also has Open Graph and
  Twitter card tags (image `img/og.jpg`) and JSON-LD structured data (`SoftwareApplication`, Mac price USD 100; `Organization`;
  `WebSite`). Keep one `<h1>` per page and real `alt` text on images.
- **Bing Webmaster Tools**: site `https://obvertor.com/`, verified by the `msvalidate.01` meta tag in `index.html`, under
  the owner's sign-in. `sitemap.xml` was submitted on 2026-12-04. Bing also feeds DuckDuckGo and Yahoo.
- The best thing for ranking now is links from other sites, which is what the brief below is for.

---

# Brief: linking to Obvertor from other websites

For the agent adding Obvertor to the owner's portfolio and other sites.

## What Obvertor is

Obvertor is an **AI-first parametric CAD app for Mac, iPhone and iPad**. You describe what you want to build and the AI
designs it with you on a live model: the parts, a working assembly with joints and motion, fabrication-ready drawings
and 3D-print files. Then you refine it by pointing at a part or a face and saying the change. It is also a full CAD
program by hand, with an interface that will feel familiar to Inventor and SolidWorks users.

- **Made by:** Crown Creek Capital LLC.
- **Mac price** — $100 USD once for one Mac. Includes all CAD, assembly kit and video tools. The buyer receives a private download and activation code after payment. Activate online and work offline. Local FFmpeg is required for videos. Optional external AI services may charge separately.
- **Mac status** — Version 1.1.0 for Apple silicon with macOS 13 or later is staged. Verify availability before advertising the release.
- **Mobile status** — Use "coming soon to the App Store" for iPhone and iPad. Do not link an App Store
  page until one exists.
- **Link to:** <https://obvertor.com/> (always this URL, with https and without www, so that every link counts toward
  the same page). Do not link straight to the zip file: it changes with each version.

## Copy you can use

**One line:** Obvertor is AI-first CAD for Mac, iPhone and iPad: describe what you want to build and it designs the
parts, the assembly, the drawings and the print files with you.

**Short paragraph:** Obvertor turns a plain-language prompt into a full working assembly. The AI models every part,
puts the assembly together with joints that move, checks for collisions and stress, and drafts fabrication-ready
drawings and 3D-print files. You steer by pointing at the model and saying what to change. It is a complete parametric
CAD program underneath. Obvertor Pro for Mac costs $100 USD once.

**Features worth naming:** prompt-to-assembly design · refine by pointing and talking (voice on iPhone) · joints,
motion and automatic collision checks · stress analysis fed back to the AI · drawings that dimension themselves, with
balloons and a parts list · one-PDF build package · 3D-print export laid out for your printer · STEP, STL, 3MF and PDF.

**Good link text:** "Obvertor — AI-first CAD", "Obvertor, an AI CAD app for Mac and iPhone". Avoid "click here".

Claims to keep honest: the tagline "weeks of modeling and drawings become an hour of creating" is the owner's own
pitch, not a measured figure. Whole-product design needs a connected Claude (or ChatGPT on a Mac); the built-in
assistant does simple, clearly said jobs and shows how to do the rest.

## Screenshots and logo

All of these are public and can be hot-linked or copied. They are real screenshots of the app.

| What | URL | Size |
|---|---|---|
| Mac: the assistant building a part from two typed sentences (best single image) | <https://obvertor.com/img/mac-assistant.jpg> | 1456 × 839 |
| Mac: engine assembly in an automatic exploded view | <https://obvertor.com/img/mac-exploded.jpg> | 1456 × 839 |
| Mac: drawing with balloons, parts list and title block | <https://obvertor.com/img/mac-drawing.jpg> | 1456 × 839 |
| iPhone: engine assembly | <https://obvertor.com/img/iphone-1-engine.jpg> | 598 × 1300 |
| iPhone: gear train | <https://obvertor.com/img/iphone-2-gears.jpg> | 598 × 1300 |
| iPhone: drawing | <https://obvertor.com/img/iphone-3-drawing.jpg> | 598 × 1300 |
| iPhone: sizes shown on the model after a tap | <https://obvertor.com/img/iphone-4-sizes.jpg> | 598 × 1300 |
| iPad: full toolbar with an assembly and the assistant | <https://obvertor.com/img/ipad-1-engine.jpg> | 1200 × 1600 |
| iPad: drawing | <https://obvertor.com/img/ipad-3-drawing.jpg> | 1200 × 1600 |
| Social card (wide, cropped from the first Mac shot) | <https://obvertor.com/img/og.jpg> | 1200 × 630 |
| App icon | <https://obvertor.com/img/icon-1024.png> | 1024 × 1024 |
| App icon, vector | <https://obvertor.com/favicon.svg> | SVG |

Full-resolution originals of the iPhone and iPad shots (the App Store set) and copies of the Mac shots are on the
owner's Mac in iCloud Drive: `Claude Cowork/Obvertor Launch/screenshots/`.

The app's look is dark with a violet accent (`#8b7cf6`) on near-black (`#0f1017`); the icon is a folded paper cube.

## For a portfolio entry

- Title: **Obvertor** · Subtitle: *AI-first CAD for Mac, iPhone and iPad*
- Role and stack, if the portfolio lists them: designed and built by the owner with AI assistance. A parametric CAD
  app with its own geometry kernel, written in JavaScript; Electron on the Mac, a native Swift shell on iOS.
- Call to action: "Obvertor Pro for Mac · Coming soon" linking to <https://obvertor.com/>.
- Lead image: `mac-assistant.jpg`; a row of the four iPhone shots works well beneath it.
