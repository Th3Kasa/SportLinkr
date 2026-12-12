# SportLinkr

Web app to find nearby sports courts and venues on a map, free and without sign-up. Vite 5 + React 18 SPA with React Router, Leaflet maps, Tailwind 3. Venue data comes live from the OpenStreetMap Overpass API, with Nominatim for reverse geocoding. Deploys to Vercel; `vercel.json` rewrites every path to `/` for SPA routing. The output is the live app.

## Where things live

| Folder | What it holds |
|---|---|
| `src/App.jsx` | routes: `/`, `/results`, `/privacy`, `/terms`, `/request-venue`, `/request-sport`, and a catch-all to home |
| `src/pages/` | one component per route |
| `src/components/` | map, venue cards and detail modal, filters, layout, ads slot |
| `src/hooks/` | data and location hooks: `useSportVenues`, `useGeolocation`, `useReverseGeocode` |
| `src/utils/` | Overpass queries and sport definitions (`overpassQueries.js`, `sports.js`), SEO and ads helpers (`seo.js`, `ads.js`), formatting and motion |
| `public/` | `favicon.svg`, `robots.txt`, `sitemap.xml` (served as-is) |
| root config | `index.html` (Vite entry), `vite.config.js`, `tailwind.config.js`, `postcss.config.js`, `vercel.json` |

## Route by task

| Task | Go to |
|---|---|
| add or change a page | `src/App.jsx` and `src/pages/` |
| change map or venue UI | `src/components/` |
| change how venues are fetched or filtered | `src/hooks/useSportVenues.js`, `src/utils/overpassQueries.js` |
| add or change a sport | `src/utils/sports.js` |
| change page titles or meta tags | `src/utils/seo.js`, `index.html` |

Commands: `npm run dev`, `npm run build`, `npm run preview`. Work on this app follows [CONTEXT.md](CONTEXT.md).

## Rules

- Ad IDs are placeholders (`ca-pub-XXXXXXXXXXXXXXXX`) in `src/utils/ads.js` and `src/components/AdSlot.jsx`. Replacing them is a go-live step for the owner.
- `npm run lint` cannot pass yet: there is no ESLint config and `eslint` is not a dev dependency.
