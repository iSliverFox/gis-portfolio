# Albany Building Outlines — Data QA Note

*GIS retraining exercise, 21 December 2026. A practice project on open data, not work experience.*

## What I did

Loaded the NZ Building Outlines layer as a streamed ArcGIS REST service in QGIS, filtered it to Albany, Auckland (`"suburb_locality" = 'Albany'`), exported the filtered set to a local GeoPackage in NZTM2000 (EPSG:2193), and ran two basic quality checks: attribute completeness for building use, and geometry validity (Vector → Geometry Tools → Check Validity).

## Results

| Check | Result |
|---|---|
| Albany building features | 2,582 |
| Buildings with `use_ = 'Unknown'` | 2,477 (95.9%) |
| Buildings with a recorded use | 105 (4.1%) |
| Invalid geometries | 0 |

## What it means

The geometry and the attributes tell opposite stories. Every one of the 2,582 polygons passed validity checks — no self-intersecting rings, unclosed rings, or duplicate nodes — so the outlines are safe for area calculations, overlays, and spatial joins. But 95.9% of buildings have no recorded use, so any question that depends on what the buildings *are* (residential vs commercial counts, facility planning, exposure analysis) cannot be answered from this layer alone without joining another source.

That split — clean geometry, sparse attributes — is typical of real asset data, and it is why GIS analyst roles emphasise QA/QC: a map can look perfect while the data behind it is half-empty.

## Caveats

- Albany subset only; this says nothing about attribute completeness nationally.
- "Unknown" means unclassified in this layer, not necessarily wrong — use may be recorded in council or rating datasets instead.
- Streamed service, so counts reflect the service state on 21 December 2026.

## Skills practised

QGIS · ArcGIS REST services · attribute filtering · GeoPackage export · EPSG:2193 / NZTM2000 · geometry validity checking · attribute-completeness QA

