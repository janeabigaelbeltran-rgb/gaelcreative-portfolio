# gaelcreative-portfolio

Source for www.gaelcreative.com, the gaelcreative Brand HQ website, hosted on Cloudflare Pages.

- `index.html`: the single-page website (founder photo embedded), with the booking calendar and FAQ assistant
- `privacy-policy/index.html`: the privacy policy, served at /privacy-policy
- `_headers`: security headers applied by Cloudflare Pages

No build step. Cloudflare Pages settings: framework preset "None", build command empty, output directory `/`.
The site contains no API keys or credentials; it only calls the public n8n webhook endpoints.
