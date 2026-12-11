# Shanghai · Zhujiajiao · Suzhou trip map

A single static page: `index.html` (map library and map data are built in, no build step).

## Deploy on Vercel
Option A — drag and drop: unzip, then drag the `shanghai-trip-map` folder onto https://vercel.com/new.
Option B — CLI: `npm i -g vercel`, then `cd shanghai-trip-map && vercel --prod`.
Option C — GitHub: push this folder to a repo and import it in Vercel (Framework preset: Other, no build command).

## Notes
- When hosted on your own site, a "Street map" button appears top-right of the map. It switches to
  detailed CARTO/OpenStreetMap street tiles. Those tiles may load slowly or not at all inside mainland China;
  the built-in map always works offline.
- To edit stops, search for `const S=[` in index.html. Each row is
  [day, time, name, search name for Amap, lat, lng, kind, note, optional travel note].
- Map data © OpenStreetMap contributors (ODbL).
