# GJ VASTRA website + admin foundation

A **Next.js website**, not a mobile app. Includes responsive customer storefront, 9 sample products, filters, local wishlist, style finder, product detail pop-up, and a deliberately disabled admin route.

## Start locally
1. Install Node.js LTS.
2. Extract ZIP and open the folder in VS Code.
3. Run `npm install`, then `npm run dev`.
4. Open `http://localhost:3000`.
5. Run `npm run build` before deploying.

## Vercel deployment
Create a new **preview project** from a new branch/repository so your existing live website is not overwritten. Import as Next.js, use repository root, deploy. Only connect your domain after checking the preview. Confirm hosting terms permit commercial use.

## Change products
Edit `lib/products.js`. Prices, descriptions, stock and imagery are **sample content**. The gradient artwork is a placeholder; replace with genuine licensed product photos before selling.

## Admin
`/admin` is an **inactive placeholder**. There is no admin authentication, database, inventory mutation, payment checkout or AI API in this version. Never put a client-side admin password into a public site. The next production step is Supabase Auth with server-side authorisation, database row-level security, and secure storage uploads.

## Visual source
Visual in this file was generated with Microsoft Copilot.
