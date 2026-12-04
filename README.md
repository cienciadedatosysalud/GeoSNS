# GeoSNS

GeoSNS is a browser-based geographic information system for exploring Spanish Basic Health Zones (Zonas Básicas de Salud, ZBS) and health areas, and for auditing proposed changes against the official cartography.

## Features

### Map viewer and area fusion

- Explore current official ZBS and health-area boundaries by year and autonomous community.
- View features on the map and in a searchable, sortable attribute table.
- Export the displayed map data as GeoJSON, the displayed data or selected features as Shapefile, and the attribute table as CSV.

### Topological audit

- Compare an uploaded GeoJSON FeatureCollection with the official Parquet dataset.
- Choose the official autonomous community, reference year, and comparison level (ZBS or health areas).
- Map the GeoJSON columns to the required fields: `ccaa_cd`, `zbs_cd`, `zbs_st`, `area_cd`, and `area_st`. For `ccaa_cd`, select either a file column or a fixed autonomous-community code.
- Review spatial and attribute differences, including new or removed zones, changed boundaries, renamed zones, and code or area changes.
- The map distinguishes the official baseline in red from the proposed data in blue. Click an affected area to highlight it and open and focus its justification.
- Each issue is marked as pending or justified, and the panel tracks overall progress.
- Export the audit report in TXT or Markdown.

Uploaded GeoJSON is read and processed in the browser. The map uses MapLibre GL and a CARTO basemap, so the browser needs network access to load map resources.

## Get or update the source code

For a first-time setup:

```bash
git clone https://github.com/cienciadedatosysalud/GeoSNS.git
cd GeoSNS
```

If you already have a local copy, update it from the repository:

```bash
cd GeoSNS
git pull https://github.com/cienciadedatosysalud/GeoSNS.git
```

## Requirements

- Node.js `>=22.12.0`
- The official dataset at `public/data/spain_zbs_historico.parquet`

## Run locally

```bash
npm install
npm run dev
```

To create a production build:

```bash
npm run build
npm run preview
```

---

# GeoSNS (Español)

GeoSNS es un sistema de información geográfica que funciona en el navegador. Permite consultar las Zonas Básicas de Salud (ZBS) y las Áreas de Salud de España, así como auditar cambios propuestos frente a la cartografía oficial.

## Funcionalidades

### Visor y fusiones

- Consultar los límites oficiales de las ZBS y las Áreas de Salud por año y comunidad autónoma.
- Explorar las geometrías en el mapa y en una tabla de atributos con búsqueda y ordenación.
- Exportar los datos cartográficos visibles en GeoJSON, los datos visibles o las entidades seleccionadas en Shapefile y la tabla de atributos en CSV.

### Auditoría topológica

- Comparar un GeoJSON de tipo FeatureCollection con el conjunto oficial en formato Parquet.
- Elegir la comunidad autónoma oficial, el año de referencia y el nivel de comparación (ZBS o Áreas de Salud).
- Asignar las columnas del GeoJSON a los campos obligatorios: `ccaa_cd`, `zbs_cd`, `zbs_st`, `area_cd` y `area_st`. Para `ccaa_cd`, se puede elegir una columna del archivo o un código fijo de comunidad autónoma.
- Revisar diferencias espaciales y de atributos, como zonas nuevas o eliminadas, cambios de límites, renombrados y cambios de código o de área.
- El mapa distingue en rojo la base oficial y en azul la propuesta. Al hacer clic en una zona afectada, se resalta y se abre y enfoca su campo de justificación.
- Cada incidencia indica si está pendiente o justificada, y el panel muestra el progreso total.
- Exportar el informe de auditoría en TXT o Markdown.

El GeoJSON subido se lee y procesa en el navegador. El mapa utiliza MapLibre GL y un mapa base de CARTO, por lo que se necesita conexión a Internet para cargar esos recursos.

## Obtener o actualizar el código fuente

Para descargar el proyecto por primera vez:

```bash
git clone https://github.com/cienciadedatosysalud/GeoSNS.git
cd GeoSNS
```

Si ya tienes una copia local, actualízala desde el repositorio:

```bash
cd GeoSNS
git pull https://github.com/cienciadedatosysalud/GeoSNS.git
```

## Requisitos

- Node.js `>=22.12.0`
- El conjunto oficial en `public/data/spain_zbs_historico.parquet`

## Ejecución local

```bash
npm install
npm run dev
```

Para generar y previsualizar la versión de producción:

```bash
npm run build
npm run preview
```
