# supremoride.com

Static website for SupremoRide, a brand operated by TravAlarm, Inc., hosted on GitHub Pages with the custom domain `supremoride.com`.

- `index.html`: the homepage
- `events/`: 2027 California car events. Each event is one `<li class="event">`; `data-end` (the last day) hides it once it has passed. Check dates on the organizer's site and update the "last checked" date. The homepage repeats six of these events
- `clubs/`: California car clubs, grouped by kind. Each club is one `<li class="event club">`; `data-area` lists every area it covers. If you add or remove one, update the totals on this page and in the homepage "Car clubs" section
- `yachts/` and `rvs/`: California yacht charter and RV rental companies, grouped by kind and built the same way as `clubs/`. If you add or remove one, update the totals on the page (the note under the heading and the description tag) and in the homepage section "Out on the water / Out on the road"
- `privacy/`, `terms/`, `accessibility/`: legal pages (Privacy Policy, Terms of Use, Accessibility statement), effective 2026-12-14
- `styles.css`: all styling
- `assets/`: logo, favicons and banner images (from the SupremoRide brand kit)
- `assets/nizo/`: car photos by Nizo Luxury, licensed CC BY 4.0 (https://www.nizoluxury.com/photos/). Keep the credit line and both links under every photo
- `CNAME`: tells GitHub Pages to serve this site at supremoride.com

To update the site, edit the files and push to `main`. GitHub Pages republishes within a minute or two.

The header and footer are repeated in each HTML page. If you change one, update all eight pages. When a legal page changes, update its effective date.

DNS (GoDaddy): apex `A` records point to GitHub Pages (185.199.108-111.153) and `www` is a `CNAME` to `supremoagent.github.io`. Email (MX/SPF) stays with Hostinger.
