# Raster Tools (PRO)

All raster analysis tools require **rasterio** to be installed and are part of the **PRO tier** features.

```bash
pip install rasterio
```

## Table of Contents

- [Overview](#overview)
- [Supported Raster Formats](#supported-raster-formats)
- [Tools Reference](#tools-reference)
  - [read_raster](#read_raster)
  - [ndvi](#ndvi)
  - [hillshade](#hillshade)
  - [slope](#slope)
  - [zonal_stats](#zonal_stats)
  - [reproject_raster](#reproject_raster)
  - [raster_calc](#raster_calc)
- [Advanced Topics](#advanced-topics)
  - [NDVI Interpretation](#ndvi-interpretation)
  - [Terrain Analysis Workflows](#terrain-analysis-workflows)
  - [Zonal Statistics Use Cases](#zonal-statistics-use-cases)
  - [Band Math Expressions](#band-math-expressions)
  - [Memory Considerations](#memory-considerations)
- [Real-World Applications](#real-world-applications)
  - [Agriculture Monitoring](#agriculture-monitoring)
  - [Urban Heat Island Analysis](#urban-heat-island-analysis)
  - [Forest Cover Change Detection](#forest-cover-change-detection)
  - [Flood Modeling](#flood-modeling)
  - [Solar Potential Analysis](#solar-potential-analysis)

---

## Overview

Raster tools provide advanced geospatial analysis capabilities for working with gridded spatial data. These tools enable remote sensing analysis, terrain modeling, vegetation monitoring, and complex spatial calculations on satellite imagery and elevation models.

Raster data represents geographic space as a matrix of cells (pixels), where each cell contains a value representing information such as elevation, temperature, vegetation health, or spectral reflectance.

---

## Supported Raster Formats

GIS-MCP supports all raster formats compatible with GDAL/rasterio:

### Primary Formats
- **GeoTIFF (.tif, .tiff)** - Industry standard, supports compression, multiple bands, metadata
- **Cloud Optimized GeoTIFF (COG)** - Optimized for cloud storage and streaming
- **JPEG2000 (.jp2)** - High compression, lossless/lossy options
- **HDF (.hdf, .h5)** - Hierarchical format used by NASA, MODIS, Landsat
- **NetCDF (.nc)** - Climate and oceanographic data

### Satellite-Specific Formats
- **Landsat 8/9** - GeoTIFF bands
- **Sentinel-2** - JP2 and GeoTIFF
- **MODIS** - HDF-EOS format
- **ASTER** - HDF format

### Other Supported Formats
- **IMG (ERDAS Imagine)** - Legacy GIS format
- **ASCII Grid (.asc)** - Simple text-based format
- **BIL, BIP, BSQ** - Band interleaved formats
- **PNG, JPEG** - With world files for georeferencing

---

## Tools Reference

### read_raster

Read raster files and return comprehensive metadata and statistics.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `file_path` | string | Yes | - | Path to the raster file (GeoTIFF, etc.) |
| `band` | integer | No | `null` | Specific band to read (1-indexed). If null, reads all bands |
| `window` | object | No | `null` | Optional window dict with col_off, row_off, width, height for partial reads |

**Returns:**

```json
{
  "success": true,
  "data": {
    "file": "landsat8_scene.tif",
    "metadata": {
      "driver": "GTiff",
      "dtype": "uint16",
      "width": 7731,
      "height": 7871,
      "count": 11,
      "crs": "EPSG:32610",
      "bounds": {
        "left": 399960.0,
        "bottom": 4190220.0,
        "right": 632070.0,
        "top": 4426380.0
      },
      "transform": [30.0, 0.0, 399960.0, 0.0, -30.0, 4426380.0],
      "nodata": 0
    },
    "statistics": [
      {
        "band": 1,
        "min": 5421.0,
        "max": 18234.0,
        "mean": 8532.45,
        "std": 1234.56,
        "median": 8401.0,
        "valid_pixels": 60842501,
        "total_pixels": 60914001
      }
    ]
  }
}
```

**Response Fields:**

- `file` (string): Filename of the raster
- `metadata.driver` (string): Raster format driver (e.g., "GTiff")
- `metadata.dtype` (string): Data type (uint8, uint16, float32, etc.)
- `metadata.width` (integer): Width in pixels
- `metadata.height` (integer): Height in pixels
- `metadata.count` (integer): Number of bands
- `metadata.crs` (string): Coordinate reference system
- `metadata.bounds` (object): Spatial extent in CRS units
- `metadata.transform` (array): Affine transformation matrix
- `metadata.nodata` (number): NoData value
- `statistics` (array): Statistics for each band

**Example Usage:**

```json
{
  "file_path": "/data/satellite/landsat8_band4.tif",
  "band": 1
}
```

**Use Cases:**
- Inspect satellite imagery metadata
- Validate raster properties before processing
- Extract band statistics for quality assessment
- Verify CRS and spatial extent

---

### ndvi

Calculate Normalized Difference Vegetation Index (NDVI) from red and near-infrared bands.

**Formula:**
```
NDVI = (NIR - Red) / (NIR + Red)
```

**Scientific Background:**

NDVI is based on the principle that healthy vegetation strongly reflects near-infrared light (NIR) while absorbing red light for photosynthesis. The index ranges from -1 to +1:
- **-1 to 0**: Water, snow, clouds, bare soil
- **0 to 0.2**: Sparse or stressed vegetation, rock, sand
- **0.2 to 0.4**: Shrubs, grassland, senescing crops
- **0.4 to 0.7**: Temperate and tropical forests, healthy crops
- **0.7 to 1.0**: Very dense tropical rainforest

**Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `red_band_path` | string | Yes | - | Path to red band raster (Landsat 8: Band 4, Sentinel-2: Band 4) |
| `nir_band_path` | string | Yes | - | Path to NIR band raster (Landsat 8: Band 5, Sentinel-2: Band 8) |
| `output_path` | string | No | `null` | Optional path to save NDVI raster output |
| `red_band` | integer | No | `1` | Band number within red raster file |
| `nir_band` | integer | No | `1` | Band number within NIR raster file |

**Returns:**

```json
{
  "success": true,
  "data": {
    "statistics": {
      "min": -0.234,
      "max": 0.876,
      "mean": 0.452,
      "std": 0.187
    },
    "vegetation_classes_percent": {
      "water_or_bare": 12.3,
      "sparse_vegetation": 18.7,
      "moderate_vegetation": 34.2,
      "dense_vegetation": 34.8
    },
    "shape": [7871, 7731],
    "output_file": "/output/ndvi_20240315.tif"
  }
}
```

**Response Fields:**

- `statistics` (object): Min, max, mean, standard deviation of NDVI
- `vegetation_classes_percent` (object): Percentage of each vegetation class
- `shape` (array): Dimensions of output raster [height, width]
- `output_file` (string): Path to saved NDVI raster (if specified)

**Example Usage:**

```json
{
  "red_band_path": "/data/landsat8/LC08_B4.TIF",
  "nir_band_path": "/data/landsat8/LC08_B5.TIF",
  "output_path": "/output/ndvi_analysis.tif"
}
```

**Agricultural Applications:**
- **Crop health monitoring**: Identify stressed areas requiring intervention
- **Yield prediction**: NDVI correlates with biomass and crop productivity
- **Irrigation management**: Detect water stress before visible symptoms
- **Growth stage tracking**: Monitor phenological development
- **Variable rate application**: Create prescription maps for fertilizer/pesticide

**Interpretation Tips:**
- Compare NDVI values across time to detect changes
- Account for seasonal variations (bare soil in winter vs. summer)
- Combine with rainfall data for drought assessment
- Use ground truth data to calibrate thresholds for specific crops

---

### hillshade

Generate hillshade visualization from a Digital Elevation Model (DEM) for terrain visualization.

**Scientific Background:**

Hillshade simulates the illumination of terrain by a hypothetical light source positioned at a specified azimuth and altitude. It enhances the visual interpretation of topography by creating shadows and highlights, making elevation changes more apparent.

The algorithm calculates:
1. **Slope**: Rate of elevation change
2. **Aspect**: Direction of slope (compass direction)
3. **Illumination**: Angle between sun position and surface normal

**Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `dem_path` | string | Yes | - | Path to Digital Elevation Model raster |
| `output_path` | string | No | `null` | Optional path to save hillshade raster |
| `azimuth` | float | No | `315` | Sun azimuth in degrees (0-360). 0=N, 90=E, 180=S, 270=W, 315=NW |
| `altitude` | float | No | `45` | Sun altitude angle in degrees (0-90). 0=horizon, 90=overhead |
| `z_factor` | float | No | `1.0` | Vertical exaggeration factor for dramatic relief |

**Returns:**

```json
{
  "success": true,
  "data": {
    "shape": [3000, 4000],
    "min_value": 0,
    "max_value": 255,
    "azimuth": 315,
    "altitude": 45,
    "z_factor": 1.0,
    "output_file": "/output/hillshade.tif"
  }
}
```

**Response Fields:**

- `shape` (array): Output raster dimensions [height, width]
- `min_value` (integer): Minimum pixel value (0 = dark shadow)
- `max_value` (integer): Maximum pixel value (255 = bright highlight)
- `azimuth` (float): Sun azimuth used
- `altitude` (float): Sun altitude used
- `z_factor` (float): Vertical exaggeration applied
- `output_file` (string): Path to saved hillshade (if specified)

**Example Usage:**

```json
{
  "dem_path": "/data/elevation/srtm_30m.tif",
  "output_path": "/output/hillshade_nw.tif",
  "azimuth": 315,
  "altitude": 45,
  "z_factor": 2.0
}
```

**Visualization Tips:**
- **Azimuth 315° (NW)**: Default, provides good general terrain perception
- **Azimuth 45° (NE)**: Alternative angle for different shadow patterns
- **Multiple hillshades**: Combine hillshades from different angles for enhanced depth
- **Z-factor > 1**: Exaggerate low-relief terrain (coastal areas, plains)
- **Z-factor < 1**: Reduce exaggeration in mountainous terrain

**Applications:**
- Base layer for cartographic products
- Geomorphological analysis (identifying landforms)
- Archaeological site detection (subtle features)
- Trail planning and outdoor recreation maps
- Geological structure interpretation

---

### slope

Calculate terrain slope from a Digital Elevation Model.

**Scientific Background:**

Slope represents the rate of change of elevation, typically expressed as:
- **Degrees**: Angle from horizontal (0° = flat, 90° = vertical)
- **Percent**: Rise over run × 100 (100% = 45°)

Slope is computed using the gradient (first derivative) of the elevation surface in both X and Y directions.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `dem_path` | string | Yes | - | Path to Digital Elevation Model raster |
| `output_path` | string | No | `null` | Optional path to save slope raster |
| `units` | string | No | `"degrees"` | Output units: `"degrees"` or `"percent"` |

**Returns:**

```json
{
  "success": true,
  "data": {
    "statistics": {
      "min": 0.0,
      "max": 67.8,
      "mean": 12.4,
      "std": 8.9
    },
    "slope_classes_percent": {
      "flat (0-5°)": 35.2,
      "gentle (5-15°)": 28.7,
      "moderate (15-30°)": 24.1,
      "steep (30-45°)": 10.3,
      "very steep (>45°)": 1.7
    },
    "units": "degrees",
    "shape": [3000, 4000],
    "output_file": "/output/slope.tif"
  }
}
```

**Response Fields:**

- `statistics` (object): Min, max, mean, standard deviation of slope
- `slope_classes_percent` (object): Distribution across slope classes (degrees only)
- `units` (string): Units of measurement
- `shape` (array): Output dimensions [height, width]
- `output_file` (string): Path to saved slope raster (if specified)

**Example Usage:**

```json
{
  "dem_path": "/data/elevation/dem_10m.tif",
  "output_path": "/output/slope_degrees.tif",
  "units": "degrees"
}
```

**Slope Classification (Degrees):**

| Class | Range | Characteristics | Typical Uses |
|-------|-------|-----------------|--------------|
| Flat | 0-5° | Nearly level | Urban development, agriculture |
| Gentle | 5-15° | Slight slope | Parks, roads, residential |
| Moderate | 15-30° | Noticeable slope | Forestry, grazing, recreation |
| Steep | 30-45° | Difficult to traverse | Conservation, limited forestry |
| Very Steep | >45° | Near vertical | Cliffs, erosion-prone areas |

**Applications:**

1. **Land Use Planning**
   - Identify suitable areas for development
   - Zoning restrictions based on slope
   - Infrastructure placement (roads, utilities)

2. **Erosion Risk Assessment**
   - Slopes >30° are highly susceptible to landslides
   - Combine with soil type and rainfall data

3. **Agriculture**
   - Determine irrigation feasibility
   - Soil conservation planning
   - Mechanization suitability (slopes <15° for machinery)

4. **Trail Planning**
   - Hiking trails: typically <20°
   - Mountain biking: <30°
   - Accessible routes: <5°

5. **Solar Panel Installation**
   - Calculate optimal tilt angles
   - Identify suitable roof slopes

---

### zonal_stats

Calculate statistics for raster values within vector polygon zones.

**Scientific Background:**

Zonal statistics aggregates raster cell values falling within vector polygons, enabling analysis like:
- Average elevation within watersheds
- Total precipitation per county
- Mean NDVI per agricultural field
- Temperature statistics per land use class

**Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `raster_path` | string | Yes | - | Path to raster file to analyze |
| `zones_path` | string | Yes | - | Path to vector zones file (GeoJSON, Shapefile, GeoPackage) |
| `band` | integer | No | `1` | Band number to analyze |
| `stats` | array | No | `["min", "max", "mean", "std", "sum", "count"]` | Statistics to compute |

**Available Statistics:**
- `min`: Minimum value
- `max`: Maximum value
- `mean`: Average value
- `std`: Standard deviation
- `sum`: Total sum
- `count`: Number of valid pixels
- `median`: Median value

**Returns:**

```json
{
  "success": true,
  "data": {
    "zone_count": 45,
    "statistics_computed": ["min", "max", "mean", "std", "sum", "count"],
    "zones": [
      {
        "zone_id": 0,
        "min": 234.5,
        "max": 1876.3,
        "mean": 892.7,
        "std": 234.1,
        "sum": 125478.9,
        "count": 1405
      },
      {
        "zone_id": 1,
        "min": 156.2,
        "max": 2043.7,
        "mean": 745.3,
        "std": 312.5,
        "sum": 98234.2,
        "count": 1318
      }
    ]
  }
}
```

**Response Fields:**

- `zone_count` (integer): Number of zones processed
- `statistics_computed` (array): List of computed statistics
- `zones` (array): Statistics for each zone
  - `zone_id` (integer): Zone identifier (row index from vector file)
  - Additional fields based on requested statistics

**Example Usage:**

```json
{
  "raster_path": "/data/ndvi/ndvi_2024.tif",
  "zones_path": "/data/fields/agricultural_parcels.geojson",
  "band": 1,
  "stats": ["mean", "std", "count"]
}
```

**Requirements:**
- Requires **geopandas** package: `pip install geopandas`
- Vector and raster CRS will be automatically aligned
- Zones completely outside raster extent will return `no_data: true`

**Use Cases:**

1. **Precision Agriculture**
   - Average NDVI per field for variable rate application
   - Yield estimation per parcel
   - Irrigation scheduling based on moisture statistics

2. **Environmental Monitoring**
   - Mean temperature per ecological zone
   - Total rainfall per watershed
   - Air quality statistics per administrative boundary

3. **Urban Planning**
   - Average slope per zoning district
   - Population density estimates (downscaling census data)
   - Green space coverage per neighborhood

4. **Land Cover Analysis**
   - Forest biomass per ownership parcel
   - Impervious surface percentage per census block
   - Crop type classification accuracy assessment

5. **Climate Studies**
   - Regional temperature trends
   - Precipitation patterns by elevation zone
   - Snow water equivalent by mountain basin

**Performance Tips:**
- Simplify complex zone geometries for faster processing
- Use COG (Cloud Optimized GeoTIFF) for large rasters
- Filter zones to area of interest before processing
- Process in batches for thousands of zones

---

### reproject_raster

Reproject a raster to a different coordinate reference system (CRS).

**Scientific Background:**

Raster reprojection involves transforming the coordinate system while resampling pixel values to the new grid. The process:
1. Calculates new grid dimensions and extent
2. Maps each output pixel to input coordinates
3. Resamples input values using chosen method

**Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `input_path` | string | Yes | - | Path to input raster file |
| `output_path` | string | Yes | - | Path for output reprojected raster |
| `target_crs` | string | Yes | - | Target CRS (e.g., `"EPSG:4326"`, `"EPSG:3857"`) |
| `resampling` | string | No | `"nearest"` | Resampling method (see table below) |

**Resampling Methods:**

| Method | Best For | Description |
|--------|----------|-------------|
| `nearest` | Categorical data, land cover | Nearest neighbor - no new values created |
| `bilinear` | Continuous data, DEMs | Linear interpolation using 4 nearest pixels |
| `cubic` | High-quality imagery | Cubic convolution using 16 nearest pixels |
| `cubic_spline` | Smooth surfaces | Cubic spline interpolation |
| `lanczos` | High-quality photography | Windowed sinc function (sharp, minimal artifacts) |
| `average` | Downsampling | Average of all contributing pixels |
| `mode` | Categorical downsampling | Most common value in contributing pixels |

**Returns:**

```json
{
  "success": true,
  "data": {
    "output_file": "/output/landsat_wgs84.tif",
    "source_crs": "EPSG:32610",
    "target_crs": "EPSG:4326",
    "original_size": {
      "width": 7731,
      "height": 7871
    },
    "new_size": {
      "width": 8234,
      "height": 7456
    },
    "resampling_method": "bilinear"
  }
}
```

**Response Fields:**

- `output_file` (string): Path to reprojected raster
- `source_crs` (string): Original CRS
- `target_crs` (string): New CRS
- `original_size` (object): Input dimensions
- `new_size` (object): Output dimensions
- `resampling_method` (string): Method used

**Example Usage:**

```json
{
  "input_path": "/data/dem_utm.tif",
  "output_path": "/output/dem_wgs84.tif",
  "target_crs": "EPSG:4326",
  "resampling": "bilinear"
}
```

**Common CRS Codes:**

| EPSG | Name | Use Case |
|------|------|----------|
| 4326 | WGS 84 (lat/lon) | Global GPS, web mapping |
| 3857 | Web Mercator | Web maps (Google, OSM) |
| 32601-32660 | UTM North (WGS 84) | Regional analysis, northern hemisphere |
| 32701-32760 | UTM South (WGS 84) | Regional analysis, southern hemisphere |
| 5070 | NAD83 Albers Equal Area | US national maps, area calculations |
| 3035 | ETRS89 LAEA | European statistical analysis |

**Resampling Guidelines:**

- **Land Cover / Classification**: Use `nearest` to preserve original class values
- **Digital Elevation Models**: Use `bilinear` or `cubic` for smooth surfaces
- **Satellite Imagery**: Use `cubic` or `lanczos` for visual quality
- **Downsampling**: Use `average` for numerical data, `mode` for categorical
- **Upsampling**: `cubic` or `lanczos` better than `nearest` or `bilinear`

**Applications:**
- Standardize CRS for multi-source analysis
- Convert to WGS 84 for web mapping
- Transform to projected CRS for accurate area/distance calculations
- Match raster to vector data CRS

---

### raster_calc

Perform raster algebra using mathematical expressions (band math).

**Scientific Background:**

Raster algebra applies mathematical operations across one or more raster layers, enabling:
- Index calculations (NDVI, NDWI, SAVI, EVI)
- Change detection (difference, ratio)
- Multi-temporal analysis
- Model building (suitability, risk assessment)

**Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `expression` | string | Yes | - | Mathematical expression using variable names |
| `rasters` | object | Yes | - | Mapping of variable names to raster file paths |
| `output_path` | string | Yes | - | Path for output raster file |
| `band` | integer | No | `1` | Band number to use from each input raster |

**Supported Operations:**
- Arithmetic: `+`, `-`, `*`, `/`
- Parentheses: `(`, `)`
- NumPy functions: `np.sqrt()`, `np.log()`, `np.exp()`, `np.abs()`, `np.sin()`, `np.cos()`, etc.

**Returns:**

```json
{
  "success": true,
  "data": {
    "output_file": "/output/ndwi.tif",
    "expression": "(GREEN - NIR) / (GREEN + NIR)",
    "input_rasters": {
      "GREEN": "/data/landsat_b3.tif",
      "NIR": "/data/landsat_b5.tif"
    },
    "statistics": {
      "min": -0.876,
      "max": 0.543,
      "mean": -0.234
    },
    "shape": [7871, 7731]
  }
}
```

**Response Fields:**

- `output_file` (string): Path to output raster
- `expression` (string): Expression that was evaluated
- `input_rasters` (object): Variable to file mapping
- `statistics` (object): Statistics of result
- `shape` (array): Output dimensions [height, width]

**Example Usage:**

**1. Normalized Difference Water Index (NDWI)**
```json
{
  "expression": "(GREEN - NIR) / (GREEN + NIR)",
  "rasters": {
    "GREEN": "/data/sentinel2_B3.tif",
    "NIR": "/data/sentinel2_B8.tif"
  },
  "output_path": "/output/ndwi.tif"
}
```

**2. Soil Adjusted Vegetation Index (SAVI)**
```json
{
  "expression": "((NIR - RED) / (NIR + RED + 0.5)) * 1.5",
  "rasters": {
    "NIR": "/data/landsat_b5.tif",
    "RED": "/data/landsat_b4.tif"
  },
  "output_path": "/output/savi.tif"
}
```

**3. Change Detection (Difference)**
```json
{
  "expression": "T2 - T1",
  "rasters": {
    "T1": "/data/ndvi_2023.tif",
    "T2": "/data/ndvi_2024.tif"
  },
  "output_path": "/output/ndvi_change.tif"
}
```

**4. Enhanced Vegetation Index (EVI)**
```json
{
  "expression": "2.5 * ((NIR - RED) / (NIR + 6*RED - 7.5*BLUE + 1))",
  "rasters": {
    "NIR": "/data/b5.tif",
    "RED": "/data/b4.tif",
    "BLUE": "/data/b2.tif"
  },
  "output_path": "/output/evi.tif"
}
```

**5. Temperature Difference**
```json
{
  "expression": "SUMMER - WINTER",
  "rasters": {
    "SUMMER": "/data/temp_july.tif",
    "WINTER": "/data/temp_january.tif"
  },
  "output_path": "/output/temp_range.tif"
}
```

**Common Spectral Indices:**

| Index | Formula | Purpose |
|-------|---------|---------|
| NDVI | (NIR - Red) / (NIR + Red) | Vegetation health |
| NDWI | (Green - NIR) / (Green + NIR) | Water content |
| NDBI | (SWIR - NIR) / (SWIR + NIR) | Built-up areas |
| SAVI | ((NIR - Red) / (NIR + Red + L)) * (1 + L) | Vegetation with soil correction (L=0.5) |
| EVI | 2.5 * ((NIR - Red) / (NIR + 6*Red - 7.5*Blue + 1)) | Enhanced vegetation (reduces atmospheric effects) |
| NBR | (NIR - SWIR) / (NIR + SWIR) | Burn severity |

**Safety:**
- Expression is evaluated in sandboxed environment
- Only alphanumeric characters, operators, and parentheses allowed
- NumPy functions available via `np.` prefix

---

## Advanced Topics

### NDVI Interpretation

**Seasonal Variations:**
- **Spring**: Rapid increase as vegetation greens up (0.2 → 0.6)
- **Summer**: Peak values in temperate zones (0.6-0.8)
- **Fall**: Decline as senescence occurs (0.6 → 0.3)
- **Winter**: Low values, varies by climate

**Land Cover NDVI Ranges:**
- **Dense Forest**: 0.6-0.9
- **Grassland**: 0.2-0.5
- **Crops (growing season)**: 0.4-0.7
- **Sparse Vegetation**: 0.1-0.3
- **Bare Soil**: 0.0-0.1
- **Water Bodies**: -0.3-0.0
- **Snow/Ice**: -0.1-0.1
- **Clouds**: -0.2-0.2

**Temporal Analysis Best Practices:**
1. **Consistent Timing**: Compare same month year-over-year
2. **Atmospheric Correction**: Use surface reflectance products
3. **Cloud Masking**: Remove cloudy pixels before analysis
4. **Smoothing**: Apply temporal filters to reduce noise
5. **Reference Data**: Calibrate with field measurements

**Limitations:**
- Saturates at high biomass (values plateau >0.7)
- Affected by soil background in sparse vegetation
- Atmospheric effects (haze, aerosols) reduce accuracy
- Shadows and viewing angle introduce errors

---

### Terrain Analysis Workflows

**1. Complete DEM Analysis Pipeline**

```
Input: Raw DEM
  ↓
1. Fill sinks/depressions
  ↓
2. Calculate slope → Identify steep areas
  ↓
3. Calculate aspect → Determine sun exposure
  ↓
4. Calculate hillshade → Visualization
  ↓
5. Derive curvature → Identify ridges/valleys
  ↓
6. Delineate watersheds
  ↓
Output: Terrain derivatives
```

**2. Hydrology Workflow**

- **Flow Direction**: D8 or D-Infinity algorithms
- **Flow Accumulation**: Upstream contributing area
- **Stream Network**: Threshold flow accumulation
- **Watershed Delineation**: Pour point-based extraction
- **Slope-Area Analysis**: Erosion potential

**3. Viewshed Analysis**

- Input: DEM + observer point(s)
- Output: Visible/not visible classification
- Applications: Tower placement, scenic views, privacy

**4. Solar Radiation Modeling**

Inputs:
- DEM (slope, aspect)
- Latitude
- Day of year
- Time of day

Calculations:
- Direct radiation
- Diffuse radiation
- Topographic shading
- Sky view factor

Applications:
- Solar panel siting
- Building energy modeling
- Crop microclimate
- Snow melt modeling

---

### Zonal Statistics Use Cases

**Agricultural Decision Support**

```
Input Raster: NDVI time series
Zones: Field boundaries
Analysis: Track vegetation health per field

Output:
- Field 1: Mean NDVI = 0.72 (excellent)
- Field 2: Mean NDVI = 0.45 (stressed) ← irrigate
- Field 3: Mean NDVI = 0.38 (stressed) ← investigate
```

**Climate Impact Assessment**

```
Input Raster: Temperature anomaly
Zones: Ecological zones
Analysis: Climate change impacts by ecosystem

Output:
- Alpine: +2.1°C warming
- Montane Forest: +1.7°C warming
- Valley: +1.4°C warming
```

**Urban Heat Island Quantification**

```
Input Raster: Land surface temperature
Zones: Land use polygons
Analysis: Temperature by land use type

Output:
- Commercial: 38.2°C
- Residential: 34.5°C
- Parks: 28.7°C
- Water bodies: 24.3°C
```

**Watershed Management**

```
Input Raster: Rainfall intensity
Zones: Sub-basins
Analysis: Precipitation distribution

Output:
- Upper basin: 85mm (flood risk)
- Middle basin: 62mm (normal)
- Lower basin: 48mm (below normal)
```

---

### Band Math Expressions

**Advanced Index Examples:**

**1. Moisture Stress Index**
```python
expression = "(SWIR1 / NIR)"
# Higher values = more stress
# Landsat 8: Band 6 / Band 5
```

**2. Iron Oxide Ratio**
```python
expression = "RED / BLUE"
# Geological mapping
# Highlight iron-bearing minerals
```

**3. Normalized Burn Ratio (NBR)**
```python
expression = "(NIR - SWIR) / (NIR + SWIR)"
# Fire severity assessment
# Pre-fire vs. post-fire differencing
```

**4. Green Chromatic Coordinate**
```python
expression = "GREEN / (RED + GREEN + BLUE)"
# Phenology tracking
# Sensitive to green-up events
```

**5. Bare Soil Index**
```python
expression = "((SWIR + RED) - (NIR + BLUE)) / ((SWIR + RED) + (NIR + BLUE))"
# Identify bare soil
# Erosion risk mapping
```

**6. Multi-Temporal Change**
```python
expression = "(T2 - T1) / T1 * 100"
# Percent change
# Variables: T1 (time 1), T2 (time 2)
```

**7. Weighted Sum Suitability**
```python
expression = "(SLOPE * 0.3) + (ASPECT * 0.2) + (ELEVATION * 0.5)"
# Multi-criteria analysis
# Weights sum to 1.0
```

---

### Memory Considerations

**Large Raster Strategies:**

**1. Windowed Processing**
```python
# Read and process in chunks
window = {
  "col_off": 0,
  "row_off": 0,
  "width": 1000,
  "height": 1000
}
```

**2. Downsampling**
- Reduce resolution for exploratory analysis
- Full resolution for final production
- Pyramid/overview levels for multi-scale analysis

**3. Data Types**
- `uint8`: 0-255 (1 byte) - most efficient for visualization
- `uint16`: 0-65535 (2 bytes) - satellite imagery
- `float32`: Decimal values (4 bytes) - calculated indices
- `float64`: High precision (8 bytes) - avoid unless necessary

**4. Compression**
- GeoTIFF LZW compression: ~30-50% size reduction
- DEFLATE: Better compression, slower
- JPEG (lossy): High compression for visualization only

**5. Cloud Optimized GeoTIFF (COG)**
- Internal tiling for efficient partial reads
- Overviews for multi-resolution access
- HTTP range requests for cloud storage

**Memory Estimates:**
```
Memory = Width × Height × Bands × Bytes_per_pixel

Example: Landsat 8 scene (30m resolution)
7,731 × 7,871 × 11 bands × 2 bytes = 1.3 GB
```

**Best Practices:**
- Use appropriate data types
- Process by tiles/windows for large areas
- Delete intermediate files
- Monitor system memory usage
- Use COG format for cloud processing

---

## Real-World Applications

### Agriculture Monitoring

**Crop Health Surveillance**

**Workflow:**
1. Acquire multi-temporal satellite imagery (Sentinel-2, Landsat 8)
2. Calculate NDVI for each acquisition date
3. Create zonal statistics per agricultural field
4. Generate time series profiles
5. Identify anomalous fields (disease, pests, water stress)

**Case Study: Precision Farming**

```
Objective: Variable rate nitrogen application

Data:
- Sentinel-2 imagery (10m resolution)
- Field boundary polygons
- Soil type raster

Process:
1. Calculate NDVI from B4 (red) and B8 (NIR)
2. Zonal stats: Mean NDVI per field
3. Classify into vigor zones:
   - High vigor (NDVI > 0.6): Reduce nitrogen
   - Medium vigor (0.4-0.6): Standard rate
   - Low vigor (< 0.4): Increase nitrogen
4. Generate prescription map

Result:
- 15-20% fertilizer savings
- Improved crop uniformity
- Reduced environmental impact
```

**Irrigation Management**

```
Input:
- Daily NDVI from Planet imagery (3m resolution)
- Soil moisture model
- Weather data

Analysis:
- NDVI decline rate indicates water stress
- Combine with evapotranspiration estimates
- Prioritize fields for irrigation

Output:
- Irrigation scheduling recommendation
- Water budget optimization
```

**Yield Prediction**

```
Method: NDVI integration during growing season

Model:
Yield = a + b × (NDVI_vegetative × Days) + c × NDVI_reproductive

Accuracy: R² = 0.75-0.85 for corn and soybeans

Application: Pre-harvest logistics, marketing decisions
```

---

### Urban Heat Island Analysis

**Surface Temperature Mapping**

**Data Sources:**
- Landsat 8/9 Band 10 (Thermal Infrared)
- MODIS Land Surface Temperature
- Sentinel-3 SLSTR

**Workflow:**

1. **Acquire Thermal Imagery**
   ```
   Summer afternoon acquisition (2-3 PM)
   Clear sky conditions
   Growing season for max contrast
   ```

2. **Convert to Temperature**
   ```
   Digital Numbers → Radiance → Brightness Temperature
   Apply emissivity correction based on land cover
   ```

3. **Land Cover Classification**
   ```
   Classify into urban types:
   - Impervious surfaces (roads, buildings)
   - Vegetated areas (parks, trees)
   - Water bodies
   ```

4. **Calculate Heat Island Intensity**
   ```
   UHI Intensity = Urban Temperature - Rural Temperature

   Typical values:
   - Daytime: 2-5°C
   - Nighttime: 5-10°C
   ```

5. **Zonal Analysis**
   ```
   Input: Temperature raster
   Zones: Census blocks, neighborhoods
   Statistics: Mean, max temperature per zone
   ```

**Mitigation Analysis:**

```
Scenario modeling:

Baseline: Current conditions
  Mean temp: 34.2°C

Scenario 1: Add 20% tree canopy
  Expected reduction: -1.5°C

Scenario 2: Cool roofs (high albedo)
  Expected reduction: -0.8°C

Scenario 3: Combined approach
  Expected reduction: -2.1°C
```

**Health Impact Assessment:**

```
Link temperature to heat vulnerability:

Input Layers:
1. Surface temperature (raster)
2. Elderly population density (raster)
3. Access to cooling centers (vector buffer)

Raster Calc:
Risk = (Temperature × 0.5) + (Elderly × 0.3) + (Distance × 0.2)

Output: Heat vulnerability map
```

---

### Forest Cover Change Detection

**Deforestation Monitoring**

**Multi-Temporal Analysis:**

```
Time Series: 2020, 2021, 2022, 2023, 2024

For each year:
1. Calculate NDVI
2. Apply cloud mask
3. Create annual composite (median)

Change Detection:
Method 1: Difference
  Change = NDVI_2024 - NDVI_2020
  Threshold: Decrease > 0.3 = likely deforestation

Method 2: Trajectory Analysis
  Fit linear trend to NDVI time series
  Negative slope = declining forest health
  Abrupt breaks = disturbance events
```

**Workflow:**

1. **Pre-processing**
   - Atmospheric correction
   - Cloud and shadow masking
   - Topographic correction (mountainous areas)

2. **Forest Baseline**
   ```
   NDVI > 0.6 AND stable over 3+ years = forest
   Create forest mask
   ```

3. **Change Detection**
   ```
   Pixel-level:
   - Calculate NDVI difference
   - Threshold: < -0.3 = potential deforestation

   Object-level:
   - Segment changed areas
   - Filter by minimum size (e.g., > 0.5 hectares)
   - Classify change type (harvest, fire, conversion)
   ```

4. **Validation**
   ```
   High-resolution imagery (Planet, Sentinel-2)
   Field verification
   Accuracy assessment
   ```

**Example Results:**

```
Study Area: Amazon Basin (1,000 km²)
Time Period: 2020-2024

Detected Changes:
- 234 deforestation events
- Total area: 4,567 hectares
- Average patch size: 19.5 hectares
- 89% accuracy (validated with high-res imagery)

Hotspots:
- Cluster 1: 45% of changes (near new road)
- Cluster 2: 23% of changes (agricultural expansion)
- Dispersed: 32% (small-scale clearing)
```

**Biomass Loss Estimation:**

```
Input:
- Change area (hectares)
- Forest type biomass estimates (tons/hectare)
- Allometric equations

Calculation:
Carbon Loss = Area × Biomass × Carbon Fraction (0.47)

Example:
4,567 ha × 200 tons/ha × 0.47 = 429,298 tons carbon
```

---

### Flood Modeling

**Flood Inundation Mapping**

**Height Above Nearest Drainage (HAND)**

```
Concept: Relative elevation above nearest stream
Indicates flood susceptibility

Process:
1. Fill DEM sinks
2. Calculate flow direction
3. Delineate stream network
4. For each pixel, compute vertical distance to nearest stream
5. Apply water surface elevation scenarios

Example:
Water level = 5 meters above base flow
Flooded pixels: HAND < 5 meters
```

**Workflow:**

1. **DEM Preprocessing**
   ```
   - Fill depressions
   - Burn in stream network (ensure flow connectivity)
   - Smooth artifacts
   ```

2. **Hydraulic Parameters**
   ```
   Calculate slope for each stream segment

   Estimate roughness (Manning's n):
   - Urban: 0.02-0.05
   - Forest: 0.10-0.20
   - Crops: 0.03-0.05
   ```

3. **Flood Scenarios**
   ```
   Return Periods:
   - 10-year: Moderate flooding
   - 50-year: Major flooding
   - 100-year: Extreme flooding
   - 500-year: Catastrophic

   For each scenario:
   1. Estimate peak discharge (m³/s)
   2. Model water surface elevation
   3. Create inundation extent (DEM < water level)
   ```

4. **Zonal Impact Assessment**
   ```
   Input Zones: Buildings, land use, infrastructure
   Flooded area statistics:

   - Residential: 1,234 buildings affected
   - Agricultural: 567 hectares inundated
   - Roads: 23 km impassable
   - Critical facilities: 3 hospitals, 5 schools
   ```

**Risk Mapping:**

```
Raster Calc:
Risk = (Flood Depth × Velocity) × Vulnerability

Depth-Damage Functions:
- Residential: 0-50cm = minor, 50-150cm = major, >150cm = severe
- Agriculture: 0-30cm = low, 30-100cm = moderate, >100cm = total loss
- Infrastructure: Depth thresholds specific to asset type

Output: Economic loss estimates per scenario
```

**Real-Time Forecasting:**

```
Inputs:
- Rainfall forecast (next 48 hours)
- Current soil moisture (from satellite)
- River gauge data
- HAND model

Process:
1. Rainfall-runoff model
2. Predicted stream discharge
3. Inundation extent from HAND + discharge
4. Update every 6 hours

Output:
- Flood warning maps
- Evacuation zone recommendations
- Emergency response routing
```

---

### Solar Potential Analysis

**Rooftop Solar Assessment**

**Objective:** Identify suitable rooftops and estimate energy generation potential

**Data Requirements:**
- High-resolution DEM or DSM (Digital Surface Model)
- Building footprints (vector)
- Solar radiation model parameters

**Workflow:**

1. **Slope and Aspect Analysis**
   ```
   Optimal conditions (Northern Hemisphere):
   - Slope: 15-40° (latitude ± 15°)
   - Aspect: 135-225° (South-facing ± 45°)

   Calculate slope and aspect from DSM
   ```

2. **Solar Radiation Modeling**
   ```
   Inputs:
   - Latitude/Longitude
   - DEM/DSM (for shading)
   - Day of year
   - Atmospheric conditions

   Calculate for each pixel:
   - Direct radiation
   - Diffuse radiation
   - Reflected radiation
   - Topographic shading

   Aggregate: Annual solar irradiance (kWh/m²/year)
   ```

3. **Zonal Statistics per Building**
   ```
   Input Raster: Annual solar irradiance
   Zones: Building footprints
   Statistics: Mean, total irradiance

   Filter:
   - Mean irradiance > 1,200 kWh/m²/year
   - Flat or appropriate slope
   - Minimum area > 20 m²
   ```

4. **Energy Generation Estimate**
   ```
   Usable Area = Building Area × 0.7 (accounting for obstructions)
   System Size = Usable Area × Panel Efficiency (e.g., 0.2 for 20%)

   Annual Energy = Solar Irradiance × System Size × Performance Ratio (0.75-0.85)

   Example:
   Building: 200 m² roof
   Irradiance: 1,500 kWh/m²/year
   Usable area: 140 m²
   System size: 28 kW (140 × 0.2)
   Annual energy: 31,500 kWh (1,500 × 28 × 0.75)
   ```

5. **Economic Analysis**
   ```
   Installation cost: $3.00/watt × 28,000 watts = $84,000
   Annual savings: 31,500 kWh × $0.12/kWh = $3,780
   Payback period: $84,000 / $3,780 = 22 years

   Incentives (e.g., 30% tax credit):
   Net cost: $58,800
   New payback: 15.6 years
   ```

**City-Scale Analysis:**

```
Process:
1. Run solar analysis for all buildings
2. Rank by solar potential
3. Identify priority neighborhoods

Example Results (10,000 buildings analyzed):
- High potential (>1,500 kWh/m²/year): 3,245 buildings (32%)
- Medium potential (1,200-1,500): 4,123 buildings (41%)
- Low potential (<1,200): 2,632 buildings (27%)

Total potential: 145 MW installed capacity
Annual generation: 180 GWh
CO₂ reduction: 90,000 tons/year
```

**Utility-Scale Solar Siting:**

```
Multi-Criteria Analysis:

Raster Calc (Suitability Score):
Score = (Solar × 0.4) + (Slope × 0.2) + (Distance × 0.2) + (Land Use × 0.2)

Criteria:
1. Solar irradiance: Higher = better
2. Slope: Flatter = better (< 5°)
3. Distance to transmission: Closer = better
4. Land use: Avoid agricultural, protected areas

Constraints:
- Exclude: Water bodies, urban areas, steep slopes (>10°)
- Minimum contiguous area: 50 hectares

Output:
- Suitability map (0-100 score)
- Top 10 candidate sites
- Estimated capacity per site
```

**Temporal Analysis:**

```
Monthly variation:
- January: 800 kWh/m²
- June: 2,100 kWh/m²

Seasonal patterns inform:
- System design
- Energy storage requirements
- Grid integration planning
```

---

## Summary

Raster tools in GIS-MCP provide powerful capabilities for:

- **Remote Sensing**: Vegetation indices, spectral analysis, change detection
- **Terrain Analysis**: Slope, aspect, hillshade, viewshed, hydrology
- **Spatial Modeling**: Suitability analysis, risk mapping, resource assessment
- **Environmental Monitoring**: Climate, land cover, ecosystem health
- **Urban Planning**: Heat islands, solar potential, green infrastructure

**Key Advantages:**
- Comprehensive metadata and statistics
- Flexible reprojection and resampling
- Zonal statistics for summarization
- Band math for custom indices
- Integration with vector data
- Professional-grade accuracy

**Best Practices:**
- Use appropriate resampling methods for data type
- Validate results with ground truth data
- Consider temporal variations in indices
- Optimize for memory with large datasets
- Document CRS and processing steps
- Leverage COG for cloud workflows

For additional support, consult the [Tools Reference](Tools-Reference.md) and [Examples](Examples.md) documentation.
