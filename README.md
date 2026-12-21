# GJ VASTRA storefront (static release)

This is a static HTML/CSS/JavaScript site. No Next.js build or npm install is needed.

## Before publishing
1. Open `index.html`. Search for `whatsapp: ""` and insert your business WhatsApp number in international digits (example format: `614xxxxxxxx`).
2. Replace the nine **sample** products, descriptions, prices and artwork with your real catalogue. Products are in `const products = [` near the bottom of `index.html`. To use photos, set each product `image` to an uploaded path such as `/images/my-saree.jpg`.
3. Replace the sample reel captions and schedule. Confirm all delivery, fabric, authenticity and availability claims.
4. Review privacy and consumer-law requirements before collecting customer data or accepting payments.

## Deploy to existing Vercel project
Back up the current repository. Replace the root `index.html`, add `vercel.json`, and commit/push to the branch connected to Vercel. Set Framework Preset to `Other`, Root Directory to repository root, and leave Build Command empty for this static version. Do not copy these files into a Next.js `app/` folder.

## Deliberately excluded
- Fake Face ID/customer login and browser-stored customer profiles
- Public owner settings (any visitor could edit their own local copy)
- Claims that a local reminder sends notifications
- Checkout/payment processing

Wishlist and Style Finder are client-side only. Custom reels and owner-managed products require a secure backend. No AI API is connected yet.
