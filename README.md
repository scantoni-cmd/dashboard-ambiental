# Dashboard ambiental · SIG del municipio de Palmira

Publicado en https://scantoni-cmd.github.io/dashboard-ambiental/

Sitio estático (GitHub Pages) del proyecto SIG del municipio de Palmira, Valle del Cauca. Curso Sistemas de Información Geográfica (5001152), Universidad Nacional de Colombia, sede Palmira, 2026-II. Autor: Santiago Cantoñi Chara.

- `index.html`: dashboard ambiental (coberturas CLC 2000–2018, matriz de cambio, precipitación 2024, buffer de 30 m, K-medias, método y limitaciones).
- Geovisor municipal (repositorio Q2): https://scantoni-cmd.github.io/Q2/
- StoryMap: https://storymaps.arcgis.com/stories/60e0aaafa9494f5da2c86122fe65990b
- `data/`: capas GeoJSON simplificadas (EPSG:4326) y `resultados.json`, generados desde las tablas consolidadas del proyecto (`04_ANALISIS_CONSOLIDADOS`). Ninguna cifra se calcula en el navegador a partir de datos distintos.
- `figuras/`: copias web (JPG) de los mapas y gráficos del proyecto, usadas en el StoryMap.
- `vendor/`: Leaflet 1.9.4 y Plotly 2.35.2 (copias locales, licencias BSD-2 y MIT).

Acceso público, de solo consulta: no requiere usuario, contraseña ni cuenta. No contiene claves ni datos personales.

Fuentes: IDEAM, coberturas de la tierra Corine Land Cover 1:100.000 y precipitación diaria (www.ideam.gov.co); IGAC, límite municipal (www.igac.gov.co); USGS, Landsat 8 OLI (earthexplorer.usgs.gov); ESA, Copernicus DEM GLO-30 (dataspace.copernicus.eu); OpenStreetMap, ríos y poblados (www.openstreetmap.org). Cálculos en MAGNA-SIRGAS 2018 / Origen-Nacional (EPSG:9377).

La versión anterior de este repositorio (tablero con pantalla de acceso) se conserva en la rama `respaldo-dashboard-ambiental-2026-12-08`.
