# Meridian
Needs Node 22. No packages to install.

1. In Stripe (test mode): create a product with a monthly price (suggested 9 EUR), copy the price ID, and save the Customer Portal settings.
2. Copy `.env.example` to `.env` and fill it in.
3. Run `node --env-file=.env server.mjs` and open http://localhost:3000. Test card: 4242 4242 4242 4242.
4. To go live: use a host that runs Node with HTTPS, set the same settings there, set BASE_URL to your address, fill in `public/legal.html`, then switch to live Stripe keys.

## Not included yet
- Email login: access lives in a browser cookie, so a customer on a new device has no self-service way back in.
- The success link from checkout grants access; treat it as private.
- The daily limit resets when the server restarts.
- History is per browser, not synced.
- German consumer rules (cancel button, withdrawal notice, VAT) need a check before selling.
