# GeoForge Spatial Data Hub 4.0

A responsive, installable web GIS workspace for cataloguing raster and vector files, inspecting metadata, viewing vector layers and managing a local geospatial data library.

## Features
- Responsive desktop/tablet/mobile dashboard and PWA shell.
- Upload and catalogue GeoTIFF/TIFF, JP2, IMG, VRT, Shapefile ZIP, GeoPackage, GeoJSON, KML, GML, CSV and FlatGeobuf.
- Metadata inspection using Rasterio and GeoPandas (CRS, extent, bands, dimensions, geometry type, feature count).
- SQLite metadata catalogue with an SQLite R*Tree bounding-box index for fast viewport candidates.
- Leaflet map explorer, vector GeoJSON preview, footprint overlays, dataset search/filter/download/delete.
- Safe ZIP path checks and upload size limits.
- Documented architecture for PostGIS GiST, H3, GeoPackage R-tree, COG range reads and vector/raster tile pyramids.

## Run locally
Python 3.10+ recommended. GDAL/PROJ system libraries may be required by Rasterio/GeoPandas depending on OS.

```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --host 0.0.0.0 --port 8000
```
Open http://localhost:8000. API docs: http://localhost:8000/docs.

## Docker
```bash
docker compose up --build
```

## Storage and database
- `app/data/` stores original uploaded assets by dataset UUID.
- `app/catalog.sqlite3` stores metadata and R*Tree footprint index.
- Set `GEOFORGE_DATA_DIR` and `GEOFORGE_DB` to move storage/database paths.
- Back up both the data directory and SQLite catalogue together.

## Fast geospatial data structures
| Structure | Best use | GeoForge role |
|---|---|---|
| SQLite R*Tree | Bounding-box candidate search | Active local dataset footprint index |
| PostGIS GiST | Exact spatial predicates and nearest-neighbour | Recommended multi-user server database |
| H3 | Hierarchical global aggregation and prefetch | Recommended analytics/mobile cache key |
| Quadtree / XYZ tile pyramid | Zoom-dependent map rendering | Recommended web map delivery |
| GeoPackage R-tree | Offline vector features on mobile | Recommended field package |
| COG internal overviews + HTTP range requests | Partial raster reads | Recommended cloud imagery format |
| PMTiles / MBTiles | Portable vector/raster tile archives | Recommended offline basemap/thematic tiles |
| DuckDB Spatial / Parquet | Columnar analytics and large attribute scans | Recommended analytical sidecar |

## API
- `GET /api/health`
- `GET /api/summary`
- `POST /api/datasets` multipart field `file`
- `GET /api/datasets?q=&kind=&limit=&offset=`
- `GET /api/datasets/{id}`
- `GET /api/datasets/{id}/geojson?limit=5000` (vector)
- `GET /api/datasets/{id}/download`
- `DELETE /api/datasets/{id}`
- `GET /api/viewport?minx=&miny=&maxx=&maxy=`

## Important production notes
This is a local-first starter, not yet a multi-user production GIS. Add authentication/authorization, tenant isolation, virus scanning, quotas, object storage, audit logs, background task workers, database migrations, backups and TLS before exposing it publicly. The current map previews vector data; it displays raster dataset footprints but does not yet render raster pixel tiles. Use a tile service (for example TiTiler) for COG/GeoTIFF rendering, and PostGIS plus OGC API Features for large shared vector services. Mobile PWA shell caching is enabled, but offline dataset sync and full offline basemaps need a dedicated sync queue and GeoPackage/PMTiles packaging workflow.

## Mobile and desktop strategy
- PWA responsive layout for browser-based desktop and mobile access.
- GeoPackage/SQLite for offline field projects and mobile feature editing.
- R-tree for local viewport filtering; GiST for server-side spatial queries; H3 for grid summaries/prefetch.
- COG + overviews for imagery; PMTiles/MBTiles for offline map tiles.
- Synchronize edits with stable feature IDs, revision numbers, conflict policy and audit history.
