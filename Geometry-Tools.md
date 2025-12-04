# Geometry Tools

Complete reference for all geometry and vector analysis tools in GIS-MCP Server.

## Table of Contents

- [Overview](#overview)
- [Basic Geometry Tools](#basic-geometry-tools)
- [Advanced Geometry Tools](#advanced-geometry-tools)
- [CRS Tools](#crs-tools)
- [Vector Analysis Tools](#vector-analysis-tools)
- [GeoJSON Specification](#geojson-specification)
- [Coordinate Reference Systems](#coordinate-reference-systems)
- [Spatial Predicates](#spatial-predicates)
- [Performance Tips](#performance-tips)

---

## Overview

GIS-MCP Server provides a comprehensive suite of geometry and vector analysis tools, organized into four categories:

1. **Basic Geometry Tools** - Core operations requiring minimal dependencies
2. **Advanced Geometry Tools** - Sophisticated operations using Shapely
3. **CRS Tools** - Coordinate reference system utilities using pyproj
4. **Vector Analysis Tools** - Feature-level operations using GeoPandas

All tools are **FREE** and open-source. Some require additional Python libraries (shapely, pyproj, geopandas).

---

## Basic Geometry Tools

### 1. `distance` - Calculate Distance Between Points

Calculate the distance between two geographic points using either haversine or geodesic methods.

**Parameters:**
- `lat1` (float): Latitude of first point (-90 to 90)
- `lon1` (float): Longitude of first point (-180 to 180)
- `lat2` (float): Latitude of second point (-90 to 90)
- `lon2` (float): Longitude of second point (-180 to 180)
- `method` (string, optional): `"haversine"` or `"geodesic"` (default: `"geodesic"`)

**Returns:**
```json
{
  "success": true,
  "data": {
    "distance": {
      "meters": 343592.12,
      "kilometers": 343.59,
      "miles": 213.52,
      "feet": 1127270.08
    },
    "from": {"lat": 48.8566, "lon": 2.3522},
    "to": {"lat": 51.5074, "lon": -0.1278}
  },
  "metadata": {
    "method": "geodesic",
    "ellipsoid": "WGS84"
  },
  "error": null
}
```

**Usage Example:**
```python
# Calculate distance between Paris and London
result = await distance(
    lat1=48.8566, lon1=2.3522,  # Paris
    lat2=51.5074, lon2=-0.1278,  # London
    method="geodesic"
)
print(f"Distance: {result['data']['distance']['kilometers']} km")
```

**Methods Explained:**
- **Geodesic**: Uses WGS84 ellipsoid for accurate distances on Earth's surface (recommended)
- **Haversine**: Assumes spherical Earth; faster but slightly less accurate (good for most applications)

---

### 2. `buffer` - Create Buffer Zone

Create a buffer zone around any geometry at a specified distance.

**Parameters:**
- `geometry` (dict): GeoJSON geometry (Point, LineString, Polygon, etc.)
- `distance_meters` (float): Buffer distance in meters (must be positive)
- `resolution` (int, optional): Number of segments for curved edges (1-64, default: 16)

**Returns:**
```json
{
  "success": true,
  "data": {
    "geometry": {
      "type": "Polygon",
      "coordinates": [[[...]]]
    },
    "area_km2": 3.1416,
    "perimeter_km": 6.2832
  },
  "metadata": {
    "buffer_distance_m": 1000,
    "resolution": 16,
    "utm_zone": 32631,
    "input_type": "Point"
  },
  "error": null
}
```

**Usage Example:**
```python
# Create 1km buffer around a point
point = {
    "type": "Point",
    "coordinates": [2.3522, 48.8566]  # Paris
}

result = await buffer(
    geometry=point,
    distance_meters=1000,
    resolution=16
)
```

**Notes:**
- The tool automatically projects to UTM for accurate metric buffers
- Higher resolution values create smoother curves but increase complexity
- Buffer distance is always in meters regardless of input CRS

---

### 3. `spatial_query` - Spatial Operations & Predicates

Perform spatial operations and predicates between two geometries.

**Parameters:**
- `geometry1` (dict): First GeoJSON geometry
- `geometry2` (dict): Second GeoJSON geometry
- `operation` (string): Operation to perform

**Supported Operations:**

**Predicates** (return boolean):
- `contains`: Does geometry1 contain geometry2?
- `within`: Is geometry1 within geometry2?
- `intersects`: Do the geometries intersect?
- `overlaps`: Do the geometries overlap?

**Geometry Operations** (return geometry):
- `intersection`: Return the intersection
- `union`: Return the union
- `difference`: Return geometry1 minus geometry2

**Returns (Predicate):**
```json
{
  "success": true,
  "data": {
    "result": true,
    "operation": "contains"
  },
  "metadata": {
    "geometry1_type": "Polygon",
    "geometry2_type": "Point"
  },
  "error": null
}
```

**Returns (Geometry Operation):**
```json
{
  "success": true,
  "data": {
    "geometry": {
      "type": "Polygon",
      "coordinates": [[[...]]]
    },
    "is_empty": false,
    "operation": "intersection"
  },
  "metadata": {
    "geometry1_type": "Polygon",
    "geometry2_type": "Polygon"
  },
  "error": null
}
```

**Usage Examples:**
```python
# Check if polygon contains point
outer_polygon = {
    "type": "Polygon",
    "coordinates": [[[0, 0], [10, 0], [10, 10], [0, 10], [0, 0]]]
}
point = {
    "type": "Point",
    "coordinates": [5, 5]
}

result = await spatial_query(outer_polygon, point, "contains")
# result['data']['result'] = True

# Calculate intersection of two polygons
polygon1 = {
    "type": "Polygon",
    "coordinates": [[[0, 0], [2, 0], [2, 2], [0, 2], [0, 0]]]
}
polygon2 = {
    "type": "Polygon",
    "coordinates": [[[1, 1], [3, 1], [3, 3], [1, 3], [1, 1]]]
}

result = await spatial_query(polygon1, polygon2, "intersection")
# Returns the overlapping area as a new polygon
```

---

### 4. `transform_crs` - Transform Coordinate Reference Systems

Transform geometry coordinates between different coordinate reference systems.

**Parameters:**
- `geometry` (dict): GeoJSON geometry to transform
- `source_crs` (string): Source CRS identifier (e.g., `"EPSG:4326"`)
- `target_crs` (string): Target CRS identifier (e.g., `"EPSG:3857"`)

**Returns:**
```json
{
  "success": true,
  "data": {
    "geometry": {
      "type": "Point",
      "coordinates": [261848.28, 6250566.72]
    },
    "source_crs": "EPSG:4326",
    "target_crs": "EPSG:3857"
  },
  "metadata": {
    "source_crs_name": "WGS 84",
    "target_crs_name": "WGS 84 / Pseudo-Mercator",
    "source_is_geographic": true,
    "target_is_geographic": false
  },
  "error": null
}
```

**Usage Example:**
```python
# Transform from WGS84 to Web Mercator
point_wgs84 = {
    "type": "Point",
    "coordinates": [2.3522, 48.8566]  # [lon, lat]
}

result = await transform_crs(
    geometry=point_wgs84,
    source_crs="EPSG:4326",
    target_crs="EPSG:3857"
)
# Returns coordinates in Web Mercator projection
```

**Common CRS Codes:**
- `EPSG:4326`: WGS 84 (GPS coordinates)
- `EPSG:3857`: Web Mercator (used by Google Maps, OpenStreetMap)
- `EPSG:32633`: UTM Zone 33N (meters)
- See [EPSG codes](#epsg-codes-reference) for more

---

## Advanced Geometry Tools

These tools require the `shapely` library.

### 5. `centroid` - Get Centroid

Calculate the geometric center (centroid) of any geometry.

**Parameters:**
- `geometry` (dict): GeoJSON geometry

**Returns:**
```json
{
  "success": true,
  "data": {
    "centroid": {
      "type": "Point",
      "coordinates": [2.3522, 48.8566]
    },
    "lat": 48.8566,
    "lon": 2.3522
  },
  "metadata": {
    "input_type": "Polygon"
  },
  "error": null
}
```

**Usage Example:**
```python
# Get centroid of a polygon
polygon = {
    "type": "Polygon",
    "coordinates": [[[0, 0], [10, 0], [10, 10], [0, 10], [0, 0]]]
}

result = await centroid(geometry=polygon)
# Centroid will be at [5, 5]
```

---

### 6. `simplify` - Simplify Geometry

Simplify geometry using the Douglas-Peucker algorithm to reduce vertex count.

**Parameters:**
- `geometry` (dict): GeoJSON geometry
- `tolerance` (float): Simplification tolerance (in geometry units)
- `preserve_topology` (bool, optional): Prevent invalid geometries (default: true)

**Returns:**
```json
{
  "success": true,
  "data": {
    "geometry": {
      "type": "LineString",
      "coordinates": [[...]]
    },
    "original_vertices": 1000,
    "simplified_vertices": 250,
    "reduction_percent": 75.0
  },
  "metadata": {
    "tolerance": 0.001,
    "preserve_topology": true,
    "input_type": "LineString"
  },
  "error": null
}
```

**Usage Example:**
```python
# Simplify a complex coastline
complex_line = {
    "type": "LineString",
    "coordinates": [[...]]  # 1000 points
}

result = await simplify(
    geometry=complex_line,
    tolerance=0.001,
    preserve_topology=True
)
# Reduces to ~250 points while maintaining shape
```

**Tolerance Tips:**
- For WGS84 coordinates, tolerance is in degrees (e.g., 0.0001 ≈ 11m)
- For projected coordinates, tolerance is in the projection's units (meters for UTM)
- Start with small values and increase until desired simplification

---

### 7. `convex_hull` - Get Convex Hull

Calculate the convex hull (smallest convex polygon containing all points).

**Parameters:**
- `geometry` (dict): GeoJSON geometry

**Returns:**
```json
{
  "success": true,
  "data": {
    "geometry": {
      "type": "Polygon",
      "coordinates": [[[...]]]
    },
    "hull_type": "Polygon"
  },
  "metadata": {
    "input_type": "MultiPoint"
  },
  "error": null
}
```

**Usage Example:**
```python
# Get convex hull of scattered points
points = {
    "type": "MultiPoint",
    "coordinates": [[0, 0], [1, 3], [4, 1], [2, 5], [3, 2]]
}

result = await convex_hull(geometry=points)
# Returns the smallest polygon containing all points
```

---

### 8. `envelope` - Get Bounding Box

Get the minimum bounding box (envelope) of a geometry.

**Parameters:**
- `geometry` (dict): GeoJSON geometry

**Returns:**
```json
{
  "success": true,
  "data": {
    "geometry": {
      "type": "Polygon",
      "coordinates": [[[...]]]
    },
    "bounds": {
      "minx": 0.0,
      "miny": 0.0,
      "maxx": 10.0,
      "maxy": 10.0
    },
    "width": 10.0,
    "height": 10.0
  },
  "metadata": {
    "input_type": "LineString"
  },
  "error": null
}
```

**Usage Example:**
```python
# Get bounding box of a complex geometry
geometry = {
    "type": "Polygon",
    "coordinates": [[[...]]]
}

result = await envelope(geometry=geometry)
# Returns axis-aligned rectangle containing the geometry
```

---

### 9. `validate` - Validate & Fix Geometry

Validate geometry and automatically fix common issues.

**Parameters:**
- `geometry` (dict): GeoJSON geometry

**Returns:**
```json
{
  "success": true,
  "data": {
    "is_valid": false,
    "is_simple": true,
    "is_empty": false,
    "geometry_type": "Polygon",
    "validation_error": "Self-intersection at (2.5, 2.5)",
    "fixed_geometry": {
      "type": "Polygon",
      "coordinates": [[[...]]]
    },
    "was_fixed": true
  },
  "metadata": {
    "input_type": "Polygon"
  },
  "error": null
}
```

**Usage Example:**
```python
# Validate and fix a self-intersecting polygon
invalid_polygon = {
    "type": "Polygon",
    "coordinates": [[[0, 0], [2, 2], [2, 0], [0, 2], [0, 0]]]  # Self-intersecting
}

result = await validate(geometry=invalid_polygon)
if result['data']['was_fixed']:
    fixed = result['data']['fixed_geometry']
```

**Common Issues Detected:**
- Self-intersections
- Duplicate vertices
- Holes outside shells
- Invalid ring orientation
- Unclosed rings

---

### 10. `area` - Calculate Area

Calculate the area of a polygon in multiple units.

**Parameters:**
- `geometry` (dict): GeoJSON Polygon or MultiPolygon

**Returns:**
```json
{
  "success": true,
  "data": {
    "area": {
      "square_meters": 10000.0,
      "square_kilometers": 0.01,
      "hectares": 1.0,
      "acres": 2.471,
      "square_miles": 0.003861
    }
  },
  "metadata": {
    "utm_zone": 32631,
    "input_type": "Polygon"
  },
  "error": null
}
```

**Usage Example:**
```python
# Calculate area of a park
park_polygon = {
    "type": "Polygon",
    "coordinates": [[[...]]]
}

result = await area(geometry=park_polygon)
print(f"Area: {result['data']['area']['hectares']} hectares")
```

**Note:** Automatically projects to UTM for accurate metric calculations.

---

### 11. `length` - Calculate Length/Perimeter

Calculate the length of a line or perimeter of a polygon.

**Parameters:**
- `geometry` (dict): GeoJSON geometry

**Returns:**
```json
{
  "success": true,
  "data": {
    "length": {
      "meters": 5000.0,
      "kilometers": 5.0,
      "miles": 3.106856,
      "feet": 16404.2
    },
    "note": "For polygons, this returns the perimeter"
  },
  "metadata": {
    "utm_zone": 32631,
    "input_type": "LineString"
  },
  "error": null
}
```

**Usage Example:**
```python
# Calculate length of a trail
trail = {
    "type": "LineString",
    "coordinates": [[...]]
}

result = await length(geometry=trail)
print(f"Trail length: {result['data']['length']['kilometers']} km")
```

---

## CRS Tools

These tools require the `pyproj` library.

### 12. `utm_zone` - Get UTM Zone

Determine the appropriate UTM zone for a coordinate.

**Parameters:**
- `lat` (float): Latitude (-90 to 90)
- `lon` (float): Longitude (-180 to 180)

**Returns:**
```json
{
  "success": true,
  "data": {
    "zone_number": 31,
    "hemisphere": "N",
    "zone_letter": "N",
    "epsg_code": 32631,
    "crs_name": "WGS 84 / UTM zone 31N",
    "proj4": "+proj=utm +zone=31 +datum=WGS84 +units=m +no_defs"
  },
  "metadata": {
    "input_lat": 48.8566,
    "input_lon": 2.3522
  },
  "error": null
}
```

**Usage Example:**
```python
# Find UTM zone for Paris
result = await utm_zone(lat=48.8566, lon=2.3522)
print(f"Paris is in UTM zone {result['data']['zone_number']}{result['data']['hemisphere']}")
# Output: "Paris is in UTM zone 31N"
```

**UTM Zone Information:**
- Earth is divided into 60 zones (6° wide each)
- Each zone uses a transverse Mercator projection
- Provides accurate metric measurements within the zone
- Northern zones: EPSG 32601-32660
- Southern zones: EPSG 32701-32760

---

### 13. `crs_info` - Get CRS Metadata

Get detailed information about any coordinate reference system.

**Parameters:**
- `crs_code` (string): CRS identifier (e.g., `"EPSG:4326"`)

**Returns:**
```json
{
  "success": true,
  "data": {
    "name": "WGS 84",
    "is_geographic": true,
    "is_projected": false,
    "axis_info": [
      {
        "name": "Geodetic latitude",
        "direction": "north",
        "unit": "degree"
      },
      {
        "name": "Geodetic longitude",
        "direction": "east",
        "unit": "degree"
      }
    ],
    "area_of_use": {
      "name": "World",
      "bounds": [-180.0, -90.0, 180.0, 90.0]
    },
    "datum": "World Geodetic System 1984",
    "ellipsoid": "WGS 84",
    "proj4": "+proj=longlat +datum=WGS84 +no_defs",
    "wkt": "GEOGCS[\"WGS 84\", ...]",
    "epsg_code": 4326
  },
  "metadata": {
    "input_code": "EPSG:4326"
  },
  "error": null
}
```

**Usage Example:**
```python
# Get information about Web Mercator
result = await crs_info(crs_code="EPSG:3857")
print(f"Name: {result['data']['name']}")
print(f"Type: {'Geographic' if result['data']['is_geographic'] else 'Projected'}")
```

---

## Vector Analysis Tools

These tools require the `geopandas` library and work with feature collections.

### 14. `spatial_join` - Spatial Join

Join two feature collections based on spatial relationships.

**Parameters:**
- `left_features` (dict): Left GeoJSON FeatureCollection
- `right_features` (dict): Right GeoJSON FeatureCollection
- `how` (string, optional): Join type: `"inner"`, `"left"`, `"right"` (default: `"inner"`)
- `predicate` (string, optional): Spatial predicate: `"intersects"`, `"contains"`, `"within"`, `"crosses"`, `"touches"` (default: `"intersects"`)

**Returns:**
```json
{
  "success": true,
  "data": {
    "type": "FeatureCollection",
    "features": [...],
    "feature_count": 42
  },
  "metadata": {
    "how": "inner",
    "predicate": "intersects",
    "left_count": 50,
    "right_count": 30,
    "result_count": 42,
    "columns": ["name", "population", "district", "geometry"]
  },
  "error": null
}
```

**Usage Example:**
```python
# Join city points with country polygons
cities = {
    "type": "FeatureCollection",
    "features": [
        {
            "type": "Feature",
            "properties": {"name": "Paris", "population": 2165000},
            "geometry": {"type": "Point", "coordinates": [2.3522, 48.8566]}
        }
    ]
}

countries = {
    "type": "FeatureCollection",
    "features": [
        {
            "type": "Feature",
            "properties": {"name": "France", "code": "FR"},
            "geometry": {"type": "Polygon", "coordinates": [[...]]}
        }
    ]
}

result = await spatial_join(
    left_features=cities,
    right_features=countries,
    how="left",
    predicate="within"
)
# Each city now has country properties attached
```

**Join Types:**
- `inner`: Only features that match spatially
- `left`: All left features, with right properties where they match
- `right`: All right features, with left properties where they match

---

### 15. `clip` - Clip Features

Clip features to a boundary geometry.

**Parameters:**
- `features` (dict): GeoJSON FeatureCollection to clip
- `clip_geometry` (dict): GeoJSON geometry, Feature, or FeatureCollection to clip by

**Returns:**
```json
{
  "success": true,
  "data": {
    "type": "FeatureCollection",
    "features": [...],
    "feature_count": 15
  },
  "metadata": {
    "original_count": 25,
    "clipped_count": 15,
    "bounds": [-10.0, 35.0, 10.0, 55.0]
  },
  "error": null
}
```

**Usage Example:**
```python
# Clip roads to city boundary
roads = {
    "type": "FeatureCollection",
    "features": [...]  # Road LineStrings
}

city_boundary = {
    "type": "Polygon",
    "coordinates": [[...]]
}

result = await clip(
    features=roads,
    clip_geometry=city_boundary
)
# Returns only road segments within city boundary
```

**Note:** Features are cut at the boundary; partial features are included.

---

### 16. `dissolve` - Dissolve Features

Merge features together, optionally grouping by a property.

**Parameters:**
- `features` (dict): GeoJSON FeatureCollection
- `by` (string, optional): Property field to group by (default: dissolve all)
- `aggfunc` (string, optional): Aggregation function: `"first"`, `"last"`, `"sum"`, `"mean"` (default: `"first"`)

**Returns:**
```json
{
  "success": true,
  "data": {
    "type": "FeatureCollection",
    "features": [...],
    "feature_count": 5
  },
  "metadata": {
    "original_count": 50,
    "dissolved_count": 5,
    "dissolved_by": "region",
    "aggfunc": "sum"
  },
  "error": null
}
```

**Usage Example:**
```python
# Dissolve counties into regions
counties = {
    "type": "FeatureCollection",
    "features": [
        {
            "type": "Feature",
            "properties": {"name": "County A", "region": "North", "population": 50000},
            "geometry": {...}
        },
        {
            "type": "Feature",
            "properties": {"name": "County B", "region": "North", "population": 75000},
            "geometry": {...}
        }
    ]
}

result = await dissolve(
    features=counties,
    by="region",
    aggfunc="sum"  # Sum population values
)
# Returns one feature per region with combined geometries and summed populations
```

**Aggregation Functions:**
- `first`: Take first value
- `last`: Take last value
- `sum`: Sum numeric values
- `mean`: Average numeric values

---

### 17. `overlay` - Overlay Operations

Perform overlay operations between two feature collections.

**Parameters:**
- `features1` (dict): First GeoJSON FeatureCollection
- `features2` (dict): Second GeoJSON FeatureCollection
- `how` (string, optional): Operation: `"intersection"`, `"union"`, `"difference"`, `"symmetric_difference"`, `"identity"` (default: `"intersection"`)

**Returns:**
```json
{
  "success": true,
  "data": {
    "type": "FeatureCollection",
    "features": [...],
    "feature_count": 23
  },
  "metadata": {
    "operation": "intersection",
    "input1_count": 30,
    "input2_count": 20,
    "result_count": 23,
    "columns": ["name_1", "type_1", "name_2", "zone_2", "geometry"]
  },
  "error": null
}
```

**Usage Example:**
```python
# Find intersection of land use zones with parcels
land_use = {
    "type": "FeatureCollection",
    "features": [...]  # Zoning polygons
}

parcels = {
    "type": "FeatureCollection",
    "features": [...]  # Property parcels
}

result = await overlay(
    features1=parcels,
    features2=land_use,
    how="intersection"
)
# Returns parcels split by zoning boundaries with combined properties
```

**Overlay Operations:**
- `intersection`: Only areas where both overlap
- `union`: All areas from both (combines features)
- `difference`: Areas in features1 but not in features2
- `symmetric_difference`: Areas in either but not both
- `identity`: Features1 split by features2 boundaries

---

### 18. `merge` - Merge Feature Collections

Combine multiple feature collections into one.

**Parameters:**
- `feature_collections` (list): List of GeoJSON FeatureCollections

**Returns:**
```json
{
  "success": true,
  "data": {
    "type": "FeatureCollection",
    "features": [...],
    "feature_count": 150
  },
  "metadata": {
    "input_counts": [50, 75, 25],
    "total_count": 150,
    "columns": ["name", "type", "geometry"]
  },
  "error": null
}
```

**Usage Example:**
```python
# Merge data from multiple sources
dataset1 = {
    "type": "FeatureCollection",
    "features": [...]
}

dataset2 = {
    "type": "FeatureCollection",
    "features": [...]
}

dataset3 = {
    "type": "FeatureCollection",
    "features": [...]
}

result = await merge(
    feature_collections=[dataset1, dataset2, dataset3]
)
# Returns single FeatureCollection with all features
```

**Note:** All collections are reprojected to the CRS of the first collection.

---

## GeoJSON Specification

### Overview

GeoJSON is a format for encoding geographic data structures using JSON. All geometry tools in GIS-MCP use GeoJSON as the primary input/output format.

### Geometry Types

**Point:**
```json
{
  "type": "Point",
  "coordinates": [2.3522, 48.8566]
}
```

**LineString:**
```json
{
  "type": "LineString",
  "coordinates": [
    [2.3522, 48.8566],
    [2.3622, 48.8666],
    [2.3722, 48.8766]
  ]
}
```

**Polygon:**
```json
{
  "type": "Polygon",
  "coordinates": [
    [
      [0, 0],
      [10, 0],
      [10, 10],
      [0, 10],
      [0, 0]
    ]
  ]
}
```

**Polygon with Hole:**
```json
{
  "type": "Polygon",
  "coordinates": [
    [[0, 0], [10, 0], [10, 10], [0, 10], [0, 0]],
    [[2, 2], [8, 2], [8, 8], [2, 8], [2, 2]]
  ]
}
```

**MultiPoint:**
```json
{
  "type": "MultiPoint",
  "coordinates": [
    [2.3522, 48.8566],
    [2.3622, 48.8666]
  ]
}
```

**MultiLineString:**
```json
{
  "type": "MultiLineString",
  "coordinates": [
    [[0, 0], [1, 1]],
    [[2, 2], [3, 3]]
  ]
}
```

**MultiPolygon:**
```json
{
  "type": "MultiPolygon",
  "coordinates": [
    [[[0, 0], [1, 0], [1, 1], [0, 1], [0, 0]]],
    [[[2, 2], [3, 2], [3, 3], [2, 3], [2, 2]]]
  ]
}
```

**GeometryCollection:**
```json
{
  "type": "GeometryCollection",
  "geometries": [
    {"type": "Point", "coordinates": [0, 0]},
    {"type": "LineString", "coordinates": [[0, 0], [1, 1]]}
  ]
}
```

### Features and FeatureCollections

**Feature:**
```json
{
  "type": "Feature",
  "properties": {
    "name": "Paris",
    "population": 2165000,
    "country": "France"
  },
  "geometry": {
    "type": "Point",
    "coordinates": [2.3522, 48.8566]
  }
}
```

**FeatureCollection:**
```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "properties": {"name": "Paris"},
      "geometry": {"type": "Point", "coordinates": [2.3522, 48.8566]}
    },
    {
      "type": "Feature",
      "properties": {"name": "London"},
      "geometry": {"type": "Point", "coordinates": [-0.1278, 51.5074]}
    }
  ]
}
```

### Coordinate Order

**IMPORTANT:** GeoJSON always uses `[longitude, latitude]` order, not `[latitude, longitude]`.

```json
// CORRECT
{"type": "Point", "coordinates": [2.3522, 48.8566]}  // [lon, lat]

// WRONG
{"type": "Point", "coordinates": [48.8566, 2.3522]}  // [lat, lon] - INCORRECT!
```

### Valid Geometries

- All rings must be closed (first and last coordinates identical)
- Exterior rings must be counter-clockwise
- Interior rings (holes) must be clockwise
- No self-intersections
- Coordinates must be valid numbers (-180 to 180 for lon, -90 to 90 for lat in WGS84)

---

## Coordinate Reference Systems

### What is a CRS?

A Coordinate Reference System (CRS) defines how coordinates map to locations on Earth's surface. Different CRS are optimized for different purposes and regions.

### Geographic vs. Projected CRS

**Geographic CRS** (Latitude/Longitude):
- Coordinates in degrees
- Covers the entire globe
- Not suitable for distance/area calculations
- Example: WGS84 (EPSG:4326)

**Projected CRS** (X/Y or Easting/Northing):
- Coordinates in meters (or other linear units)
- Limited geographic extent
- Accurate for distance/area calculations
- Example: UTM, Web Mercator

### Common CRS

#### EPSG:4326 - WGS 84
```
Type: Geographic
Units: Degrees
Usage: GPS, global datasets
Extent: World
```

#### EPSG:3857 - Web Mercator
```
Type: Projected
Units: Meters
Usage: Web mapping (Google Maps, OpenStreetMap)
Extent: World (±85°)
Note: Distorts areas at high latitudes
```

#### EPSG:32633 - UTM Zone 33N
```
Type: Projected
Units: Meters
Usage: Accurate measurements in central Europe
Extent: 12°E to 18°E, northern hemisphere
```

#### EPSG:2154 - Lambert 93 (France)
```
Type: Projected
Units: Meters
Usage: Official CRS for France
Extent: France
```

### EPSG Codes Reference

**UTM Zones (Northern Hemisphere):**
- Zone 1N: EPSG:32601
- Zone 10N: EPSG:32610 (Western USA)
- Zone 31N: EPSG:32631 (Western Europe)
- Zone 33N: EPSG:32633 (Central Europe)
- Zone 50N: EPSG:32650 (Japan)

**UTM Zones (Southern Hemisphere):**
- Zone 1S: EPSG:32701
- Zone 30S: EPSG:32730 (Southern Africa)
- Zone 56S: EPSG:32756 (Australia)

**National/Regional Systems:**
- EPSG:27700 - British National Grid (UK)
- EPSG:2154 - Lambert 93 (France)
- EPSG:3035 - ETRS89 LAEA (Europe)
- EPSG:5070 - NAD83 Conus Albers (USA)
- EPSG:3395 - World Mercator

### Choosing the Right CRS

**For Global Web Maps:**
- Use EPSG:3857 (Web Mercator)

**For GPS Data:**
- Use EPSG:4326 (WGS84)

**For Accurate Measurements:**
- Use UTM zone for your area
- Use national/regional CRS if available

**For Area Calculations:**
- Never use EPSG:4326 or EPSG:3857
- Use equal-area projections (e.g., Albers, Lambert)
- Or use UTM for local areas

### CRS in GIS-MCP

Most tools that require metric calculations (buffer, area, length) automatically:
1. Detect the geometry's location
2. Select appropriate UTM zone
3. Project to UTM
4. Perform calculation
5. Project back to WGS84

You don't need to handle this manually unless you want specific projections.

---

## Spatial Predicates

Spatial predicates test relationships between geometries.

### Contains

Tests if geometry A completely contains geometry B.

```
A.contains(B) = True if:
- All of B is inside A
- No part of B touches A's boundary
```

**Example:**
```python
# Does the park contain the fountain?
park_polygon.contains(fountain_point) → True/False
```

### Within

Tests if geometry A is completely within geometry B.

```
A.within(B) = True if:
- All of A is inside B
- Inverse of contains: A.within(B) = B.contains(A)
```

**Example:**
```python
# Is the fountain within the park?
fountain_point.within(park_polygon) → True/False
```

### Intersects

Tests if geometries share any space.

```
A.intersects(B) = True if:
- Geometries share any point
- Most permissive predicate
```

**Example:**
```python
# Do the bus route and bike path intersect?
bus_route.intersects(bike_path) → True/False
```

### Overlaps

Tests if geometries overlap but neither contains the other.

```
A.overlaps(B) = True if:
- Geometries have same dimension
- Intersection has same dimension
- Each has points not in the other
```

**Example:**
```python
# Do these two land parcels overlap?
parcel1.overlaps(parcel2) → True/False
```

### Crosses

Tests if geometries cross each other.

```
A.crosses(B) = True if:
- Geometries have some but not all points in common
- Intersection has lower dimension than inputs
```

**Example:**
```python
# Does the road cross the river?
road_line.crosses(river_line) → True/False
```

### Touches

Tests if geometries touch at boundary but don't overlap.

```
A.touches(B) = True if:
- Geometries share boundary points
- Interiors don't intersect
```

**Example:**
```python
# Do these adjacent parcels touch?
parcel1.touches(parcel2) → True/False
```

### Equals

Tests if geometries are spatially equal.

```
A.equals(B) = True if:
- Same coordinates
- Same geometry type
- May have different vertex order
```

### Disjoint

Tests if geometries have no points in common.

```
A.disjoint(B) = True if:
- No shared points
- Inverse of intersects: A.disjoint(B) = !A.intersects(B)
```

### Visual Guide

```
┌─────────────────────────────────────────┐
│ CONTAINS                                 │
│  ┌─────────A─────────┐                  │
│  │    ┌───B───┐      │                  │
│  │    └───────┘      │                  │
│  └───────────────────┘                  │
│  A.contains(B) = True                   │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│ INTERSECTS                               │
│  ┌─────A─────┐                          │
│  │     ┌─────┼───B───┐                  │
│  └─────┼─────┘        │                  │
│        └──────────────┘                  │
│  A.intersects(B) = True                 │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│ TOUCHES                                  │
│  ┌────A────┐┌────B────┐                 │
│  │         ││         │                 │
│  └─────────┘└─────────┘                 │
│  A.touches(B) = True                    │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│ DISJOINT                                 │
│  ┌───A───┐      ┌───B───┐              │
│  │       │      │       │              │
│  └───────┘      └───────┘              │
│  A.disjoint(B) = True                   │
└─────────────────────────────────────────┘
```

---

## Performance Tips

### 1. Use Appropriate CRS

**Problem:** Calculating buffer in WGS84 degrees
```python
# SLOW and INACCURATE
buffer(geometry, distance_meters=1000)  # In WGS84
```

**Solution:** The tool handles this automatically, but be aware of the cost
```python
# Tools automatically project to UTM - this is optimal
buffer(geometry, distance_meters=1000)
```

### 2. Simplify Before Processing

**Problem:** Processing high-resolution data
```python
# SLOW - 50,000 vertices
overlay(detailed_coastline, study_area)
```

**Solution:** Simplify first
```python
# FASTER - 5,000 vertices, minimal quality loss
simplified = await simplify(detailed_coastline, tolerance=0.0001)
overlay(simplified['data']['geometry'], study_area)
```

### 3. Spatial Indexing (Large Datasets)

For vector analysis tools (spatial_join, clip, overlay), GeoPandas automatically uses spatial indexes. However:

- Smaller datasets (< 1000 features): No significant benefit
- Medium datasets (1000-100,000): Automatic optimization
- Large datasets (> 100,000): Consider splitting into tiles

### 4. Choose Right Operation

**Expensive Operations:**
- `overlay` with complex geometries
- `buffer` with high resolution
- `spatial_join` on large datasets

**Cheap Operations:**
- Predicates (contains, intersects, etc.)
- `centroid`
- `envelope`
- `bounds`

### 5. Batch Processing

**Problem:** Processing features one at a time
```python
# SLOW - Multiple round trips
for feature in features:
    result = await buffer(feature, 1000)
```

**Solution:** Use FeatureCollections
```python
# FASTER - Single operation
feature_collection = {
    "type": "FeatureCollection",
    "features": features
}
# Then use vector analysis tools that handle collections
```

### 6. Limit Feature Count

**Problem:** Loading entire large file
```python
# SLOW - Loads 1 million features
result = await read_file("huge_dataset.gpkg")
```

**Solution:** Use limit parameter
```python
# FASTER - Only loads what you need
result = await read_file("huge_dataset.gpkg", limit=1000)
```

### 7. Buffer Resolution

**Problem:** Unnecessarily high resolution
```python
# SLOW - 64 segments per quarter circle = 256 total
buffer(point, 1000, resolution=64)
```

**Solution:** Use appropriate resolution
```python
# FASTER - 16 is usually sufficient
buffer(point, 1000, resolution=16)
```

Resolution guide:
- 4-8: Draft/preview work
- 16: Default, good for most uses
- 32: High quality visualization
- 64: Only for final publication-quality maps

### 8. Validate Inputs

**Problem:** Processing invalid geometries
```python
# May fail or produce wrong results
overlay(broken_polygon1, broken_polygon2)
```

**Solution:** Validate first
```python
# Fix geometry issues before processing
validated = await validate(polygon)
if validated['data']['was_fixed']:
    polygon = validated['data']['fixed_geometry']
```

### 9. Memory Management

For very large operations:
- Process in chunks
- Use file-based formats (GeoPackage) instead of GeoJSON
- Consider using `read_file` with layers and limits
- Clear large variables when done

### 10. Coordinate Precision

**Problem:** Unnecessary precision in coordinates
```python
# SLOW - 15 decimal places
{"coordinates": [2.352222222222222, 48.856666666666666]}
```

**Solution:** Round to appropriate precision
```python
# FASTER - 6 decimal places ≈ 0.1m accuracy
{"coordinates": [2.352222, 48.856667]}
```

Precision guide:
- 4 decimal places: ±11 meters
- 5 decimal places: ±1.1 meters
- 6 decimal places: ±0.11 meters
- 7 decimal places: ±11 millimeters

---

## Best Practices

### Error Handling

Always check the `success` field:
```python
result = await distance(lat1=48.8566, lon1=2.3522, lat2=51.5074, lon2=-0.1278)

if result['success']:
    print(f"Distance: {result['data']['distance']['kilometers']} km")
else:
    print(f"Error: {result['error']}")
```

### Coordinate Order

Remember: GeoJSON uses `[longitude, latitude]`
```python
# CORRECT
{"type": "Point", "coordinates": [2.3522, 48.8566]}  # [lon, lat]

# WRONG
{"type": "Point", "coordinates": [48.8566, 2.3522]}  # [lat, lon]
```

### Validate Geometries

For production use, validate complex geometries:
```python
result = await validate(complex_polygon)
if not result['data']['is_valid']:
    print(f"Invalid: {result['data']['validation_error']}")
    geometry = result['data']['fixed_geometry']
```

### Use Metadata

Check metadata for operation details:
```python
result = await buffer(point, 1000)
utm_zone = result['metadata']['utm_zone']
print(f"Calculation performed in UTM zone {utm_zone}")
```

### CRS Awareness

Know your data's CRS:
```python
# Check CRS
crs_result = await crs_info("EPSG:4326")
print(f"Is geographic: {crs_result['data']['is_geographic']}")

# Transform when needed
transformed = await transform_crs(geometry, "EPSG:4326", "EPSG:3857")
```

---

## Additional Resources

- [GeoJSON Specification (RFC 7946)](https://tools.ietf.org/html/rfc7946)
- [EPSG.io - CRS Database](https://epsg.io/)
- [Shapely Documentation](https://shapely.readthedocs.io/)
- [GeoPandas Documentation](https://geopandas.org/)
- [Pyproj Documentation](https://pyproj4.github.io/pyproj/)

---

## Related Documentation

- [Getting Started](Getting-Started.md) - Installation and setup
- [Tools Reference](Tools-Reference.md) - All available tools
- [Examples](Examples.md) - Complete usage examples
- [Configuration](Configuration.md) - Server configuration

---

**Last Updated:** 2025-12-04
**Version:** 1.0
