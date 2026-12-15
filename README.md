# supremoride.com

Static website for SupremoRide, a brand operated by TravAlarm, Inc., hosted on GitHub Pages with the custom domain `supremoride.com`.

- `index.html`: the homepage
- `privacy/`, `terms/`, `accessibility/`: legal pages (Privacy Policy, Terms of Use, Accessibility statement), effective 2026-12-14
- `styles.css`: all styling
- `assets/`: logo, favicons and banner images (from the SupremoRide brand kit)
- `assets/nizo/`: car photos by Nizo Luxury, licensed CC BY 4.0 (https://www.nizoluxury.com/photos/). Keep the credit line and both links under every photo
- `CNAME`: tells GitHub Pages to serve this site at supremoride.com

To update the site, edit the files and push to `main`. GitHub Pages republishes within a minute or two.

The header and footer are repeated in each HTML page. If you change one, update all four pages. When a legal page changes, update its effective date.

DNS (GoDaddy): apex `A` records point to GitHub Pages (185.199.108-111.153) and `www` is a `CNAME` to `supremoagent.github.io`. Email (MX/SPF) stays with Hostinger.
