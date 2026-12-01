# ThermaFit NY storefront
Next.js (App Router) + React + TypeScript. Product photos live in `public/shirts/{fit}-{color}-{view}.webp` (fit m|w, view 0 flat, 1 front, 2 side).

    npm install
    npm run dev        # http://localhost:3000

Deploy: push to GitHub, then Vercel > Add New Project > import the repo (framework auto-detects as Next.js).
Pricing and copy live in `lib/data.ts` (`PR` = single shirt price).
