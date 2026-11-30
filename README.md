# Canada Map Quiz v1.7.4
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

## v1.5
- Province labels no longer overlap: small or crowded provinces get their code in the nearest free spot with a leader line.
- Laptop/tablet layout: stats and controls on the left, challenge and messages on the right, map fills the middle; no page scrolling.
- Mobile: edge-to-edge map and more compact controls.
- 25 airports and 25 capitals and major cities.
- Icons trimmed to icon-180.png (iPhone Home Screen) and icon-32.png (browser tab). Android install icons were removed.

## v1.6
- Removed the full-screen map option.
- Mobile map is back in a rounded box with side margins, and the box is taller.

## v1.7
- New Outlines mode: guess the province or territory from its shape (4 choices).
- Offline button (⬇) in the header: saves app files, map library and outlines for offline use and shows status.

## v1.7.1
- App icon: deep red (#8D0306) on a full-bleed, fully opaque square (no transparent corners), so iOS dark/tinted Home Screen icons are not turned black.

## v1.7.2
- App icon red changed to #580006, matching the very low brightness of #06038D, to avoid the iOS dark-icon conversion to black.

## v1.7.3
- App icon redesigned: white maple-leaf outline on #FF0000 (hollow leaf, much less solid white) to avoid the iOS dark-icon conversion to black.

## v1.7.4
- Phones: map labels have no outline around the letters and are 25% larger (all modes). Labels on a coloured shape are white; labels on the map background use the normal text colour.
