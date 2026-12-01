# ClaimEase – concept demo

Mobile web app for a product design case study by Bijnesh Singh: file a health insurance reimbursement claim with an AI document check and plain-language updates. All data is sample data; nothing is sent anywhere.

- Live app: `/` · Design system & component library: `/components.html` · Tokens file: `/tokens.json`
- Site files live in `public/` (plain HTML, CSS and JavaScript, no build step for the site).
- `wrangler.jsonc` tells Cloudflare to serve `public/` as a static site.
- Every push to `main` redeploys automatically through Cloudflare.

## Design tokens (Figma → code)

The Figma file *ClaimEase – Case Study* (page 02 · Design system) holds 141 variables in 8 collections
(Primitives, Color with Light/Dark modes, Typography, Spacing, Radius, Elevation, Icon size, Layout with Android/iOS modes) plus 3 elevation effect styles.

1. `tokens/figma-variables.json` – raw export of those variables, read through the Figma MCP connection.
2. `node tokens/build.mjs` – converts it into
   - `tokens/tokens.json` (W3C Design Tokens format; works with Tokens Studio / Style Dictionary), also copied to `public/tokens.json`
   - `public/tokens.css` (CSS variables; Dark mode via `[data-theme="dark"]`, iOS sizes via `[data-platform="ios"]`).
3. `public/styles.css` uses only these variables, so a change in Figma flows into the app after re-export.

Do not edit `tokens.css` or `tokens.json` by hand; change the variable in Figma and re-run the build.

## Try it

Log in with any 10 digits and any 6-digit code (000000 shows the wrong-code state), start a claim, tap "Use sample", check documents, fix the 2 items and submit. Updates arrive a few seconds later. Reset the demo from the Help tab.
