# Data

Large files are not stored in git. The sources below are those of Table 11 of the IS 498 report (also in docs/data/data_sources.md).

| Source | Used for | Years available | Detail | Licence |
|---|---|---|---|---|
| Dynamic World V1 | Vegetation | 2015–2026 | 10 m | CC BY 4.0 |
| Landsat 8–9 Level-2 | Land surface temperature | 2013–2026 | 100 m | Free and open (USGS policy) |
| WorldPop R2025A | Population (estimated) | 2015–2030 | 100 m | CC BY 4.0 |
| OpenStreetMap | Neighbourhood names and boundaries | Current | — | ODbL |
| ESA WorldCover v200 | Choosing the hand-labelled points | 2021 | 10 m | CC BY 4.0 |
| Sentinel-2 Level-2A | Vegetation, only if Dynamic World is not accurate enough | 2017–2026 | 10 m | Copernicus terms (free, with credit) |

No licensed official boundary file is available, and OpenStreetMap boundaries have gaps: we close small gaps and leave out three neighbourhoods (report Section 9.1 and Table 4, risk 3).
