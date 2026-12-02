# MapPrinter (Poster Tiler)

Print a giant wall or floor map from an ordinary classroom printer. Pick a MapMaker basemap, frame an area, choose how many sheets (A4, A3, Letter or Tabloid), and download a tiled PDF with an assembly guide.

**Live app:** https://jsawle.github.io/MapPrinter/

## How it works
- Runs entirely in the browser; nothing is uploaded.
- Basemaps come from the MapMaker basemap group in ArcGIS Online.
- Each sheet is drawn separately at print resolution (150, 200 or 300 dpi), with place names scaled up so they stay readable on a wall.
- The PDF's first page explains how to cut and glue the sheets. Sheets are labelled A1, A2, … with dashed cut lines and solid alignment lines.

## Versions
| Part | Version |
|---|---|
| App | 2.0.0 |
| Frame & layout | 2.0 |
| Sheet renderer | 2.0 |
| PDF assembly | 2.0 |

Built on the ArcGIS Maps SDK for JavaScript 5.2 and jsPDF 4.2.1.

Created by Jason Sawle.
