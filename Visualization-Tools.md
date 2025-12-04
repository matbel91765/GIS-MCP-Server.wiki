# Visualization Tools (PRO)

This guide provides comprehensive documentation for all visualization tools in the GIS MCP Server. These PRO-tier tools enable you to create professional static and interactive maps from your geospatial analysis results.

## Overview

The GIS MCP Server includes three powerful visualization tools that transform your geospatial data into compelling visual maps:

- **static_map**: Create high-quality static map images (PNG, PDF, SVG)
- **web_map**: Generate interactive HTML maps with zoom, pan, and popups
- **choropleth_map**: Build thematic maps with data-driven color schemes

**Requirements:** These tools require Folium and Matplotlib libraries. Install with:
```bash
pip install folium matplotlib geopandas contextily branca
```

---

## Table of Contents

- [Static Maps](#static-maps)
  - [Tool: static_map](#tool-static_map)
  - [Styling Options](#static-map-styling-options)
  - [Custom Symbology](#custom-symbology)
  - [Export Formats](#export-formats)
  - [Print-Quality Maps](#print-quality-maps)
- [Web Maps](#web-maps)
  - [Tool: web_map](#tool-web_map)
  - [Basemap Options](#basemap-options)
  - [Layer Controls](#layer-controls)
  - [Popups and Tooltips](#popups-and-tooltips)
  - [Custom Markers](#custom-markers)
  - [Embedding in Websites](#embedding-in-websites)
- [Choropleth Maps](#choropleth-maps)
  - [Tool: choropleth_map](#tool-choropleth_map)
  - [Color Schemes](#color-schemes)
  - [Classification Methods](#classification-methods)
  - [Legend Configuration](#legend-configuration)
  - [Normalization Techniques](#normalization-techniques)
  - [Thematic Mapping Best Practices](#thematic-mapping-best-practices)
- [Design Principles](#design-principles)
  - [Color Theory for Maps](#color-theory-for-maps)
  - [Visual Hierarchy](#visual-hierarchy)
  - [Accessibility Considerations](#accessibility-considerations)
  - [Mobile-Friendly Maps](#mobile-friendly-maps)
- [Integration](#integration)
  - [Exporting for Web Applications](#exporting-for-web-applications)
  - [Embedding in Reports](#embedding-in-reports)
  - [Combining with Dashboards](#combining-with-dashboards)
- [Common Scenarios](#common-scenarios)

---

## Static Maps

Static maps are ideal for reports, presentations, and publications where you need precise control over appearance and a fixed output format.

### Tool: static_map

Create high-quality static map images from GeoJSON features using Matplotlib.

#### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `features` | object/array | Yes | - | GeoJSON FeatureCollection, Feature, or list of features |
| `output_path` | string | No | None | Path to save image (PNG, PDF, SVG) |
| `title` | string | No | None | Map title displayed at the top |
| `figsize` | array[int] | No | `[10, 10]` | Figure size in inches `[width, height]` |
| `style` | object | No | Default blue | Style dictionary for features |
| `basemap` | boolean | No | `false` | Add OpenStreetMap basemap (requires contextily) |
| `return_base64` | boolean | No | `false` | Return base64-encoded image data |

#### Style Options

The `style` parameter accepts the following properties:

```json
{
  "fill_color": "#3388ff",
  "edge_color": "#000000",
  "alpha": 0.5,
  "linewidth": 1
}
```

| Style Property | Type | Default | Description |
|----------------|------|---------|-------------|
| `fill_color` | string | `"#3388ff"` | Fill color (hex, RGB, or named color) |
| `edge_color` | string | `"#000000"` | Border/outline color |
| `alpha` | float | `0.5` | Transparency (0=transparent, 1=opaque) |
| `linewidth` | float | `1` | Border line width in points |

#### Return Format

```json
{
  "success": true,
  "feature_count": 25,
  "bounds": [-122.5, 37.7, -122.3, 37.9],
  "file_path": "/path/to/map.png",
  "base64": "iVBORw0KGgoAAAANS...",
  "mime_type": "image/png"
}
```

**Response Fields:**
- `success` (boolean): Operation status
- `feature_count` (int): Number of features plotted
- `bounds` (array): Map extent `[minx, miny, maxx, maxy]`
- `file_path` (string): Path to saved file (if output_path provided)
- `base64` (string): Base64-encoded image (if return_base64=true or no output_path)
- `mime_type` (string): MIME type of the image

#### Example 1: Basic Static Map

**Request:**
```json
{
  "tool": "static_map",
  "arguments": {
    "features": {
      "type": "FeatureCollection",
      "features": [
        {
          "type": "Feature",
          "geometry": {
            "type": "Point",
            "coordinates": [-122.4194, 37.7749]
          },
          "properties": {
            "name": "San Francisco"
          }
        }
      ]
    },
    "output_path": "/output/san_francisco.png",
    "title": "San Francisco Location",
    "figsize": [12, 8]
  }
}
```

#### Example 2: Styled Polygon Map

**Request:**
```json
{
  "tool": "static_map",
  "arguments": {
    "features": {
      "type": "Feature",
      "geometry": {
        "type": "Polygon",
        "coordinates": [[
          [-122.5, 37.7],
          [-122.5, 37.9],
          [-122.3, 37.9],
          [-122.3, 37.7],
          [-122.5, 37.7]
        ]]
      },
      "properties": {
        "name": "Study Area"
      }
    },
    "output_path": "/output/study_area.svg",
    "title": "Study Area Boundary",
    "style": {
      "fill_color": "#ff6b6b",
      "edge_color": "#c92a2a",
      "alpha": 0.3,
      "linewidth": 2
    },
    "figsize": [10, 10]
  }
}
```

#### Example 3: Map with Basemap

**Request:**
```json
{
  "tool": "static_map",
  "arguments": {
    "features": {
      "type": "FeatureCollection",
      "features": [...]
    },
    "output_path": "/output/with_basemap.png",
    "title": "City Parks",
    "basemap": true,
    "style": {
      "fill_color": "#51cf66",
      "edge_color": "#2b8a3e",
      "alpha": 0.6,
      "linewidth": 1.5
    }
  }
}
```

### Static Map Styling Options

#### Color Specifications

You can specify colors in multiple formats:

**Hex Colors:**
```json
{
  "fill_color": "#3388ff",
  "edge_color": "#ffffff"
}
```

**RGB Tuples:**
```json
{
  "fill_color": [0.2, 0.5, 1.0],
  "edge_color": [1.0, 1.0, 1.0]
}
```

**Named Colors:**
```json
{
  "fill_color": "dodgerblue",
  "edge_color": "black"
}
```

#### Line Styles

For LineString geometries, you can control line appearance:

```json
{
  "edge_color": "#ff6b6b",
  "linewidth": 3,
  "alpha": 0.8
}
```

**Recommended Line Widths:**
- Roads/paths: 1-2 points
- Boundaries: 2-3 points
- Emphasis/highlight: 3-5 points

#### Transparency Effects

Use alpha values to create layered effects:

```json
{
  "fill_color": "#3388ff",
  "alpha": 0.3  // 30% opaque, 70% transparent
}
```

**Common Alpha Values:**
- 0.1-0.3: Subtle overlay, good for heatmaps
- 0.4-0.6: Standard feature visibility
- 0.7-0.9: Prominent features
- 1.0: Completely opaque

### Custom Symbology

#### Point Symbology

For point features, you can control marker appearance through Matplotlib:

```python
# Custom point styling (requires direct matplotlib access)
gdf.plot(
    ax=ax,
    color='#ff6b6b',
    markersize=100,
    marker='o',  # circle
    edgecolor='black',
    linewidth=1,
    alpha=0.8
)
```

**Common Markers:**
- `'o'`: Circle (default)
- `'s'`: Square
- `'^'`: Triangle up
- `'v'`: Triangle down
- `'D'`: Diamond
- `'*'`: Star

#### Line Symbology

For line features, control the stroke appearance:

```json
{
  "edge_color": "#228be6",
  "linewidth": 2.5,
  "alpha": 1.0
}
```

**Line Width Guidelines:**
- Minor roads: 0.5-1 point
- Major roads: 1.5-2.5 points
- Highways: 2.5-4 points
- Borders: 1-2 points (often dashed)

#### Polygon Symbology

Control both fill and outline:

```json
{
  "fill_color": "#51cf66",
  "edge_color": "#2b8a3e",
  "alpha": 0.5,
  "linewidth": 1.5
}
```

### Export Formats

#### PNG (Raster)

Best for web use, presentations, and screen display.

```json
{
  "output_path": "/output/map.png",
  "figsize": [12, 8]
}
```

**PNG Settings:**
- Default DPI: 150 (good quality)
- For high-res: Use larger figsize
- Transparent backgrounds: Not directly supported (white default)

**Use Cases:**
- PowerPoint presentations
- Web pages
- Email attachments
- Social media

#### PDF (Vector)

Best for print publications and reports.

```json
{
  "output_path": "/output/map.pdf",
  "figsize": [8.5, 11]  // Letter size
}
```

**PDF Advantages:**
- Scalable without quality loss
- Smaller file size for simple maps
- Editable in Adobe Illustrator/Inkscape
- Professional print quality

**Use Cases:**
- Scientific papers
- Reports and documentation
- Print posters
- Professional publications

#### SVG (Vector)

Best for web applications and further editing.

```json
{
  "output_path": "/output/map.svg",
  "figsize": [10, 10]
}
```

**SVG Advantages:**
- Scalable for any screen size
- Editable with vector software
- Web-friendly
- CSS styling possible

**Use Cases:**
- Interactive web graphics
- Design workflows
- Responsive web design
- Further customization needed

### Print-Quality Maps

For publication-ready maps, follow these guidelines:

#### Standard Paper Sizes

**US Letter (8.5" x 11"):**
```json
{
  "figsize": [8.5, 11],
  "output_path": "/output/letter.pdf"
}
```

**A4 (8.27" x 11.69"):**
```json
{
  "figsize": [8.27, 11.69],
  "output_path": "/output/a4.pdf"
}
```

**Tabloid/Ledger (11" x 17"):**
```json
{
  "figsize": [11, 17],
  "output_path": "/output/tabloid.pdf"
}
```

**Poster (24" x 36"):**
```json
{
  "figsize": [24, 36],
  "output_path": "/output/poster.pdf"
}
```

#### High-Resolution Output

The default DPI is 150. For higher quality, you would need to modify the source code or use the output in vector format (PDF/SVG).

**Recommended DPI:**
- Screen display: 72-96 DPI
- Standard print: 150-300 DPI
- High-quality print: 300-600 DPI

#### Print Considerations

1. **Color Mode**: Matplotlib uses RGB by default. For CMYK print, convert in post-processing
2. **Margins**: Use `bbox_inches='tight'` (automatically applied)
3. **Font Sizes**: Increase title and label sizes for large formats
4. **Line Weights**: Increase linewidth for large-format prints

---

## Web Maps

Interactive web maps enable users to explore data through zoom, pan, and interactive popups.

### Tool: web_map

Create interactive HTML maps using Folium with full interactivity.

#### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `features` | object/array | Yes | - | GeoJSON FeatureCollection, Feature, or list of features |
| `output_path` | string | No | temp file | Path to save HTML file |
| `center` | array[float] | No | auto | Map center `[lat, lon]` |
| `zoom` | int | No | `10` | Initial zoom level (1-18) |
| `title` | string | No | None | Map title displayed on the map |
| `layer_name` | string | No | `"Features"` | Name for the feature layer |
| `style` | object | No | Default blue | Leaflet style object |
| `popup_fields` | array[string] | No | All fields | Properties to show in popups |
| `basemap` | string | No | `"OpenStreetMap"` | Basemap provider name |

#### Style Options

The `style` parameter follows Leaflet styling conventions:

```json
{
  "color": "#3388ff",
  "fillColor": "#3388ff",
  "weight": 2,
  "opacity": 1,
  "fillOpacity": 0.5
}
```

| Style Property | Type | Default | Description |
|----------------|------|---------|-------------|
| `color` | string | `"#3388ff"` | Stroke/border color |
| `fillColor` | string | `"#3388ff"` | Fill color for polygons |
| `weight` | int | `2` | Stroke width in pixels |
| `opacity` | float | `1` | Stroke opacity (0-1) |
| `fillOpacity` | float | `0.5` | Fill opacity (0-1) |

#### Return Format

```json
{
  "success": true,
  "feature_count": 150,
  "center": [37.7749, -122.4194],
  "zoom": 12,
  "bounds": [-122.5, 37.7, -122.3, 37.9],
  "file_path": "/path/to/map.html",
  "html_size_kb": 245.6
}
```

**Response Fields:**
- `success` (boolean): Operation status
- `feature_count` (int): Number of features added
- `center` (array): Map center `[lat, lon]`
- `zoom` (int): Initial zoom level used
- `bounds` (array): Map extent `[minx, miny, maxx, maxy]`
- `file_path` (string): Path to HTML file
- `html_size_kb` (float): File size in kilobytes

#### Example 1: Basic Interactive Map

**Request:**
```json
{
  "tool": "web_map",
  "arguments": {
    "features": {
      "type": "FeatureCollection",
      "features": [
        {
          "type": "Feature",
          "geometry": {
            "type": "Point",
            "coordinates": [-122.4194, 37.7749]
          },
          "properties": {
            "name": "San Francisco City Hall",
            "address": "1 Dr Carlton B Goodlett Pl",
            "year_built": 1915
          }
        }
      ]
    },
    "output_path": "/output/sf_landmarks.html",
    "title": "San Francisco Landmarks",
    "center": [37.7749, -122.4194],
    "zoom": 13
  }
}
```

#### Example 2: Styled Polygons with Custom Popups

**Request:**
```json
{
  "tool": "web_map",
  "arguments": {
    "features": {
      "type": "FeatureCollection",
      "features": [
        {
          "type": "Feature",
          "geometry": {
            "type": "Polygon",
            "coordinates": [[...]]
          },
          "properties": {
            "neighborhood": "Mission District",
            "population": 55000,
            "area_sqkm": 4.5,
            "median_income": 75000
          }
        }
      ]
    },
    "output_path": "/output/neighborhoods.html",
    "title": "San Francisco Neighborhoods",
    "layer_name": "Neighborhoods",
    "popup_fields": ["neighborhood", "population", "median_income"],
    "style": {
      "color": "#e03131",
      "fillColor": "#ff6b6b",
      "weight": 2,
      "opacity": 1,
      "fillOpacity": 0.4
    },
    "basemap": "CartoDB positron"
  }
}
```

#### Example 3: Multi-Layer Map

For multiple layers, create separate web maps and merge manually, or add features incrementally to the same map (requires HTML editing).

### Basemap Options

Choose from several pre-configured basemap providers:

#### OpenStreetMap (Default)

Standard OSM basemap with streets, buildings, and labels.

```json
{
  "basemap": "OpenStreetMap"
}
```

**Characteristics:**
- Detailed street-level information
- Global coverage
- Free and open
- Updated by community

**Best For:** General-purpose maps, urban areas, routing

#### CartoDB Positron

Light, minimal basemap with subtle colors.

```json
{
  "basemap": "CartoDB positron"
}
```

**Characteristics:**
- Very light gray background
- Minimal labels
- Clean and modern
- Low visual noise

**Best For:** Thematic maps, data visualization, business dashboards

#### CartoDB Dark Matter

Dark theme basemap ideal for light-colored data.

```json
{
  "basemap": "CartoDB dark_matter"
}
```

**Characteristics:**
- Dark gray/black background
- White labels
- Modern aesthetic
- High contrast

**Best For:** Night-time data, heat maps, light-colored features

#### Stamen Terrain

Topographic basemap showing terrain and elevation.

```json
{
  "basemap": "Stamen Terrain"
}
```

**Characteristics:**
- Shows elevation shading
- Contour lines
- Natural features emphasized
- Good for outdoor recreation

**Best For:** Hiking trails, elevation analysis, outdoor recreation

#### Stamen Toner

High-contrast black and white basemap.

```json
{
  "basemap": "Stamen Toner"
}
```

**Characteristics:**
- Stark black and white
- High contrast
- Emphasis on roads and boundaries
- Artistic look

**Best For:** Artistic presentations, emphasis on data, print-friendly

### Layer Controls

The web_map tool automatically adds a layer control widget to the map, allowing users to toggle feature layers on/off.

#### Layer Naming

Use descriptive layer names:

```json
{
  "layer_name": "Public Parks"
}
```

Good layer names:
- Descriptive: "Bike Lanes", "School Districts", "Fire Stations"
- Concise: Keep under 20 characters
- Professional: Avoid abbreviations unless common

#### Multiple Layers

To add multiple layers, create the base map with web_map and then manually edit the HTML to add more layers, or use Python Folium directly.

### Popups and Tooltips

#### Automatic Popups

By default, all properties are shown in popups. Specify which fields to display:

```json
{
  "popup_fields": ["name", "population", "area_sqkm"]
}
```

**Popup Display:**
```
name: Mission District
population: 55000
area_sqkm: 4.5
```

#### Field Selection Strategy

**Show Only Important Fields:**
```json
{
  "popup_fields": ["building_name", "address", "year_built"]
}
```

**Tips:**
- Limit to 3-5 key fields
- Use human-readable field names
- Order by importance
- Avoid technical fields (IDs, codes)

#### HTML Formatting

Popups support basic HTML formatting. The tool generates:

```html
<b>name</b>: Mission District<br>
<b>population</b>: 55000<br>
<b>area_sqkm</b>: 4.5
```

### Custom Markers

The current implementation uses default markers. For custom marker icons, you would need to edit the generated HTML or use Folium directly.

**Default Marker Types by Geometry:**
- Points: Blue teardrop markers
- Lines: Blue solid lines
- Polygons: Blue filled polygons with borders

### Embedding in Websites

The generated HTML file is self-contained and can be embedded in several ways:

#### Direct Embedding (iframe)

```html
<iframe
  src="/maps/my_map.html"
  width="100%"
  height="600px"
  frameborder="0">
</iframe>
```

#### Responsive Embedding

```html
<div style="position: relative; padding-bottom: 56.25%; height: 0;">
  <iframe
    src="/maps/my_map.html"
    style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;"
    frameborder="0">
  </iframe>
</div>
```

#### Full Page

Simply host the HTML file and link to it directly:

```html
<a href="/maps/my_map.html">View Interactive Map</a>
```

#### HTML Extraction

The HTML file contains all necessary JavaScript and CSS inline. You can:
1. Copy the entire file contents
2. Paste into your web application
3. Style with additional CSS as needed

---

## Choropleth Maps

Choropleth maps visualize data using color-coded polygons, ideal for showing patterns across regions.

### Tool: choropleth_map

Create thematic choropleth maps with automatic color scaling.

#### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `features` | object | Yes | - | GeoJSON FeatureCollection with properties |
| `value_field` | string | Yes | - | Property name to use for coloring |
| `output_path` | string | No | temp file | Path to save HTML file |
| `center` | array[float] | No | auto | Map center `[lat, lon]` |
| `zoom` | int | No | `10` | Initial zoom level (1-18) |
| `title` | string | No | None | Map title |
| `color_scheme` | string | No | `"YlOrRd"` | Color scheme name |
| `legend_name` | string | No | value_field | Legend title |
| `bins` | int | No | `5` | Number of color bins |

#### Color Schemes

Available color schemes (currently limited to YlOrRd in implementation):

**Sequential (Single Hue):**
- `"YlOrRd"`: Yellow-Orange-Red (implemented)
- `"Blues"`: Light to dark blue
- `"Greens"`: Light to dark green
- `"Reds"`: Light to dark red

**Sequential (Multi-Hue):**
- `"YlGn"`: Yellow-Green
- `"YlGnBu"`: Yellow-Green-Blue
- `"YlOrBr"`: Yellow-Orange-Brown

**Diverging:**
- `"RdYlGn"`: Red-Yellow-Green
- `"RdYlBu"`: Red-Yellow-Blue
- `"RdGy"`: Red-Gray
- `"PiYG"`: Pink-Yellow-Green

**Note:** Current implementation uses YlOrRd. To use other schemes, modify the source code to reference different Branca colormaps.

#### Return Format

```json
{
  "success": true,
  "feature_count": 50,
  "value_field": "population",
  "value_range": {
    "min": 5000,
    "max": 250000
  },
  "center": [37.7749, -122.4194],
  "file_path": "/tmp/choropleth_xyz123.html"
}
```

#### Example 1: Population Density Map

**Request:**
```json
{
  "tool": "choropleth_map",
  "arguments": {
    "features": {
      "type": "FeatureCollection",
      "features": [
        {
          "type": "Feature",
          "geometry": {
            "type": "Polygon",
            "coordinates": [[...]]
          },
          "properties": {
            "county": "San Francisco",
            "population": 875000,
            "area_sqkm": 121.4,
            "density": 7208
          }
        },
        {
          "type": "Feature",
          "geometry": {
            "type": "Polygon",
            "coordinates": [[...]]
          },
          "properties": {
            "county": "San Mateo",
            "population": 766000,
            "area_sqkm": 1164,
            "density": 658
          }
        }
      ]
    },
    "value_field": "density",
    "output_path": "/output/population_density.html",
    "title": "Bay Area Population Density",
    "legend_name": "People per km²",
    "color_scheme": "YlOrRd",
    "bins": 5,
    "zoom": 9
  }
}
```

#### Example 2: Election Results Map

**Request:**
```json
{
  "tool": "choropleth_map",
  "arguments": {
    "features": {
      "type": "FeatureCollection",
      "features": [
        {
          "type": "Feature",
          "geometry": { "type": "Polygon", "coordinates": [[...]] },
          "properties": {
            "district": "District 1",
            "votes_candidate_a": 12500,
            "votes_candidate_b": 9800,
            "turnout_percent": 68.5
          }
        }
      ]
    },
    "value_field": "turnout_percent",
    "output_path": "/output/election_turnout.html",
    "title": "Voter Turnout by District",
    "legend_name": "Turnout (%)",
    "bins": 6
  }
}
```

#### Example 3: Sales Performance Map

**Request:**
```json
{
  "tool": "choropleth_map",
  "arguments": {
    "features": {
      "type": "FeatureCollection",
      "features": [
        {
          "type": "Feature",
          "geometry": { "type": "Polygon", "coordinates": [[...]] },
          "properties": {
            "region": "Northeast",
            "sales_q1": 1250000,
            "sales_q2": 1450000,
            "sales_growth": 16.0
          }
        }
      ]
    },
    "value_field": "sales_growth",
    "output_path": "/output/sales_growth.html",
    "title": "Q2 Sales Growth by Region",
    "legend_name": "Growth (%)",
    "color_scheme": "YlOrRd"
  }
}
```

### Color Schemes

#### Sequential Color Schemes

Use for data that progresses from low to high (population, income, elevation).

**YlOrRd (Yellow-Orange-Red):**
```
Light Yellow → Orange → Dark Red
#ffffcc → #feb24c → #800026
```

**Best For:**
- Population density
- Temperature
- Intensity/concentration data

**Blues:**
```
Light Blue → Dark Blue
#f7fbff → #08306b
```

**Best For:**
- Water depth
- Rainfall
- Cold temperature

**Greens:**
```
Light Green → Dark Green
#f7fcf5 → #00441b
```

**Best For:**
- Vegetation index
- Environmental health
- Forest coverage

#### Diverging Color Schemes

Use for data with a meaningful midpoint (e.g., above/below average, profit/loss).

**RdYlGn (Red-Yellow-Green):**
```
Red ← Yellow (neutral) → Green
#a50026 ← #ffffbf → #006837
```

**Best For:**
- Above/below average
- Positive/negative change
- Agree/disagree survey results

**RdYlBu (Red-Yellow-Blue):**
```
Red ← Yellow → Blue
#d73027 ← #ffffbf → #4575b4
```

**Best For:**
- Temperature anomalies
- Budget surplus/deficit
- Performance vs. target

#### Qualitative Color Schemes

For categorical data (not supported in current implementation but useful for reference):

**Set1, Set2, Set3:**
- Multiple distinct colors
- No implied ordering
- For categories, not values

**Best For:**
- Land use types
- Political parties
- Product categories

### Classification Methods

The current implementation uses linear classification. Here are common classification methods:

#### Equal Interval

Divides the data range into equal-sized bins.

```
Range: 0-100
Bins: 5
Classes: 0-20, 20-40, 40-60, 60-80, 80-100
```

**Advantages:**
- Easy to understand
- Good for evenly distributed data

**Disadvantages:**
- May create empty classes
- Can misrepresent skewed data

#### Quantile (Equal Count)

Each bin contains the same number of features.

```
Data: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 15, 20, 50
Bins: 4
Classes: 1-4, 5-8, 9-15, 20-50
```

**Advantages:**
- Balanced distribution across colors
- Good for skewed data

**Disadvantages:**
- Bin ranges can be uneven
- Similar values may be in different classes

#### Natural Breaks (Jenks)

Minimizes variance within classes, maximizes variance between classes.

```
Data: 1, 2, 3, 15, 16, 17, 50, 51, 52
Bins: 3
Classes: 1-3, 15-17, 50-52
```

**Advantages:**
- Identifies natural groupings
- Statistically optimal

**Disadvantages:**
- More complex
- Different data = different breaks (hard to compare maps)

#### Standard Deviation

Classes based on distance from the mean.

```
Mean: 50
Std Dev: 10
Classes: <30, 30-40, 40-60, 60-70, >70
```

**Advantages:**
- Shows deviation from average
- Good for normally distributed data

**Disadvantages:**
- Requires normal distribution
- Not intuitive for non-statisticians

**Current Implementation:** The tool uses a linear scale (similar to Equal Interval).

### Legend Configuration

The legend is automatically generated based on the value range and color scheme.

#### Legend Title

Specify a descriptive legend title:

```json
{
  "value_field": "population",
  "legend_name": "Population (thousands)"
}
```

**Good Legend Titles:**
- "Population Density (people/km²)"
- "Median Income ($)"
- "Voter Turnout (%)"
- "Temperature (°C)"

**Best Practices:**
- Include units in parentheses
- Use proper capitalization
- Keep concise (under 30 characters)
- Avoid abbreviations unless standard

#### Legend Position

The current implementation places the legend automatically. It appears as a color ramp with min/max values.

### Normalization Techniques

For meaningful comparisons, normalize your data before visualization:

#### Per Capita Normalization

Convert raw counts to per-person values:

```
Population Density = Total Population / Area
Crime Rate = Number of Crimes / Population × 1000
```

#### Percentage Normalization

Express values as percentages:

```
Unemployment Rate = (Unemployed / Labor Force) × 100
Turnout = (Votes Cast / Registered Voters) × 100
```

#### Index Normalization

Scale to 0-100 or 0-1:

```
Normalized Value = (Value - Min) / (Max - Min) × 100
```

#### Z-Score Normalization

Show standard deviations from mean:

```
Z-Score = (Value - Mean) / Standard Deviation
```

**Why Normalize?**
- Compare regions of different sizes
- Show rates, not just totals
- Reveal true patterns in data
- Enable fair comparisons

### Thematic Mapping Best Practices

#### 1. Choose the Right Classification

- **Even distribution**: Equal Interval
- **Skewed data**: Quantile
- **Natural groupings**: Natural Breaks
- **Deviations**: Standard Deviation

#### 2. Select Appropriate Colors

- **Sequential data**: Single-hue or multi-hue sequential
- **Diverging data**: Diverging schemes with neutral midpoint
- **No order**: Qualitative schemes (not for choropleth)

#### 3. Optimal Number of Classes

- **3-4 classes**: Simple story, clear patterns
- **5-7 classes**: Balanced detail and clarity (recommended)
- **8+ classes**: Too complex, hard to distinguish

#### 4. Consider Color Blindness

- Avoid red-green combinations for 8% of males
- Use ColorBrewer (colorbrewer2.org) colorblind-safe palettes
- Test with colorblind simulators

#### 5. Avoid Misleading Maps

- Don't map raw counts (normalize!)
- Include the data classification method
- Show data sources and date
- Indicate areas with missing data

---

## Design Principles

### Color Theory for Maps

#### Color Properties

**Hue**: The color itself (red, blue, green)
- Use different hues for categorical data
- Single hue gradients for sequential data

**Saturation**: Color intensity
- More saturated = more intense/important
- Less saturated = background/less important

**Value**: Lightness/darkness
- Light to dark shows low to high
- Consistent with human perception

#### Sequential Color Schemes

Progress from light to dark in a single hue:

```
Light Blue → Medium Blue → Dark Blue
Low values   Medium values  High values
```

**Use For:**
- Population
- Income
- Temperature
- Any ordered data

#### Diverging Color Schemes

Two contrasting colors with a neutral middle:

```
Red ← Light Gray → Blue
Negative  Neutral  Positive
```

**Use For:**
- Profit/Loss
- Above/Below Average
- Change over time (increase/decrease)
- Political data (left/right)

#### Color Contrast

Ensure sufficient contrast between:
- Features and basemap
- Adjacent features
- Legend colors

**Contrast Ratios:**
- 4.5:1 minimum for readability
- 7:1 for accessibility compliance (WCAG AAA)

### Visual Hierarchy

#### Primary Elements (Most Prominent)

- Main data layer
- Key features of interest
- Map title

**Design Choices:**
- Bright colors
- Larger sizes
- High opacity
- Thick lines

#### Secondary Elements (Supporting)

- Basemap
- Reference layers
- Context features

**Design Choices:**
- Muted colors
- Thinner lines
- Lower opacity (0.3-0.5)
- Gray tones

#### Tertiary Elements (Background)

- Labels
- Grid lines
- Legends
- Scale bars

**Design Choices:**
- Subtle colors
- Small text
- Low opacity
- Positioned to not interfere

### Accessibility Considerations

#### Color Blindness

**Protanopia/Deuteranopia (Red-Green Color Blindness):**
- Affects ~8% of males, ~0.5% of females
- Avoid red-green color schemes
- Use blue-yellow or blue-orange instead

**Tritanopia (Blue-Yellow Color Blindness):**
- Rare (~0.001% of population)
- Avoid blue-yellow schemes
- Use red-green or red-purple

**Achromatopsia (Total Color Blindness):**
- Very rare
- Use patterns and textures, not just color
- Ensure value contrast is sufficient

#### Testing for Accessibility

**Tools:**
- ColorBrewer 2.0 (colorblind-safe palettes)
- Coblis (colorblind simulator)
- Sim Daltonism (Mac app)

**Best Practices:**
- Use ColorBrewer recommended palettes
- Include patterns/textures for print maps
- Test maps with colorblind simulators
- Use text labels to supplement color

#### Screen Reader Compatibility

For web maps:
- Include alt text for static maps
- Provide data table alternatives
- Use semantic HTML
- Include ARIA labels

#### Contrast and Readability

**WCAG Guidelines:**
- AA: 4.5:1 contrast ratio (minimum)
- AAA: 7:1 contrast ratio (enhanced)

**Text on Maps:**
- Use white text on dark backgrounds
- Use dark text on light backgrounds
- Add text shadows or halos for complex backgrounds
- Minimum font size: 12pt for body text, 14pt for AA compliance

### Mobile-Friendly Maps

#### Responsive Design

**Interactive Maps:**
- HTML maps automatically responsive
- Set `width: 100%` in iframe
- Test on various screen sizes

**Static Maps:**
- Generate multiple sizes for different devices
- Use SVG for infinite scaling
- Set appropriate figsize for mobile (6-8 inches wide)

#### Touch Interactions

Folium maps support:
- Pinch to zoom
- Tap to open popup
- Swipe to pan
- Double-tap to zoom in

#### Performance Optimization

**For Mobile:**
- Simplify geometries (reduce vertices)
- Limit number of features (<500 for smooth performance)
- Use tile-based basemaps (not satellite imagery)
- Minimize popup content
- Compress images

#### Mobile Map Sizes

**Recommended Dimensions:**
- Phone portrait: 375 x 667px (iPhone)
- Phone landscape: 667 x 375px
- Tablet portrait: 768 x 1024px (iPad)
- Tablet landscape: 1024 x 768px

**Figsize for Static Maps:**
```json
{
  "figsize": [6, 8]  // Good for mobile portrait
}
```

---

## Integration

### Exporting for Web Applications

#### HTML Embedding

**Full Page:**
```html
<!DOCTYPE html>
<html>
<head>
  <title>My Map Application</title>
</head>
<body>
  <!-- Include map HTML directly -->
  <!-- OR use iframe -->
  <iframe src="map.html" width="100%" height="600px"></iframe>
</body>
</html>
```

**React Component:**
```javascript
function MapComponent() {
  return (
    <div className="map-container">
      <iframe
        src="/maps/my_map.html"
        title="Interactive Map"
        width="100%"
        height="600px"
        frameBorder="0"
      />
    </div>
  );
}
```

**Vue Component:**
```vue
<template>
  <div class="map-container">
    <iframe
      :src="mapUrl"
      title="Interactive Map"
      width="100%"
      height="600px"
      frameborder="0"
    />
  </div>
</template>

<script>
export default {
  data() {
    return {
      mapUrl: '/maps/my_map.html'
    }
  }
}
</script>
```

#### Static Image Export

For web performance, use static images where interactivity isn't needed:

```html
<img src="/maps/map.png" alt="San Francisco Map" width="800" height="600">
```

**Responsive Image:**
```html
<img
  src="/maps/map.png"
  alt="San Francisco Map"
  style="max-width: 100%; height: auto;"
  srcset="/maps/map.png 1x, /maps/map@2x.png 2x"
>
```

### Embedding in Reports

#### PDF Reports

**Use static_map with PDF output:**
```json
{
  "tool": "static_map",
  "arguments": {
    "features": {...},
    "output_path": "/reports/map.pdf",
    "figsize": [8.5, 6],
    "title": "Study Area Map"
  }
}
```

Then include in LaTeX, Word, or other document processors.

#### Microsoft Word

1. Generate PNG or PDF static map
2. Insert → Picture
3. Adjust size and position
4. Add caption

**Best Format:** PNG at 300 DPI or vector PDF

#### Google Docs

1. Generate PNG static map
2. Insert → Image → Upload from computer
3. Resize as needed

**Note:** Google Docs doesn't support PDF images, use PNG.

#### LaTeX Documents

```latex
\begin{figure}[h]
  \centering
  \includegraphics[width=0.8\textwidth]{map.pdf}
  \caption{Study area showing sampling locations.}
  \label{fig:study_area}
\end{figure}
```

**Best Format:** PDF or SVG for vector quality

#### Markdown Documents

```markdown
![Study Area Map](map.png)

*Figure 1: Study area with key locations marked.*
```

### Combining with Dashboards

#### Streamlit Integration

```python
import streamlit as st

st.title("Geospatial Dashboard")

# Static map
st.image("/path/to/static_map.png", caption="Study Area")

# Interactive map
with open("/path/to/web_map.html") as f:
    html_content = f.read()
st.components.v1.html(html_content, height=600)
```

#### Plotly Dash Integration

```python
from dash import Dash, html, dcc

app = Dash(__name__)

app.layout = html.Div([
    html.H1("Geospatial Dashboard"),

    # Static map
    html.Img(src="/assets/static_map.png"),

    # Interactive map (iframe)
    html.Iframe(
        src="/assets/web_map.html",
        style={"width": "100%", "height": "600px"}
    )
])
```

#### Tableau Integration

1. Generate static map images
2. Use Tableau's "Background Images" feature
3. Map coordinates to Tableau data points
4. Overlay data visualizations

#### Power BI Integration

1. Generate web map HTML
2. Use Power BI "Web Viewer" visual
3. Point to hosted HTML file
4. Add filters and interactivity

---

## Common Scenarios

### Scenario 1: Real Estate Market Analysis

**Goal:** Visualize property prices by neighborhood.

**Steps:**
1. Geocode property addresses
2. Perform spatial join with neighborhood boundaries
3. Aggregate average price by neighborhood
4. Create choropleth map showing price distribution

**Example:**
```json
{
  "tool": "choropleth_map",
  "arguments": {
    "features": {
      "type": "FeatureCollection",
      "features": [...]  // Neighborhood polygons with avg_price property
    },
    "value_field": "avg_price",
    "title": "Average Home Prices by Neighborhood",
    "legend_name": "Price ($)",
    "color_scheme": "YlOrRd",
    "basemap": "CartoDB positron"
  }
}
```

### Scenario 2: Customer Service Coverage

**Goal:** Show service coverage areas for field technicians.

**Steps:**
1. Get technician home locations
2. Calculate 30-minute driving isochrones
3. Create web map with overlapping coverage areas
4. Add popups showing technician info

**Example:**
```json
{
  "tool": "web_map",
  "arguments": {
    "features": {
      "type": "FeatureCollection",
      "features": [...]  // Isochrone polygons for each technician
    },
    "title": "Field Technician Service Areas",
    "layer_name": "30-Minute Coverage",
    "popup_fields": ["technician_name", "phone", "specialties"],
    "style": {
      "fillColor": "#51cf66",
      "fillOpacity": 0.3,
      "weight": 2,
      "color": "#2b8a3e"
    }
  }
}
```

### Scenario 3: Environmental Impact Study

**Goal:** Create print-quality maps for environmental impact report.

**Steps:**
1. Load study area boundary
2. Overlay with protected areas
3. Create static map with legend
4. Export as PDF for report inclusion

**Example:**
```json
{
  "tool": "static_map",
  "arguments": {
    "features": {
      "type": "FeatureCollection",
      "features": [...]  // Study area and protected areas
    },
    "output_path": "/reports/environmental_study.pdf",
    "title": "Proposed Development Area",
    "figsize": [8.5, 11],
    "style": {
      "fill_color": "#ffd43b",
      "edge_color": "#f08c00",
      "alpha": 0.4,
      "linewidth": 2
    },
    "basemap": true
  }
}
```

### Scenario 4: Election Results Dashboard

**Goal:** Interactive map showing voter turnout and results by precinct.

**Steps:**
1. Load precinct boundaries with election data
2. Create choropleth showing turnout percentage
3. Add popups with detailed results
4. Embed in web dashboard

**Example:**
```json
{
  "tool": "choropleth_map",
  "arguments": {
    "features": {
      "type": "FeatureCollection",
      "features": [...]  // Precincts with turnout_percent, votes, etc.
    },
    "value_field": "turnout_percent",
    "output_path": "/dashboard/election_turnout.html",
    "title": "2024 Election Voter Turnout",
    "legend_name": "Turnout (%)",
    "color_scheme": "YlOrRd",
    "bins": 6
  }
}
```

Then embed in dashboard:
```html
<iframe src="/dashboard/election_turnout.html" width="100%" height="700px"></iframe>
```

### Scenario 5: Delivery Route Planning

**Goal:** Visualize delivery routes with stops and estimated times.

**Steps:**
1. Calculate routes between stops
2. Create static map showing all routes
3. Style routes by priority or time
4. Add markers for delivery locations

**Example:**
```json
{
  "tool": "static_map",
  "arguments": {
    "features": {
      "type": "FeatureCollection",
      "features": [
        {
          "type": "Feature",
          "geometry": {
            "type": "LineString",
            "coordinates": [...]  // Route 1
          },
          "properties": {"route": 1, "driver": "Driver A"}
        },
        {
          "type": "Feature",
          "geometry": {
            "type": "LineString",
            "coordinates": [...]  // Route 2
          },
          "properties": {"route": 2, "driver": "Driver B"}
        }
      ]
    },
    "output_path": "/logistics/routes.png",
    "title": "Delivery Routes - Morning Shift",
    "figsize": [12, 9],
    "style": {
      "edge_color": "#228be6",
      "linewidth": 2.5,
      "alpha": 0.8
    }
  }
}
```

### Scenario 6: Social Media Check-ins Heatmap

**Goal:** Show where customers are checking in on social media.

**Steps:**
1. Geocode check-in locations
2. Buffer each point to create density
3. Create web map with clustered markers
4. Use semi-transparent style for overlap visibility

**Example:**
```json
{
  "tool": "web_map",
  "arguments": {
    "features": {
      "type": "FeatureCollection",
      "features": [...]  // Point features for each check-in
    },
    "output_path": "/analytics/checkins.html",
    "title": "Customer Check-Ins (Last 30 Days)",
    "layer_name": "Check-Ins",
    "popup_fields": ["location_name", "check_in_count", "date"],
    "basemap": "CartoDB dark_matter",
    "zoom": 11
  }
}
```

---

## Best Practices Summary

### Static Maps

1. Use appropriate figure size for intended output
2. Choose PDF/SVG for print, PNG for digital
3. Keep styling simple and clear
4. Include descriptive titles
5. Use basemaps sparingly (can clutter small maps)

### Web Maps

1. Select basemap appropriate to your data theme
2. Limit popup fields to essential information
3. Use descriptive layer names
4. Test on mobile devices
5. Consider file size for large feature sets

### Choropleth Maps

1. Always normalize data (rates, not counts)
2. Use 5-7 color bins for optimal clarity
3. Choose appropriate color schemes (sequential vs. diverging)
4. Include clear legend titles with units
5. Consider colorblind accessibility

### General Design

1. Maintain consistent style across related maps
2. Ensure sufficient color contrast
3. Use visual hierarchy (primary, secondary, background)
4. Test maps at intended display size
5. Include necessary context (title, legend, scale)

---

## Troubleshooting

### "Folium not available"

**Solution:**
```bash
pip install folium
```

### "Matplotlib not available"

**Solution:**
```bash
pip install matplotlib
```

### "GeoPandas required"

**Solution:**
```bash
pip install geopandas
```

### "contextily not available for basemap"

For static maps with basemaps:
```bash
pip install contextily
```

### Empty or Blank Map

**Possible Causes:**
- Features outside expected bounds
- Incorrect CRS (coordinate reference system)
- Empty FeatureCollection

**Solution:**
- Check feature coordinates are valid
- Ensure CRS is EPSG:4326 (WGS84)
- Verify FeatureCollection has features array

### Map Not Centered Correctly

**Solution:**
Specify explicit center:
```json
{
  "center": [37.7749, -122.4194],  // [lat, lon]
  "zoom": 12
}
```

### Colors Not Showing as Expected

**Static Maps:**
- Check color format (hex, RGB, or named)
- Verify alpha value (0-1 range)

**Web/Choropleth Maps:**
- Verify value_field exists in properties
- Check for null/missing values
- Ensure color scheme name is correct

### File Too Large

**For Web Maps:**
- Simplify geometries (reduce vertices)
- Limit number of features
- Remove unnecessary properties

**For Static Maps:**
- Reduce figure size
- Lower DPI (if modifying source)
- Use vector formats (PDF/SVG)

---

## Additional Resources

- [Folium Documentation](https://python-visualization.github.io/folium/)
- [Matplotlib Documentation](https://matplotlib.org/)
- [ColorBrewer 2.0](https://colorbrewer2.org/) - Color schemes for maps
- [Leaflet Documentation](https://leafletjs.com/) - Underlying web map library
- [GeoJSON Specification](https://geojson.org/)
- [Map Design Principles](https://www.axismaps.com/guide/general/map-design/)

---

*Last Updated: 2025-12-04*
