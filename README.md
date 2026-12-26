# Duke Taxi

**Tagline:** Need a ride? Better call Duke.

A responsive, static taxi booking website. Booking requests are sent to Duke through WhatsApp; Duke must confirm availability directly.

## Included
- `index.html` — mobile-first booking website
- `assets/duke-corolla.jpg` — vehicle image

## Booking behaviour
The booking form opens WhatsApp to **+254 742 522 964** with the customer's trip details prefilled. This first release does not store bookings in a database, calculate fares, or dispatch drivers automatically.

## Deploy with Cloudflare Pages
1. Create a new GitHub repository named `duke-taxi` (public or private).
2. Upload the contents of this folder to the repository root.
3. In Cloudflare, open **Workers & Pages → Create → Pages → Connect to Git**.
4. Select the `duke-taxi` repository.
5. Framework preset: **None**. Build command: leave blank. Build output directory: `/` (repository root).
6. Deploy. Cloudflare will provide a `*.pages.dev` preview URL.
7. Add the custom domain `duke.myras.co.ke` in the Pages project's **Custom domains** tab and follow Cloudflare's DNS prompts.

## Alternative: myras.co.ke/duke/
A path-based deployment needs a route from the existing Myra's site/Worker to this app. Do not overwrite Myra's root `index.html` or its Worker configuration. Use a dedicated `/duke/*` asset route or reverse proxy after reviewing the current Myra's Worker setup.

## Smoke test
- Open the site on a phone.
- Submit a sample booking and verify WhatsApp opens with name, pickup, destination, date/time, passenger count, and notes.
- Test the call and WhatsApp buttons.
- Confirm Duke receives the request and manually confirms the ride.
