# Tools Reference

This reference provides a quick index of all 50+ tools organized by category. Click through to detailed documentation for each category.

## Overview

GIS-MCP Server provides a comprehensive suite of geospatial tools for AI agents, covering everything from geocoding and routing to advanced spatial analysis and visualization. Tools are available in both FREE and PRO tiers.

**Total Tools: 53**
- **FREE Tools: 26** - Available to all users
- **PRO Tools: 27** - Requires PRO subscription

---

## Quick Reference Table

| Tool Name | Category | Description | Plan |
|-----------|----------|-------------|------|
| **geocode** | Geocoding | Convert address to coordinates | FREE |
| **reverse_geocode** | Geocoding | Convert coordinates to address | FREE |
| **batch_geocode** | Geocoding | Geocode multiple addresses at once (max 10) | PRO |
| **poi_search** | Geocoding | Search for points of interest | PRO |
| **geocode_autocomplete** | Geocoding | Autocomplete address suggestions | PRO |
| **address_validation** | Geocoding | Validate and standardize addresses | PRO |
| **demographics** | Geocoding | Get demographic data for location | PRO |
| **get_elevation** | Elevation | Get elevation for a point | FREE |
| **get_elevation_profile** | Elevation | Get elevation along a path | FREE |
| **route** | Routing | Calculate route between two points | FREE |
| **isochrone** | Routing | Generate reachable area polygon | FREE |
| **multi_stop_route** | Routing | Optimize route with multiple stops | PRO |
| **distance** | Geometry | Calculate distance between points | FREE |
| **buffer** | Geometry | Create buffer zone around geometry | FREE |
| **spatial_query** | Geometry | Perform spatial operations (intersection, union, etc.) | FREE |
| **transform_crs** | Geometry | Transform coordinates between CRS | FREE |
| **centroid** | Geometry | Calculate center point of geometry | FREE |
| **simplify** | Geometry | Simplify geometry by reducing points | FREE |
| **convex_hull** | Geometry | Generate convex hull around geometry | FREE |
| **envelope** | Geometry | Create bounding box around geometry | FREE |
| **validate_geometry** | Geometry | Check geometry validity | FREE |
| **area** | Geometry | Calculate area of polygon | FREE |
| **length** | Geometry | Calculate length of line | FREE |
| **utm_zone** | CRS | Determine UTM zone for coordinates | FREE |
| **crs_info** | CRS | Get information about a CRS | FREE |
| **spatial_join** | Vector Analysis | Join features based on spatial relationship | FREE |
| **clip** | Vector Analysis | Clip features by boundary | FREE |
| **dissolve** | Vector Analysis | Merge features based on attribute | FREE |
| **overlay** | Vector Analysis | Overlay analysis between layers | FREE |
| **merge** | Vector Analysis | Merge multiple layers into one | FREE |
| **read_raster** | Raster Analysis | Read raster data | PRO |
| **ndvi** | Raster Analysis | Calculate NDVI from satellite imagery | PRO |
| **hillshade** | Raster Analysis | Generate hillshade from elevation data | PRO |
| **slope** | Raster Analysis | Calculate slope from elevation data | PRO |
| **zonal_stats** | Raster Analysis | Calculate statistics by zones | PRO |
| **reproject_raster** | Raster Analysis | Reproject raster to different CRS | PRO |
| **raster_calc** | Raster Analysis | Perform raster calculations | PRO |
| **static_map** | Visualization | Generate static map image | PRO |
| **web_map** | Visualization | Create interactive web map | PRO |
| **choropleth_map** | Visualization | Create choropleth thematic map | PRO |
| **moran_i** | Spatial Statistics | Calculate global spatial autocorrelation | PRO |
| **local_moran** | Spatial Statistics | Calculate local spatial autocorrelation (LISA) | PRO |
| **getis_ord** | Spatial Statistics | Calculate Getis-Ord Gi* hot spot analysis | PRO |
| **spatial_weights** | Spatial Statistics | Generate spatial weights matrix | PRO |
| **read_file** | File Operations | Read geospatial file formats | FREE |
| **write_file** | File Operations | Write geospatial file formats | FREE |
| **list_favorites** | Favorites & Routes | List saved favorite locations | PRO |
| **add_favorite** | Favorites & Routes | Add location to favorites | PRO |
| **remove_favorite** | Favorites & Routes | Remove location from favorites | PRO |
| **list_saved_routes** | Favorites & Routes | List saved routes | PRO |
| **save_route** | Favorites & Routes | Save a route for later use | PRO |
| **remove_saved_route** | Favorites & Routes | Remove a saved route | PRO |

---

## Tools by Category

### Geocoding (7 tools)

Convert between addresses and coordinates, search for places, and validate addresses.

**FREE Tools:**
- **geocode** - Convert address or place name to coordinates
- **reverse_geocode** - Convert coordinates to human-readable address

**PRO Tools:**
- **batch_geocode** - Geocode multiple addresses in one request (max 10)
- **poi_search** - Search for points of interest near a location
- **geocode_autocomplete** - Get autocomplete suggestions for addresses
- **address_validation** - Validate and standardize address format
- **demographics** - Get demographic data for a location

See **[[Geocoding-Tools]]** for full documentation.

---

### Elevation (2 tools)

Query elevation data for points and paths.

**FREE Tools:**
- **get_elevation** - Get elevation (altitude) for a specific point
- **get_elevation_profile** - Get elevation data along a path with statistics

See **[[Elevation-Tools]]** for full documentation.

---

### Routing (3 tools)

Calculate routes, optimize multi-stop journeys, and analyze travel time zones.

**FREE Tools:**
- **route** - Calculate route between two points with turn-by-turn directions
- **isochrone** - Generate polygon showing area reachable within time limit

**PRO Tools:**
- **multi_stop_route** - Optimize route with multiple waypoints

See **[[Routing-Tools]]** for full documentation.

---

### Geometry (11 tools)

Perform geometric operations and calculations on spatial features.

**FREE Tools:**
- **distance** - Calculate distance between two points (haversine or geodesic)
- **buffer** - Create buffer zone around a geometry
- **spatial_query** - Perform spatial operations (intersection, union, difference, contains, etc.)
- **transform_crs** - Transform coordinates between different CRS
- **centroid** - Calculate center point of a geometry
- **simplify** - Simplify geometry by reducing coordinate points
- **convex_hull** - Generate convex hull (smallest convex polygon) around geometry
- **envelope** - Create bounding box (envelope) around geometry
- **validate_geometry** - Check if geometry is valid and repair if needed
- **area** - Calculate area of polygon features
- **length** - Calculate length of line features

See **[[Geometry-Tools]]** for full documentation.

---

### CRS (Coordinate Reference Systems) (2 tools)

Work with coordinate reference systems and projections.

**FREE Tools:**
- **utm_zone** - Determine appropriate UTM zone for coordinates
- **crs_info** - Get detailed information about a CRS (EPSG code)

See **[[CRS-Tools]]** for full documentation.

---

### Vector Analysis (5 tools)

Perform advanced vector analysis operations on spatial datasets.

**FREE Tools:**
- **spatial_join** - Join attributes from one layer to another based on spatial relationship
- **clip** - Clip features by boundary polygon
- **dissolve** - Merge features based on common attribute values
- **overlay** - Perform overlay analysis between two layers
- **merge** - Merge multiple feature layers into single layer

See **[[Vector-Analysis-Tools]]** for full documentation.

---

### Raster Analysis (7 tools - ALL PRO)

Analyze and process raster data including satellite imagery and elevation models.

**PRO Tools:**
- **read_raster** - Read raster data and metadata
- **ndvi** - Calculate Normalized Difference Vegetation Index from satellite imagery
- **hillshade** - Generate hillshade visualization from elevation data
- **slope** - Calculate slope from elevation raster
- **zonal_stats** - Calculate statistics for zones defined by vector features
- **reproject_raster** - Reproject raster to different CRS
- **raster_calc** - Perform raster calculator operations and band math

See **[[Raster-Tools]]** for full documentation.

---

### Visualization (3 tools - ALL PRO)

Create maps and visualizations of geospatial data.

**PRO Tools:**
- **static_map** - Generate static map image with markers and geometries
- **web_map** - Create interactive web map (HTML/Leaflet)
- **choropleth_map** - Create choropleth thematic map colored by attribute values

See **[[Visualization-Tools]]** for full documentation.

---

### Spatial Statistics (4 tools - ALL PRO)

Perform spatial statistical analysis to identify patterns and clusters.

**PRO Tools:**
- **moran_i** - Calculate Moran's I global spatial autocorrelation
- **local_moran** - Calculate Local Moran's I (LISA) for hot/cold spot analysis
- **getis_ord** - Calculate Getis-Ord Gi* statistic for hot spot analysis
- **spatial_weights** - Generate spatial weights matrix for spatial statistics

See **[[Statistics-Tools]]** for full documentation.

---

### File Operations (2 tools)

Read and write geospatial data in various formats.

**FREE Tools:**
- **read_file** - Read geospatial files (GeoJSON, Shapefile, GeoPackage, KML, GML)
- **write_file** - Write geospatial data to file (GeoJSON, Shapefile, GeoPackage)

See **[[File-Tools]]** for full documentation.

---

### Favorites & Routes (6 tools - ALL PRO)

Save and manage favorite locations and routes for quick access.

**PRO Tools:**
- **list_favorites** - List all saved favorite locations
- **add_favorite** - Add a location to favorites with name and optional notes
- **remove_favorite** - Remove a location from favorites
- **list_saved_routes** - List all saved routes
- **save_route** - Save a route with name and metadata for later retrieval
- **remove_saved_route** - Remove a saved route

See **[[PRO-Features]]** for full documentation.

---

## Tool Counts Summary

| Category | FREE Tools | PRO Tools | Total |
|----------|------------|-----------|-------|
| Geocoding | 2 | 5 | 7 |
| Elevation | 2 | 0 | 2 |
| Routing | 2 | 1 | 3 |
| Geometry | 11 | 0 | 11 |
| CRS | 2 | 0 | 2 |
| Vector Analysis | 5 | 0 | 5 |
| Raster Analysis | 0 | 7 | 7 |
| Visualization | 0 | 3 | 3 |
| Spatial Statistics | 0 | 4 | 4 |
| File Operations | 2 | 0 | 2 |
| Favorites & Routes | 0 | 6 | 6 |
| **TOTAL** | **26** | **27** | **53** |

---

## See Also

- **[[Getting-Started]]** - Quick start guide for new users
- **[[Geocoding-Tools]]** - Detailed geocoding tool documentation
- **[[Elevation-Tools]]** - Detailed elevation tool documentation
- **[[Routing-Tools]]** - Detailed routing tool documentation
- **[[Geometry-Tools]]** - Detailed geometry tool documentation
- **[[CRS-Tools]]** - Coordinate reference system tools
- **[[Vector-Analysis-Tools]]** - Vector analysis operations
- **[[Raster-Tools]]** - Raster analysis and processing
- **[[Visualization-Tools]]** - Map creation and visualization
- **[[Statistics-Tools]]** - Spatial statistics and analysis
- **[[File-Tools]]** - File I/O operations
- **[[PRO-Features]]** - PRO tier features and tools
- **[[API-Reference]]** - Complete API reference
- **[[Examples]]** - Usage examples and tutorials

*Last Updated: 2025-12-04*
