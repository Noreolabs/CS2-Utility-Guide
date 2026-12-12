# CS2 Utility Board

A personal, top-down utility planner for Counter-Strike 2 Premier maps. Mark where you throw from and where it lands, write quick notes, and attach a screenshot of the in-game lineup. Hover over any spot to see the lineup mid-game.

It's a single static page (`index.html`). There's no build step, no server and no account.

## Features

- **All Premier maps** (Ancient, Anubis, Cache, Dust II, Inferno, Mirage, Nuke + Nuke lower), plus Overpass, Train and Vertigo. Add, rename or remove maps as the pool rotates.
- **Official radars** load automatically and are saved in your browser, so they work offline after the first visit. You can replace any of them with your own image.
- **Edit mode** (`✎ Edit` or `E`): click the throw spot, then the landing spot. Lines are numbered and color-coded:
  smoke (grey), flash (yellow), molotov (orange), HE (green). Drag points to adjust them. Press `Esc` to cancel.
- **Notes panel** under the map: name, side (T / CT / Both), throw type (jump throw, etc.) and free-text notes for each lineup.
- **Lineup screenshots**: paste with `Ctrl+V`, drag and drop, or pick a file. Hover a marker to preview it, and click the thumbnail to see it full size.
- **Filters** by utility type and side.
- **Export / Import** a JSON backup, which includes your screenshots.

### Keyboard

| Key | Action |
| --- | --- |
| `E` | Toggle edit mode |
| `S` `F` `M` `H` | Choose smoke / flash / molotov / HE (edit mode) |
| `Esc` | Cancel the current placement / clear highlight / close image |
| Scroll wheel | Zoom in / out around the cursor |
| Drag the map | Pan when zoomed in (left-drag on empty map, or right / middle-drag anywhere) |
| `+` `-` `0` | Zoom in / zoom out / reset zoom |

## Use it

**Locally:** download `index.html` and open it in Chrome, Edge or Firefox.

**On GitHub Pages:**
1. Create a new repository and upload `index.html`, `README.md` and `.nojekyll`.
2. Go to **Settings → Pages**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, then save.
3. After a minute your board is live at `https://<your-username>.github.io/<repo-name>/`.

## Where your data lives

Lineups, notes and screenshots are stored in **your browser** (IndexedDB) on the device you use. They're never uploaded to GitHub or anywhere else. That means:

- The GitHub Pages copy and a locally opened copy keep **separate** data.
- Data doesn't sync between devices automatically. Use **Export** on one and **Import** on the other.
- Clearing your browser's site data erases it, so export a backup now and then.

## Credits

Radar images are the property of Valve Corporation. They're loaded from
[MurkyYT/cs2-map-icons](https://github.com/MurkyYT/cs2-map-icons), which extracts them from each CS2 update.
This project is not affiliated with or endorsed by Valve.
