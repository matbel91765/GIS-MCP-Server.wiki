# File Tools

The GIS-MCP server provides powerful file operation tools for reading and writing geospatial data in various formats. These tools enable seamless conversion between formats, CRS transformations, and efficient data management.

## Available Tools

### 1. read_file

Read geospatial data from various file formats and return as a FeatureCollection with metadata.

**Description:**
The `read_file` tool loads geospatial data from disk, automatically detecting the format and coordinate reference system (CRS). It supports multiple vector formats and can optionally filter by layer and limit the number of features returned.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `file_path` | string | Yes | Absolute or relative path to the geospatial file |
| `layer` | string | No | Layer name to read (for multi-layer formats like GeoPackage) |
| `limit` | number | No | Maximum number of features to return (useful for large datasets) |

**Return Format:**

Returns a GeoJSON FeatureCollection with additional metadata:

```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "geometry": {
        "type": "Point",
        "coordinates": [-122.4194, 37.7749]
      },
      "properties": {
        "name": "San Francisco",
        "population": 883305,
        "state": "California"
      }
    }
  ],
  "metadata": {
    "crs": "EPSG:4326",
    "bounds": [-122.5194, 37.7049, -122.3194, 37.8449],
    "feature_count": 1,
    "driver": "GeoJSON",
    "layer": "default"
  }
}
```

**Usage Examples:**

```javascript
// Read a GeoJSON file
{
  "file_path": "./data/cities.geojson"
}

// Read a specific layer from a GeoPackage
{
  "file_path": "./data/regions.gpkg",
  "layer": "administrative_boundaries"
}

// Read first 100 features from a large Shapefile
{
  "file_path": "./data/parcels.shp",
  "limit": 100
}

// Read a KML file
{
  "file_path": "./exports/tour.kml"
}
```

---

### 2. write_file

Write a GeoJSON FeatureCollection to disk in various geospatial formats.

**Description:**
The `write_file` tool exports geospatial data to disk in the specified format. It handles CRS transformations, format-specific requirements, and provides detailed output information including file size.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `features` | FeatureCollection | Yes | GeoJSON FeatureCollection containing the features to write |
| `file_path` | string | Yes | Destination path for the output file (extension determines format if driver not specified) |
| `driver` | string | No | Output format driver: "GeoJSON", "ESRI Shapefile", "GPKG" (auto-detected from extension if omitted) |
| `crs` | string | No | Target coordinate reference system (e.g., "EPSG:4326", "EPSG:3857") |

**Return Format:**

Returns confirmation with file details:

```json
{
  "success": true,
  "file_path": "/absolute/path/to/output.geojson",
  "feature_count": 42,
  "file_size_bytes": 15680,
  "driver": "GeoJSON",
  "crs": "EPSG:4326"
}
```

**Usage Examples:**

```javascript
// Write GeoJSON (format auto-detected from extension)
{
  "features": {
    "type": "FeatureCollection",
    "features": [...]
  },
  "file_path": "./output/result.geojson"
}

// Write Shapefile with explicit driver
{
  "features": {...},
  "file_path": "./output/boundaries.shp",
  "driver": "ESRI Shapefile"
}

// Write GeoPackage with CRS transformation
{
  "features": {...},
  "file_path": "./output/data.gpkg",
  "driver": "GPKG",
  "crs": "EPSG:3857"
}

// Write KML for Google Earth
{
  "features": {...},
  "file_path": "./output/locations.kml",
  "driver": "KML"
}
```

---

## Supported Formats

### GeoJSON (.geojson, .json)

**Characteristics:**
- **Web-friendly:** JSON-based format, natively supported by web browsers
- **Human-readable:** Text-based, easy to inspect and edit
- **Single CRS:** Traditionally uses WGS84 (EPSG:4326)
- **No multi-layer support:** One FeatureCollection per file

**Best for:**
- Web applications and APIs
- Data exchange between systems
- Small to medium datasets
- Quick prototyping and debugging

**Limitations:**
- Larger file sizes compared to binary formats
- No native compression
- Limited to single layer

---

### Shapefile (.shp)

**Characteristics:**
- **Legacy format:** Industry standard since 1990s
- **Multi-file structure:** Requires companion files (.shx, .dbf, .prj, .cpg)
- **Wide compatibility:** Supported by virtually all GIS software
- **Single geometry type:** Each file contains only one geometry type

**Best for:**
- Legacy system integration
- Sharing data with traditional GIS users
- Long-term archival (if properly maintained)

**Limitations:**
- 2GB file size limit per file
- 10-character attribute name limit
- Requires multiple files for one dataset
- No support for complex data types
- Date/time handling issues

**Required companion files:**
- `.shp` - Geometry data
- `.shx` - Shape index
- `.dbf` - Attribute data
- `.prj` - Projection information (optional but recommended)
- `.cpg` - Character encoding (optional)

---

### GeoPackage (.gpkg)

**Characteristics:**
- **Modern format:** OGC standard based on SQLite
- **Multi-layer support:** Store multiple layers in a single file
- **Mixed geometry types:** Different layers can have different geometries
- **Full CRS support:** Stores complete spatial reference information
- **Efficient:** Binary format with spatial indexing

**Best for:**
- Complex multi-layer datasets
- Mobile applications (SQLite-based)
- Projects requiring multiple feature types
- Data requiring spatial indexing
- Modern GIS workflows

**Advantages:**
- Single file (no companions needed)
- No file size limitations (practical limit is 140TB)
- Stores raster and vector data
- Built-in validation and constraints
- Extensible with custom tables

---

### KML (.kml)

**Characteristics:**
- **Google Earth format:** Native format for Google Earth/Maps
- **XML-based:** Human-readable markup
- **Visualization-focused:** Includes styling and presentation
- **3D support:** Can include elevation data

**Best for:**
- Google Earth visualization
- GPS device compatibility
- Public-facing maps
- Tours and flyovers

**Limitations:**
- Less efficient than binary formats
- Limited attribute handling
- Presentation-oriented (not analysis-focused)

---

### GML (.gml)

**Characteristics:**
- **OGC standard:** Geography Markup Language
- **XML-based:** Complex but standardized schema
- **Full CRS support:** Comprehensive coordinate system handling
- **Schema validation:** Strict data structure enforcement

**Best for:**
- OGC web services (WFS)
- Government/regulatory data exchange
- Systems requiring strict validation
- Enterprise GIS integration

**Limitations:**
- Verbose XML structure (large files)
- Complex to parse
- Less common in modern workflows
- Steep learning curve

---

## Format Comparison Table

| Format | Multi-layer | Attributes | CRS Support | File Size | Web Use | Ease of Use |
|--------|-------------|------------|-------------|-----------|---------|-------------|
| **GeoJSON** | ❌ | Full | Single (4326) | Medium | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **Shapefile** | ❌ | Limited | Full | Small | ⭐⭐ | ⭐⭐⭐ |
| **GeoPackage** | ✅ | Full | Full | Small | ⭐⭐⭐ | ⭐⭐⭐⭐ |
| **KML** | ✅ | Limited | Single (4326) | Medium | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| **GML** | ✅ | Full | Full | Large | ⭐⭐ | ⭐⭐ |

**Legend:**
- ✅ = Supported
- ❌ = Not supported
- Stars (⭐) = Rating (1-5)

---

## File Conversion Workflows

### Shapefile to GeoJSON

Convert legacy Shapefile data to web-friendly GeoJSON format.

**Use case:** Modernizing legacy datasets for web applications

**Workflow:**
```javascript
// Step 1: Read the Shapefile
const shpData = await read_file({
  file_path: "./legacy/boundaries.shp"
});

// Step 2: Write as GeoJSON
await write_file({
  features: shpData,
  file_path: "./web/boundaries.geojson"
});
```

**Notes:**
- Automatically converts all attribute names
- Preserves CRS from .prj file
- Handles character encoding from .cpg file
- Single-step conversion

---

### GeoJSON to GeoPackage

Convert multiple GeoJSON files into a single multi-layer GeoPackage.

**Use case:** Consolidating web data for desktop GIS analysis

**Workflow:**
```javascript
// Step 1: Read multiple GeoJSON files
const cities = await read_file({
  file_path: "./data/cities.geojson"
});

const roads = await read_file({
  file_path: "./data/roads.geojson"
});

const parcels = await read_file({
  file_path: "./data/parcels.geojson"
});

// Step 2: Write to GeoPackage layers
// Note: Each write_file creates/appends to the GeoPackage
await write_file({
  features: cities,
  file_path: "./output/project.gpkg",
  driver: "GPKG",
  layer: "cities"
});

await write_file({
  features: roads,
  file_path: "./output/project.gpkg",
  driver: "GPKG",
  layer: "roads"
});

await write_file({
  features: parcels,
  file_path: "./output/project.gpkg",
  driver: "GPKG",
  layer: "parcels"
});
```

**Benefits:**
- Single file for entire project
- Preserves data relationships
- Efficient storage and indexing

---

### KML to GeoJSON

Convert Google Earth visualization data to GeoJSON for analysis.

**Use case:** Extracting fieldwork data from Google Earth

**Workflow:**
```javascript
// Step 1: Read KML file
const kmlData = await read_file({
  file_path: "./fieldwork/sites.kml"
});

// Step 2: Write as GeoJSON
await write_file({
  features: kmlData,
  file_path: "./analysis/sites.geojson"
});
```

**Notes:**
- Strips KML styling information
- Converts to WGS84 if needed
- Preserves description and name attributes

---

### Batch Conversion

Convert multiple files from one format to another.

**Use case:** Migrating an entire data library

**Workflow:**
```javascript
// Convert all Shapefiles in a directory to GeoJSON
const shapefiles = [
  "./legacy/layer1.shp",
  "./legacy/layer2.shp",
  "./legacy/layer3.shp"
];

for (const shpPath of shapefiles) {
  const data = await read_file({ file_path: shpPath });
  const outputPath = shpPath.replace('.shp', '.geojson').replace('legacy', 'modern');

  await write_file({
    features: data,
    file_path: outputPath
  });
}
```

---

## CRS Handling

### Auto-detection on Read

The `read_file` tool automatically detects the coordinate reference system from file metadata:

**Detection sources:**
- **Shapefile:** `.prj` file (Well-Known Text)
- **GeoPackage:** `gpkg_spatial_ref_sys` table
- **GeoJSON:** `crs` member (if present)
- **KML:** Always WGS84 (EPSG:4326)
- **GML:** From XML namespace declarations

**Example response:**
```json
{
  "type": "FeatureCollection",
  "features": [...],
  "metadata": {
    "crs": "EPSG:3857",
    "crs_name": "WGS 84 / Pseudo-Mercator",
    "crs_wkt": "PROJCS[...]"
  }
}
```

---

### Explicit CRS on Write

Specify the target CRS when writing files to transform coordinates:

**Common CRS codes:**
- `EPSG:4326` - WGS84 (latitude/longitude)
- `EPSG:3857` - Web Mercator (web maps)
- `EPSG:2154` - Lambert-93 (France)
- `EPSG:32633` - UTM Zone 33N
- `EPSG:27700` - British National Grid

**Example:**
```javascript
// Transform from WGS84 to Web Mercator
await write_file({
  features: wgs84Data,
  file_path: "./output/web_mercator.geojson",
  crs: "EPSG:3857"
});
```

---

### Common Transformations

#### Geographic to Projected

Convert latitude/longitude to meters for accurate distance calculations:

```javascript
// WGS84 (EPSG:4326) → UTM Zone 33N (EPSG:32633)
await write_file({
  features: geographicData,
  file_path: "./output/utm.gpkg",
  crs: "EPSG:32633"
});
```

**Use case:** Calculating areas and distances accurately

---

#### Projected to Geographic

Convert projected coordinates to latitude/longitude for web display:

```javascript
// State Plane → WGS84 (EPSG:4326)
await write_file({
  features: statePlaneData,
  file_path: "./output/wgs84.geojson",
  crs: "EPSG:4326"
});
```

**Use case:** Preparing data for web mapping libraries

---

#### Between Projected Systems

Transform between different projected coordinate systems:

```javascript
// UTM Zone 32N → UTM Zone 33N
await write_file({
  features: utm32Data,
  file_path: "./output/utm33.gpkg",
  crs: "EPSG:32633"
});
```

**Use case:** Merging datasets from adjacent UTM zones

---

### CRS Best Practices

1. **Always verify CRS:** Check metadata.crs after reading files
2. **Document transformations:** Keep track of coordinate system changes
3. **Match analysis CRS:** Use consistent CRS for spatial operations
4. **Choose appropriate CRS:**
   - Global data: EPSG:4326 (WGS84)
   - Web maps: EPSG:3857 (Web Mercator)
   - Local analysis: Local UTM or State Plane
5. **Preserve original:** Keep original CRS copy before transformations

---

## Best Practices

### Shapefile Companion Files

When working with Shapefiles, always manage companion files together:

**Required files:**
```
boundaries.shp   # Main file (geometry)
boundaries.shx   # Spatial index
boundaries.dbf   # Attribute table
boundaries.prj   # Projection info
```

**Optional but recommended:**
```
boundaries.cpg   # Character encoding (UTF-8)
boundaries.sbn   # Spatial index binary
boundaries.sbx   # Spatial index auxiliary
```

**Best practices:**
- Keep all files in the same directory
- Use identical base names
- Always include .prj file for CRS information
- Add .cpg file for international characters
- Zip together when sharing

**Common issues:**
- Missing .prj → Unknown CRS (assumes no projection)
- Missing .dbf → No attribute data
- Missing .shx → File cannot be opened
- Missing .cpg → Character encoding problems

---

### GeoPackage for Complex Datasets

Use GeoPackage when dealing with:

**Multi-layer projects:**
```javascript
// Single file contains multiple related layers
project.gpkg
  ├── administrative_boundaries
  ├── roads
  ├── buildings
  ├── points_of_interest
  └── land_use
```

**Advantages over multiple files:**
- Single file to manage and share
- Maintains relationships between layers
- Atomic transactions (all-or-nothing writes)
- Built-in spatial indexing
- Metadata storage

**Performance benefits:**
```javascript
// Efficient querying with spatial index
const limited = await read_file({
  file_path: "./data/large_dataset.gpkg",
  layer: "buildings",
  limit: 1000  // Fast retrieval from index
});
```

---

### GeoJSON for Web Applications

GeoJSON is ideal for web development:

**Why GeoJSON for web:**
1. **Native JavaScript:** Parse with `JSON.parse()`
2. **Leaflet/Mapbox ready:** Direct integration
3. **Human-readable:** Easy debugging
4. **API-friendly:** RESTful endpoints
5. **CORS-safe:** Serve from any domain

**Performance considerations:**
```javascript
// For large datasets, use limit parameter
const subset = await read_file({
  file_path: "./large_dataset.geojson",
  limit: 100  // Load only what you need
});
```

**Optimization tips:**
- Simplify geometries for basemaps
- Use GeoJSON-LD for tile generation
- Compress with gzip for transfer
- Consider GeoJSON Sequences for streaming
- Use TopoJSON for topology preservation

---

### Handling Large Files with Limit Parameter

The `limit` parameter prevents memory issues with large datasets:

**When to use limit:**
- Files with >10,000 features
- Quick data inspection
- Prototype development
- Testing workflows

**Example workflow:**
```javascript
// Step 1: Preview first 10 features
const preview = await read_file({
  file_path: "./huge_dataset.shp",
  limit: 10
});
console.log(`Dataset has ${preview.metadata.feature_count} total features`);

// Step 2: Process in chunks
const chunkSize = 1000;
const totalFeatures = preview.metadata.feature_count;

for (let offset = 0; offset < totalFeatures; offset += chunkSize) {
  const chunk = await read_file({
    file_path: "./huge_dataset.shp",
    limit: chunkSize,
    offset: offset  // Note: offset support varies by driver
  });

  // Process chunk...
}
```

**Memory guidelines:**
- <1,000 features: No limit needed
- 1,000-10,000: Consider limit
- 10,000-100,000: Use limit
- >100,000: Chunk processing required

---

### File Organization

Maintain clear directory structure:

```
project/
├── raw/              # Original source data
│   ├── boundaries.shp
│   └── points.kml
├── processed/        # Cleaned/transformed data
│   ├── boundaries.geojson
│   └── points.geojson
├── output/           # Analysis results
│   └── results.gpkg
└── archive/          # Versioned backups
    └── 2024-01-15/
```

---

## Error Handling

### Common File Format Errors

#### Invalid GeoJSON Structure

**Error:** `Invalid GeoJSON: missing 'type' property`

**Cause:** Malformed JSON structure

**Solution:**
```javascript
// Validate structure before processing
if (!data.type || data.type !== 'FeatureCollection') {
  throw new Error('Invalid FeatureCollection');
}
```

---

#### Shapefile Missing Companion Files

**Error:** `Cannot open Shapefile: missing .shx file`

**Cause:** Incomplete Shapefile set

**Solution:**
- Ensure all required files (.shp, .shx, .dbf) are present
- Check file naming (must match exactly)
- Verify file permissions

---

#### GeoPackage Layer Not Found

**Error:** `Layer 'boundaries' not found in GeoPackage`

**Cause:** Incorrect layer name or empty file

**Solution:**
```javascript
// List available layers first
const layers = await listGeoPackageLayers("./data.gpkg");
console.log("Available layers:", layers);

// Then read specific layer
const data = await read_file({
  file_path: "./data.gpkg",
  layer: layers[0]  // Use actual layer name
});
```

---

### CRS Issues

#### Unknown or Missing CRS

**Error:** `Cannot determine CRS for dataset`

**Cause:** Missing projection information

**Solution:**
```javascript
// Explicitly specify CRS when writing
await write_file({
  features: unknownCRSData,
  file_path: "./output/fixed.geojson",
  crs: "EPSG:4326"  // Specify known CRS
});
```

**For Shapefiles:** Add or recreate .prj file

---

#### Incompatible CRS Transformation

**Error:** `Cannot transform from EPSG:XXXX to EPSG:YYYY`

**Cause:** Unsupported transformation or missing datum shift files

**Solution:**
- Verify both CRS codes are valid
- Check if datum transformation is available
- Use intermediate CRS if needed (e.g., EPSG:4326)

---

### Character Encoding

#### Corrupted Attribute Data

**Error:** Garbled text in attribute fields (ÃƒÂ©, Ã±, etc.)

**Cause:** Character encoding mismatch

**Solution:**

**For Shapefiles:**
```
# Create .cpg file specifying encoding
echo "UTF-8" > boundaries.cpg
```

**For reading:**
```javascript
// Specify encoding if known
const data = await read_file({
  file_path: "./data.shp",
  encoding: "UTF-8"  // or "ISO-8859-1", "Windows-1252"
});
```

**Common encodings:**
- `UTF-8` - Modern standard (recommended)
- `ISO-8859-1` - Western European
- `Windows-1252` - Windows legacy
- `CP437` - DOS legacy

---

#### International Characters Not Displaying

**Cause:** Missing or incorrect .cpg file

**Solution:**
1. Always create .cpg file with Shapefiles
2. Use UTF-8 encoding for new files
3. Test with sample international characters

---

### File Access Errors

#### Permission Denied

**Error:** `EACCES: permission denied, open 'file.shp'`

**Solution:**
- Check file permissions
- Ensure file is not locked by another application
- Verify write permissions for output directory

---

#### File Path Not Found

**Error:** `ENOENT: no such file or directory`

**Solution:**
- Verify absolute vs. relative path
- Check for typos in filename
- Ensure directory exists for output files

---

#### Disk Space

**Error:** `ENOSPC: no space left on device`

**Solution:**
- Check available disk space
- Clean up temporary files
- Use more efficient formats (GeoPackage vs. Shapefile)

---

### Data Validation Errors

#### Invalid Geometries

**Error:** `Invalid geometry: self-intersection at coordinate [x, y]`

**Cause:** Topologically invalid geometry

**Solution:**
```javascript
// Clean geometries before writing
const cleaned = await cleanGeometry(features);
await write_file({
  features: cleaned,
  file_path: "./output/valid.geojson"
});
```

---

#### Attribute Type Mismatch

**Error:** `Cannot write attribute: type mismatch for field 'population'`

**Cause:** String value in numeric field

**Solution:**
- Validate attribute types before writing
- Convert strings to numbers where needed
- Use appropriate field types for target format

---

### Recovery Strategies

**General approach to errors:**

1. **Validate input:** Check file exists and format is correct
2. **Test with subset:** Use limit parameter to test with small data
3. **Check logs:** Review detailed error messages
4. **Verify CRS:** Ensure coordinate systems are properly defined
5. **Convert format:** Try intermediate format (e.g., Shapefile → GeoJSON → GeoPackage)
6. **Simplify data:** Remove complex attributes or geometries
7. **Check encoding:** Verify character encoding for text data

---

## Related Documentation

- [Coordinate Tools](./Coordinate-Tools.md) - CRS transformation and validation
- [Spatial Tools](./Spatial-Tools.md) - Geometric operations and analysis
- [API Reference](./API-Reference.md) - Complete tool specifications
- [Best Practices Guide](./Best-Practices.md) - Advanced workflows and optimization

---

## Support

For issues or questions:
- GitHub Issues: [github.com/your-org/gis-mcp-server/issues](https://github.com/your-org/gis-mcp-server/issues)
- Documentation: [gis-mcp-server.dev/docs](https://gis-mcp-server.dev/docs)
- Community: [discussions](https://github.com/your-org/gis-mcp-server/discussions)
