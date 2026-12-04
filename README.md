# My Customer Care (starter project)

A bilingual (English/Hindi) Next.js customer-support portal starter.

## Run locally
1. Install Node.js (LTS).
2. In this folder run `npm install`.
3. Run `npm run dev`.
4. Open http://localhost:3000.

## Deploy to Vercel
1. Upload this project to a GitHub repository.
2. In Vercel choose **Add New → Project** and import that repository.
3. Keep the default Next.js settings and click **Deploy**.

## Important production limitations
This starter is a visual/functional demo. Tickets are stored in the visitor's browser localStorage only. They are not shared between devices or users and can be cleared by the browser.
The Admin Preview has no authentication and is not secure. Do not use it for real customer data.
No OTP is collected or verified in this starter. For production, add a trusted phone-auth provider (for example Firebase Phone Authentication), a server-side database, rate limiting, abuse protection, and role-based admin authentication. Never collect bank/UPI OTPs, PINs, passwords, or CVVs.
