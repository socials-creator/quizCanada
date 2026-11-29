# Canada Map Quiz v1.4
Static web app: provinces & territories, suburbs of the 10 largest cities, 10 airports.
Deploy: upload all files to a GitHub repo root, then Settings > Pages > Deploy from branch > main / (root).
iPhone: open the Pages URL in Safari > Share > Add to Home Screen.
Needs internet on first load (d3 and province outlines load from jsDelivr); later visits work offline once cached.

## v1.1
- Province outlines load from several public sources (with retry) and are simplified and cached on the device.
- New game now says when the map could not load instead of doing nothing.
- Removed the distance rings and answer circles; suburb maps use a plain 10 km square grid.

## v1.2
- Higher-contrast map colours in light and dark mode (distinct land, water, borders, found/missed colours).
- Info panel (ⓘ) with how to play, modes, shortcuts, iPhone install tips, sources and credits, and a button to clear best scores.

## v1.3
- New Capitals mode (Ottawa + 13 provincial/territorial capitals, 100 km tap radius).
- Airports: 15 airports (added Saskatoon, Regina, Moncton, Whitehorse, Iqaluit); tap radius reduced to 100 km.
- Suburbs mode is switched off (menu card commented out; code kept in index.html).

## v1.4
- Modern look: gradient hero, icon tiles, pill buttons, progress bar, smoother cards and map frame.
- Larger, haloed labels after answering (airport codes, city names, province codes).
- Capitals mode now includes 7 more major cities (21 places). Airports: 20.
- Point modes only count a tap if the target is the closest point in the quiz, so nearby places cannot be confused.
