# Mapping vertical variation in Seattle LiDAR returns

Across 74,512 sampled cells, the median gap between the highest and lowest returns was 3.35 m. The 90th percentile reached 20.05 m.

![North-up map of the range of return elevations](map.png)

**Elevation range in metres** · Dark blue under 1 · Blue 1–3 · Teal 3–6 · Turquoise 6–12 · Green 12–20 · Yellow 20 or more · Gray missing

## Reading the map

A large range can indicate a cell that contains both tree canopy and ground, or a cell that straddles a building edge. A roof with few ground returns can have a small range even when the roof is high.

## Method and data

Subtract each minimum elevation from the maximum in the corresponding 10-foot cell of the South Campus airborne LiDAR survey. The vertical values are in metres, consistent with the source point cloud extrema converted from US survey feet. The calculation uses all valid pairs and preserves missing cells as `nan`.

The CSV is a north-up grid without headers. Its upper-left corner is approximately (1193663.08, 852398.69) in EPSG:2286, with columns running east and rows south. Values are rounded to 0.01 m. The script regenerates the map and reports the distribution of cell ranges.

## Reproduce the summary

Run `python analyze.py` with Python 3.10 or newer. The script uses the standard library and reads the included data files.

- [grid.csv](grid.csv)
