# Porcelain Brightness Mirror – Print Maker

A browser tool that turns any photo into a large "brightness mirror" mosaic made of real Jingdezhen porcelain pieces. Bright areas of the photo become pale pieces, dark areas become dark pieces. From far away you see the photo; up close every tile is a real piece of porcelain.

It is built for the D7 installation (wall print plus live tablet mirror), but it works for any wall size.

## Quick start

1. Open the live page (GitHub Pages), or run it locally (see below).
2. Click the box and choose a photo (or drag one in).
3. Enter the wall width and height in cm.
4. Check the preview and the info box.
5. Click **Download all panels**.

The tool needs no install and nothing is uploaded anywhere. Everything runs in your browser.

## Repo contents

```
index.html     the whole tool (HTML, CSS and JavaScript in one file)
tiles/         the 10 porcelain cut-out images used as mosaic pieces
README.md      this file
```

## Settings

**Wall size**
- *Width / Height (cm)*: the real wall. The final size is rounded to whole tiles, and the info box shows the exact result.
- *Tile size (cm)*: size of each porcelain tile on the wall (default 4). Smaller tiles give more detail, so faces are easier to read, but each piece of porcelain is smaller. Try 3 cm if faces look vague.
- *Print DPI*: pixels per inch of the exported image (default 75). A large wall viewed from a distance does not need a high DPI. Raise it if the print shop asks for more.

**Crop**
- *Zoom, Move left/right, Move up/down*: choose which part of the photo fills the wall. The photo is cropped to the wall's shape automatically.

**Tone**
- *Brightness / Contrast*: adjust the photo before it is turned into tiles.
- *Use all pieces evenly*: higher values spread the photo's brightness across all ten pieces (usually looks best). Lower values follow the photo's real brightness more strictly.
- *Piece size in tile*: how much of each square tile the porcelain piece fills.
- *Invert*: light areas get dark pieces instead.
- *Background colour*: colour behind each piece (default cream, matching the app).

**Export**
- *Max panel side (px)*: large walls are split into panels no bigger than this on either side. Panels are cut on tile boundaries, so no tile is split. Default 6000. **On iPad or phone use about 3000**, because Safari limits canvas size.
- *Format*: JPEG (smaller, fine for print) or PNG.

## Exported files

Panels are named by row and column, counted from the top left:

```
mirror_row01_col01.jpg   mirror_row01_col02.jpg   ...
mirror_row02_col01.jpg   mirror_row02_col02.jpg   ...
```

Print them in sequence, trim them and hang them in the same grid, the same way as described in the installation plan. You can also download a single panel with its own button, or a small preview image.

If the browser only saves some panels, allow multiple downloads for the page and click **Download all panels** again.

## Running locally

The page must be served over http(s). Opening `index.html` directly from disk (`file://`) blocks image export because of browser security rules.

```
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Changing the porcelain pieces

Put your own images in `tiles/` and edit the `PIECES` list at the top of the script in `index.html`:

```js
const PIECES = [
  "tiles/p01_black_jar.png",
  "tiles/p02_jug.png",
  ...
];
```

Tips:
- Use PNG cut-outs with a **transparent background**. The tool trims the empty edges itself.
- Order does not matter. Pieces are sorted by brightness automatically, darkest to lightest.
- More pieces with an even spread of brightness gives smoother results. Fewer pieces looks more graphic.
- Use high-resolution images (about 1000 px or more on the long side) so large prints stay sharp.

## Tips for a good result

- Choose photos with a clear subject and strong light and dark contrast.
- Keep the main subject large in the frame, and use Zoom to crop in.
- If the image looks flat, raise Contrast or "Use all pieces evenly".
- Always print a small test section and check it on the real wall in daylight before printing everything.

## Troubleshooting

| Problem | What to do |
|---|---|
| "Missing porcelain file" message | Check the file names in `tiles/` match the `PIECES` list, and that the page is served over http(s). |
| "Browser cannot make a canvas this large" or panels fail | Lower *Max panel side* (try 3000–4000). |
| Download all saves only some files | Allow multiple downloads for the page, then try again. |
| Preview is slow to update | Large grids take a moment. Try a larger tile size while adjusting, then reduce it for the final export. |
