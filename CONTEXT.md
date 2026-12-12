# sportlinkr: the venue finder

One job: show nearby sports courts and venues on a map, from live OpenStreetMap data.

## Inputs
- Working (this run): none. Venue data is fetched live from the Overpass API at runtime.
- Reference (every run): `src/` (routes, components, hooks and utils)

## Process
1. Edit under `src/`.
2. Run `npm run build`.
3. Run `npm run preview` and open the app.

## Outputs
The `dist/` build, which Vercel serves through the SPA rewrite in `vercel.json`.

## Check
`npm run build` passes, and a person confirms in the preview: the home page loads, a results page shows venues near a location, and a venue detail opens. Do not use `npm run lint` as a check yet (see AGENTS.md).
