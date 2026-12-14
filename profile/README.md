![opengeos_banner](https://assets.gishub.org/images/opengeos_banner_qr.png)

<p align="center">
  <b>Open-source software for the geospatial community: GIS platforms, Python and Rust libraries, AI tools, open data catalogs, and plugins for QGIS and MapLibre.</b>
</p>

<p align="center">
  <a href="https://opengeos.org"><img src="https://img.shields.io/badge/website-opengeos.org-blue" alt="Website"></a>
  <a href="https://github.com/opengeos"><img src="https://img.shields.io/github/followers/opengeos?label=followers&style=social" alt="GitHub followers"></a>
  <a href="https://discord.gg/UgZecTUq5P"><img src="https://img.shields.io/badge/chat-Discord-5865F2?logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://opengeos.zulipchat.com"><img src="https://img.shields.io/badge/chat-Zulip-brightgreen" alt="Zulip"></a>
</p>

**Open Geospatial Solutions (opengeos)** builds free, open-source tools that make geospatial data easier to find, analyze, and visualize, from a Jupyter notebook to the web browser, the desktop, and AI agents. The projects are developed and maintained by a community of geospatial developers and researchers, and most are released under the MIT license.

## ⭐ Flagship projects

| Project | What it does | Website |
| --- | --- | --- |
| [GeoLibre](https://github.com/opengeos/GeoLibre) | A lightweight, cloud-native GIS that runs in the browser, on the desktop, on mobile, and inside Jupyter | [geolibre.app](https://geolibre.app) |
| [RustGIS](https://github.com/opengeos/RustGIS) | A fast, free and open-source desktop GIS in pure Rust | [rustgis.app](https://rustgis.app) |
| [leafmap](https://github.com/opengeos/leafmap) | Interactive mapping and geospatial analysis with minimal coding in Jupyter | [leafmap.org](https://leafmap.org) |
| [geemap](https://github.com/gee-community/geemap) | Interactive analysis and visualization with Google Earth Engine | [geemap.org](https://geemap.org) |
| [segment-geospatial](https://github.com/opengeos/segment-geospatial) | Segmenting geospatial data with the Segment Anything Model (SAM) | [samgeo.gishub.org](https://samgeo.gishub.org) |
| [geoai](https://github.com/opengeos/geoai) | Artificial intelligence for geospatial data | [opengeoai.org](https://opengeoai.org) |
| [GeoAgent](https://github.com/opengeos/GeoAgent) | A multimodal AI agent for geospatial analysis and visualization | [geoagent.gishub.org](https://geoagent.gishub.org) |
| [terrio](https://github.com/opengeos/terrio) | Pure-Rust geospatial raster and vector data I/O, with no GDAL dependency | [terrio.dev](https://terrio.dev) |

## 🗺️ GIS platforms

- [GeoLibre](https://github.com/opengeos/GeoLibre): cloud-native GIS for the browser, desktop, mobile, and Jupyter
  - [geolibre-plugins](https://github.com/opengeos/geolibre-plugins): the plugin marketplace ([plugins.geolibre.app](https://plugins.geolibre.app))
  - [geolibre-r](https://github.com/opengeos/geolibre-r): R interface for R, Quarto, R Markdown, and Shiny
  - [geolibre-plugin-template](https://github.com/opengeos/geolibre-plugin-template): a starter template for GeoLibre plugins
- [RustGIS](https://github.com/opengeos/RustGIS): a fast desktop GIS in pure Rust (see [Rust](#-rust) for its ecosystem)
  - [rustgis-plugins](https://github.com/opengeos/rustgis-plugins): plugin SDK, samples, and registry ([plugins.rustgis.app](https://plugins.rustgis.app))
  - Plugin templates in [Rust](https://github.com/opengeos/rustgis-plugin-template) and [Python](https://github.com/opengeos/rustgis-python-plugin-template)

## 🦀 Rust

A growing stack of pure-Rust geospatial tools: no GDAL, PROJ, or other native libraries required.

**Applications**

- [RustGIS](https://github.com/opengeos/RustGIS): a fast, free and open-source desktop GIS
- [rustgis-official-plugins](https://github.com/opengeos/rustgis-official-plugins): basemaps, historical imagery, vector tools and more, as sandboxed WebAssembly modules
- [rustgis-nasa-opera](https://github.com/opengeos/rustgis-nasa-opera): NASA OPERA surface water, disturbance, and SAR products in RustGIS

**Libraries and command-line tools**

- [terrio](https://github.com/opengeos/terrio): raster and vector data I/O ([terrio.dev](https://terrio.dev))
- [geoai-rs](https://github.com/opengeos/geoai-rs): pure-Rust GeoAI inference (Segment Anything, DINOv2 change detection, SegFormer, CLIP/SigLIP) on GeoTIFFs and COGs ([rust.opengeoai.org](https://rust.opengeoai.org))
- [lidar-rs](https://github.com/opengeos/lidar-rs): nested depression delineation, LiDAR gridding, and fill-and-spill inundation simulation
- [richdem-rs](https://github.com/opengeos/richdem-rs): DEM hydrologic and terrain analysis (a Rust port of RichDEM)
- [opera-rs](https://github.com/opengeos/opera-rs): search, visualize, and analyze NASA OPERA data (CLI, MCP, Rust, Python)
- [cuadrs](https://github.com/opengeos/cuadrs): labeled N-dimensional arrays and multi-dimensional datasets

**WebAssembly**

- [whitebox-wasm](https://github.com/opengeos/whitebox-wasm): a geospatial toolkit that runs in the browser, with no server
- [geolibre-rust](https://github.com/opengeos/geolibre-rust): geoprocessing tools compiled to WebAssembly (WASI) for GeoLibre
- [cog-tiler-wasm](https://github.com/opengeos/cog-tiler-wasm): serverless Cloud Optimized GeoTIFF tiling in the browser
- [freestiler-wasm](https://github.com/opengeos/freestiler-wasm): GeoJSON to PMTiles vector tiles in the browser
- [martin-tile-utils-wasm](https://github.com/opengeos/martin-tile-utils-wasm): tile format detection and web-mercator tile math in the browser

## 🐍 Python packages

**Mapping and visualization**

- [leafmap](https://github.com/opengeos/leafmap): interactive mapping with minimal coding
- [geemap](https://github.com/gee-community/geemap): Google Earth Engine in Jupyter
- [anymap](https://github.com/opengeos/anymap) and [anymap-ts](https://github.com/opengeos/anymap-ts): interactive maps with anywidget and JavaScript mapping libraries
- [mapwidget](https://github.com/opengeos/mapwidget): Jupyter widgets for Cesium, Mapbox, MapLibre, Leaflet, and OpenLayers
- [qgis-map](https://github.com/opengeos/qgis-map): a leafmap-like API for PyQGIS

**AI and remote sensing**

- [geoai](https://github.com/opengeos/geoai): AI for geospatial data
- [segment-geospatial](https://github.com/opengeos/segment-geospatial): the Segment Anything Model for geospatial data
- [GeoAgent](https://github.com/opengeos/GeoAgent): a multimodal AI agent for geospatial analysis
- [HyperCoast](https://github.com/opengeos/HyperCoast): hyperspectral data in coastal environments

**Terrain and hydrology**

- [lidar](https://github.com/opengeos/lidar): delineating nested surface depressions from elevation data
- [whitebox-python](https://github.com/opengeos/whitebox-python): the Python frontend for WhiteboxTools
- [whiteboxgui](https://github.com/opengeos/whiteboxgui): an interactive WhiteboxTools GUI for Jupyter

**Data and environments**

- [open-buildings](https://github.com/opengeos/open-buildings): tools for open building datasets
- [geospatial](https://github.com/opengeos/geospatial) and [geospatial-ml](https://github.com/opengeos/geospatial-ml): install a full geospatial (and ML) stack with one command
- [pygis](https://github.com/opengeos/pygis): optional dependencies for geemap and leafmap

## 🤖 AI agents

- [GeoAgent](https://github.com/opengeos/GeoAgent): a multimodal geospatial AI agent ([QGIS plugin](https://geoagent.gishub.org/qgis-plugin), [MapLibre plugin](https://github.com/opengeos/maplibre-gl-geoagent))
- [gee-agents](https://github.com/opengeos/gee-agents): AI agents for Google Earth Engine
- [agentic-stac](https://github.com/opengeos/agentic-stac): AI agents for STAC catalogs
- [geoai-skills](https://github.com/opengeos/geoai-skills): a Claude Code plugin with GeoAI skills
- [qgis-whitebox-agent](https://github.com/opengeos/qgis-whitebox-agent): AI agents for WhiteboxTools in QGIS
- [cli-anything-qgis](https://github.com/opengeos/cli-anything-qgis): a command-line interface for QGIS

## 📚 Data catalogs

- [geospatial-data-catalogs](https://github.com/opengeos/geospatial-data-catalogs): open datasets on AWS, Earth Engine, Planetary Computer, NASA CMR, and STAC Index
- [Earth-Engine-Catalog](https://github.com/opengeos/Earth-Engine-Catalog) and [ee-tile-layers](https://github.com/opengeos/ee-tile-layers): the Earth Engine catalog and ready-to-use tile layers
- [Planetary-Computer-Catalog](https://github.com/opengeos/Planetary-Computer-Catalog): the Microsoft Planetary Computer catalog
- [NASA-Earth-Data](https://github.com/opengeos/NASA-Earth-Data) and [NASA-CMR-STAC](https://github.com/opengeos/NASA-CMR-STAC): NASA Earth science data products
- [aws-open-data](https://github.com/opengeos/aws-open-data), [aws-open-data-geo](https://github.com/opengeos/aws-open-data-geo), and [aws-open-data-stac](https://github.com/opengeos/aws-open-data-stac): the AWS Open Data Program
- [stac-index-catalogs](https://github.com/opengeos/stac-index-catalogs): STAC endpoints from stacindex.org
- [maxar-open-data](https://github.com/opengeos/maxar-open-data) and [planet-open-data](https://github.com/opengeos/planet-open-data): commercial open-data footprints
- [datasets](https://github.com/opengeos/datasets) and [data](https://github.com/opengeos/data): sample geospatial datasets

## 🧩 QGIS plugins

Browse them all at [qgis.gishub.org](https://qgis.gishub.org).

| Data access | Analysis and AI | Utilities |
| --- | --- | --- |
| [Basemaps](https://github.com/opengeos/qgis-basemaps) | [GeoAI](https://github.com/opengeos/geoai) | [Notebook](https://github.com/opengeos/qgis-notebook-plugin) |
| [CDSE](https://github.com/opengeos/qgis-cdse-plugin) | [HyperCoast](https://github.com/opengeos/HyperCoast) | [Terminal](https://github.com/opengeos/qgis-terminal-plugin) |
| [Earth Engine Data Catalogs](https://github.com/opengeos/qgis-gee-data-catalogs-plugin) | [OpenGeoAgent](https://geoagent.gishub.org/qgis-plugin) | [Map](https://github.com/opengeos/qgis-map) |
| [Maxar Open Data](https://github.com/opengeos/qgis-maxar-plugin) | [SamGeo](https://github.com/opengeos/qgis-samgeo-plugin) | [Plugin Template](https://github.com/opengeos/qgis-plugin-template) |
| [NASA Earthdata](https://github.com/opengeos/qgis-nasa-earthdata-plugin) | [Timelapse](https://github.com/opengeos/qgis-timelapse-plugin) | [Geemap](https://github.com/opengeos/qgis-geemap-plugin) |
| [NASA OPERA](https://github.com/opengeos/qgis-nasa-opera-plugin) | [Whitebox AI Agent](https://github.com/opengeos/qgis-whitebox-agent) | [Leafmap](https://github.com/opengeos/qgis-leafmap-plugin) |
| [STAC](https://github.com/opengeos/qgis-stac-plugin) | [Wetland](https://github.com/opengeos/qgis-wetland-plugin) | |
| [Terrascope](https://github.com/opengeos/qgis-terrascope-plugin) | | |
| [Vantor Open Data](https://github.com/opengeos/qgis-vantor-plugin) | | |

## 🌐 MapLibre GL JS plugins

| Data sources | Layers and rendering | Map controls |
| --- | --- | --- |
| [Earth Engine](https://github.com/opengeos/maplibre-gl-earth-engine) | [LiDAR point clouds](https://github.com/opengeos/maplibre-gl-lidar) | [Components](https://github.com/opengeos/maplibre-gl-components) |
| [Planetary Computer](https://github.com/opengeos/maplibre-gl-planetary-computer) | [3D Tiles](https://github.com/opengeos/maplibre-gl-3d-tiles) | [Layer control](https://github.com/opengeos/maplibre-gl-layer-control) |
| [NASA Earthdata](https://github.com/opengeos/maplibre-gl-nasa-earthdata) | [Gaussian splats](https://github.com/opengeos/maplibre-gl-splat) | [Layer manager](https://github.com/opengeos/maplibre-gl-layer-manager) |
| [USGS LiDAR](https://github.com/opengeos/maplibre-gl-usgs-lidar) | [Raster](https://github.com/opengeos/maplibre-gl-raster) | [Basemap control](https://github.com/opengeos/maplibre-gl-basemap-control) |
| [NOAA LiDAR](https://github.com/opengeos/maplibre-gl-noaa-lidar) | [Vector](https://github.com/opengeos/maplibre-gl-vector) | [Geo editor](https://github.com/opengeos/maplibre-gl-geo-editor) |
| [Overture Maps](https://github.com/opengeos/maplibre-gl-overture-maps) | [GeoParquet](https://github.com/opengeos/maplibre-gl-geoparquet) | [Swipe](https://github.com/opengeos/maplibre-gl-swipe) |
| [Esri Wayback](https://github.com/opengeos/maplibre-gl-esri-wayback) | [DuckDB](https://github.com/opengeos/maplibre-gl-duckdb) | [Time slider](https://github.com/opengeos/maplibre-gl-time-slider) |
| [Vantor Open Data](https://github.com/opengeos/maplibre-gl-vantor) | [Story maps](https://github.com/opengeos/maplibre-gl-storymaps) | [Street View](https://github.com/opengeos/maplibre-gl-streetview) |
| | [HTML widgets](https://github.com/opengeos/maplibre-gl-html-widget) | [Extend](https://github.com/opengeos/maplibre-gl-extend) |

Start your own with the [plugin template](https://github.com/opengeos/maplibre-gl-plugin-template), or learn from the [TypeScript examples](https://github.com/opengeos/maplibre-gl-typescript-examples).

## 🔧 R and ArcGIS

- [whiteboxR](https://github.com/opengeos/whiteboxR): the R frontend for WhiteboxTools
- [geolibre-r](https://github.com/opengeos/geolibre-r): GeoLibre for R, Quarto, and Shiny
- [WhiteboxTools-ArcGIS](https://github.com/opengeos/WhiteboxTools-ArcGIS) and [Whitebox-Next-Gen-ArcGIS](https://github.com/opengeos/Whitebox-Next-Gen-ArcGIS): ArcGIS toolboxes for Whitebox

## 💻 Web apps and templates

- [streamlit-geospatial](https://github.com/opengeos/streamlit-geospatial) and [streamlit-map-template](https://github.com/opengeos/streamlit-map-template): Streamlit apps for geospatial
- [solara-geospatial](https://github.com/opengeos/solara-geospatial), [solara-geemap](https://github.com/opengeos/solara-geemap), [solara-maplibre](https://github.com/opengeos/solara-maplibre), [solara-maxar](https://github.com/opengeos/solara-maxar), and [solara-template](https://github.com/opengeos/solara-template): Solara apps and templates
- [voila-geospatial](https://github.com/opengeos/voila-geospatial): Voila apps for geospatial
- [geospatial-dataviz](https://github.com/opengeos/geospatial-dataviz) and [surface-water-app](https://github.com/opengeos/surface-water-app): interactive data apps
- [lidar-viewer](https://github.com/opengeos/lidar-viewer): a web-based LiDAR point cloud viewer
- [vite-maplibre-react](https://github.com/opengeos/vite-maplibre-react), [cookiecutter-pypackage](https://github.com/opengeos/cookiecutter-pypackage), and [myst-website-template](https://github.com/opengeos/myst-website-template): project templates

## 🎓 Learning resources

- [Awesome-GEE](https://github.com/opengeos/Awesome-GEE): a curated list of Google Earth Engine resources
- [python-geospatial](https://github.com/opengeos/python-geospatial): Python packages for geospatial analysis with notebook examples
- [GeoAI-Tutorials](https://github.com/opengeos/GeoAI-Tutorials): Jupyter notebooks for GeoAI
- [pyqgis-cookbook](https://github.com/opengeos/pyqgis-cookbook): the PyQGIS cookbook as notebooks
- [NASA-OPERA](https://github.com/opengeos/NASA-OPERA): educational resources for NASA OPERA data

## 🤝 Get involved

- **Use and share**: star the projects you find useful and tell others about them.
- **Contribute**: bug reports, documentation fixes, and pull requests are welcome in every repository. Look for issues labeled `good first issue`.
- **Host a project with us**: if you maintain an open-source geospatial project and want to bring it to opengeos, open a request on the [Discussion Board](https://github.com/opengeos/opengeos.github.io/discussions).
- **Chat with us** on [Discord](https://discord.gg/UgZecTUq5P) or [Zulip](https://opengeos.zulipchat.com).
