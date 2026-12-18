# Thalvion House of Assembly Display

A Thalvian adaptation of [Volkstag Display](https://github.com/Commie-debug/volkstag_display) by Communist45 (MIT licence, see `LICENSE`).

It shows the House of Assembly, a motion vote calculator, a coalition builder, the cabinet, the nine commonwealths, the list of premierships, the Constitution and laws, and the regions of Thalvion.

## Updating the data

| What | Where |
| --- | --- |
| Parties, MPs, seats, positions | `source/scenes/root.scene.dry` (the `_parliament_data` block) |
| Premier, Emperor and other portraits, election dates, premierships table | `source/scenes/status.scene.dry` |
| Cabinet | `source/scenes/cabinet.scene.dry` |
| A commonwealth | `source/scenes/commonwealths/<name>.scene.dry` |
| Constitution and laws | `source/scenes/library.scene.dry` |
| Regions | `source/scenes/maps.scene.dry` |
| Right-hand "The Nation" panel | `source/scenes/status_right.scene.dry` |

The assembly shown is the one elected on 17 July 2026. Positions (Government, Toleration, Opposition) are all set to Toleration until you decide them. The flag was cropped from the Thalvion wiki page, so replace `out/html/img/flag.png` with a full-resolution copy if you have one.

## Building

```
npm install
npm run dendrynexus make-html -- --pretty
cp out/game.json out/html/
```

Open `out/html/index.html` through a local web server (for example `python3 -m http.server` inside `out/html`). The GitHub Actions workflow in `.github/workflows/build.yaml` builds and deploys it to GitHub Pages on every push to `main`.
