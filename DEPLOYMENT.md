# Vercel Deployment

## Prerequisites
- Node.js installed locally
- A Vercel account

## Local check
1. `npm install`
2. `npm run build`
3. Confirm `dist/` is generated

## Deploy from Vercel dashboard
1. Push this project to GitHub.
2. In Vercel, click **Add New Project** and import the repo.
3. Vercel auto-detects settings from `vercel.json`.
4. Click **Deploy**.

## Deploy with Vercel CLI
1. Install CLI: `npm i -g vercel`
2. Run: `vercel`
3. For production: `vercel --prod`
