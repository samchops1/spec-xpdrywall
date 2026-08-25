# XP Drywall — spec-site preview

- **Suggested slug:** `xpdrywall`
- **Target host (not live, do not claim it is):** xpdrywall.capitalreconsulting.com
- **Current public site:** https://xpdrywall.wixsite.com/website
- **Site path:** `/workspace/previews/xpdrywall/index.html`
- **One-line note (Outreach):** Replaced the default Wix brochure — leftover stock gallery and a template Contact form — with a Denver blue-edge sheet shop for XP Drywall: install, repair, wallpaper removal, click-to-call 720-416-2916.

This folder is a static preview only. Do not deploy. Do not treat the target host as live.

## What changed vs their current site

Stripped the Wix “This website was built on Wix” chrome, the leftover stock gallery (Building-Blocks / Cement-Pipes / Cement-Sacks-Pile), and the template contact form (“Thanks for submitting!”). Rebuilt a mobile-first four-page shop as a factory blue-edge sheet: graphite header, blue long-edge rail, score-and-snap dashes, Barlow Condensed + IBM Plex Sans, a sticky call/email dock on phones, and type-plus-SVG instead of Wix stock. First-person “I’m” on the live page is shop voice here (we/us). No owner name.

## Facts used (with sources)

| Fact | Source |
| --- | --- |
| Brand **XP Drywall** / **INTRODUCING XP DRYWALL** | Homepage H1 / header |
| **Drywall Contractor at Your Service** | Homepage subhead |
| **A Licensed Drywall Contractor With Years of Experience** | “Who I Am” block |
| **serving as a leading Drywall Contractor since 2000**; fully-certified; complex / large scale construction to the smallest repair jobs; commitment to excellence; extra mile; clients completely satisfied; **Call to schedule an initial consultation today** | Homepage about paragraph |
| Services **Drywall Installation** / **Drywall Repair and Restoration** / **Wallpaper Removal** | “My Services” |
| City **Denver, CO, USA** | Address / Contact |
| Email **xpdrywall@gmail.com** (visible mailto in header and Contact) | Header / Contact |
| Phone **7204162916** / `tel:+17204162916` | Header / Contact |
| ©**2018** by XP Drywall | Footer |

## Facts deliberately omitted

- **Owner name** — not printed on the live Wix page. The about block is first-person “I’m” / “Who I Am”. No founder in copy or JSON-LD. No invented name.
- **Street address** — none printed. City/state/country only.
- **Hours, prices, insurance, license number, reviews, crew, extra cities** — not printed as facts on the live page.
- **©2018** is copyright only. Founding year used is **since 2000** from the about paragraph.
- **Wix stock gallery** — Building-Blocks, Cement-Pipes, Cement-Sacks-Pile and unprefixed Wix media IDs. Not treated as job photos. Not used as “our work.”
- **Wix builder banner** and template form chrome (“Thanks for submitting!”).
- **Any claim this preview is live** at xpdrywall.capitalreconsulting.com.

## Pages

- `index.html` — blue-edge sheet hero, three printed services, licensed-since-2000, click-to-call
- `services.html` — drywall installation, repair and restoration, wallpaper removal only
- `about.html` — shop voice (we/us), Denver, no owner
- `contact.html` — tel, mailto, Denver, CO, USA, consultation form (mailto draft)

Forms open a mail draft to xpdrywall@gmail.com. They do not post to Wix.

## Images

No real job photo. Live Wix frames are leftover stock (Building-Blocks, Cement-Pipes, Cement-Sacks-Pile). Hero is `assets/sheet.svg` (type + SVG standing sheet, factory blue edge, score line, T-square, taping knife), captioned as illustration, not a job. Logo is a scored-X mark SVG plus an SVG favicon. No 1MB+ files. No fat original.

## JSON-LD

`LocalBusiness` on the homepage only, verified fields: name, telephone, email, live Wix URL, Denver CO USA, description, the SVG illustration. No founder, no aggregateRating, no street, no invented geo, no openingHours.

## Blockers

- No owner name on the live Wix page (do not invent one from “I’m”).
- No street address, hours, prices, or insurance on the live Wix pages.
- Single-page Wix brochure; /about and /contact 404.
