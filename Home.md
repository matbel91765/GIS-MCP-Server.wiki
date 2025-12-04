# GIS MCP Server

Welcome to the GIS MCP Server wiki! This documentation provides comprehensive guidance for using the server to enable AI agents with powerful geospatial capabilities.

## Overview

GIS MCP Server is a [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server that provides geospatial tools for AI agents like Claude, GPT, and other Large Language Models. It bridges the gap between AI and Geographic Information Systems (GIS), enabling natural language interactions with spatial data, geocoding services, routing engines, and geospatial file formats.

The server exposes 50+ specialized tools across nine categories, allowing AI agents to perform complex geospatial operations through simple function calls.

## Key Features

### Geocoding Services
- **Basic Geocoding**: Convert addresses to coordinates and reverse geocode locations
- **Batch Processing**: Geocode up to 10 addresses simultaneously (PRO: unlimited batch)
- **Advanced Search (PRO)**: POI search, structured geocoding, autocomplete
- **Demographics (PRO)**: Population, income, and census data enrichment
- **Multiple Providers**: Support for Nominatim/OpenStreetMap and Pelias geocoding engines

### Elevation Data
- **Point Elevation**: Get altitude/elevation data for any geographic point
- **Elevation Profiles**: Calculate elevation changes along paths and routes
- **Terrain Analysis**: Compute elevation statistics including min, max, gain, and loss
- **Multi-source Support**: Open-Elevation, USGS, and custom DEM sources

### Routing and Navigation
- **Route Calculation**: Compute optimal routes between points using OSRM (Open Source Routing Machine)
- **Multi-modal Routing**: Support for driving, walking, and cycling profiles
- **Multi-stop Routes (PRO)**: Optimize routes with multiple waypoints and destinations
- **Route Optimization (PRO)**: Traveling salesman problem (TSP) solving
- **Isochrones**: Generate areas reachable within specified time limits
- **Saved Routes (PRO)**: Save and manage favorite routes
- **Detailed Instructions**: Get turn-by-turn directions with distance and duration

### Spatial Analysis (Geometry Operations)
- **Distance Calculations**: Measure distances between points with multiple units
- **Buffer Operations**: Create buffer zones around points, lines, and polygons
- **Spatial Queries**: Intersection, union, contains, within, and other spatial predicates
- **CRS Transformations**: Convert geometries between coordinate reference systems
- **Area & Length**: Calculate polygon areas and line lengths

### Vector Analysis
- **Spatial Joins**: Combine features based on spatial relationships
- **Clip Operations**: Clip features to boundary polygons
- **Dissolve**: Merge adjacent or overlapping features
- **Overlay Analysis**: Intersection, union, difference, and symmetric difference
- **Merge Operations**: Combine multiple feature layers
- **Attribute Queries**: Filter and select features by attributes

### Raster Analysis (PRO)
- **NDVI Calculation**: Normalized Difference Vegetation Index for vegetation analysis
- **Hillshade**: Generate 3D terrain visualization from elevation data
- **Slope Analysis**: Calculate terrain slope and aspect
- **Zonal Statistics**: Summarize raster values within polygon zones
- **Raster Algebra**: Perform mathematical operations on raster bands
- **Resampling**: Change raster resolution and reproject

### Visualization (PRO)
- **Static Maps**: Generate high-quality map images with custom styling
- **Web Maps**: Create interactive web maps with layers and popups
- **Choropleth Maps**: Thematic maps showing statistical data by region
- **Heatmaps**: Density visualization for point data
- **Custom Styling**: Full control over colors, symbols, and labels

### Spatial Statistics (PRO)
- **Moran's I**: Global spatial autocorrelation analysis
- **Local Moran's I (LISA)**: Local indicators of spatial association
- **Getis-Ord Gi***: Hot spot and cold spot analysis
- **Spatial Regression**: Geographically weighted regression (GWR)
- **Cluster Detection**: Identify spatial clusters and outliers

### File Operations
- **Multi-format Support**: Read and write Shapefiles, GeoJSON, GeoPackage, KML, GML
- **Feature Management**: Load, analyze, and save geospatial features
- **Data Interoperability**: Seamless conversion between different GIS file formats
- **Cloud Storage (PRO)**: Direct integration with S3, Google Cloud Storage, Azure Blob

## Quick Start

### Installation

Install the server directly from PyPI:

```bash
pip install gis-mcp-server
```

For development or the latest features, install from source:

```bash
git clone https://github.com/matbel91765/gis-mcp-server.git
cd gis-mcp-server
pip install -e .
```

### Basic Configuration

Add to your Claude Desktop configuration file (`claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "gis": {
      "command": "uvx",
      "args": ["gis-mcp-server"]
    }
  }
}
```

For more details, see [[Installation]] and [[Configuration]].

## GIS-MCP Cloud PRO Features

Upgrade to **GIS-MCP Cloud PRO** for enterprise-grade geospatial capabilities and advanced analytical tools:

### Advanced Geospatial Tools
- **Batch Geocoding**: Process unlimited addresses with automatic rate limiting and retry logic
- **POI Search**: Search millions of points of interest with advanced filtering
- **Demographics & Enrichment**: Access population, income, housing, and census data
- **Multi-stop Routing**: Optimize complex routes with unlimited waypoints
- **Raster Analysis**: Full suite of raster processing tools (NDVI, hillshade, slope, zonal stats)
- **Visualization**: Generate professional static maps, interactive web maps, and choropleth visualizations
- **Spatial Statistics**: Advanced analytics including Moran's I, LISA, and Getis-Ord hot spot analysis

### Cloud-Native Features
- **Favorites Management**: Save and organize frequently used locations, routes, and analyses
- **Saved Routes**: Store and retrieve optimized routes for repeated use
- **Cloud Storage Integration**: Direct access to geospatial data on S3, GCS, and Azure
- **Collaborative Workspaces**: Share data and analyses across teams

### Developer Tools
- **Usage Analytics Dashboard**: Monitor API usage, track performance, and analyze patterns
- **Webhook Integrations**: Real-time notifications for geocoding jobs, route calculations, and analysis completion
- **Custom Callbacks**: Integrate GIS operations into existing workflows
- **Extended Rate Limits**: Higher throughput for production applications

### Enterprise Support
- **Priority Support**: Dedicated support channel with faster response times
- **SLA Guarantees**: 99.9% uptime for mission-critical applications
- **Custom Deployment**: On-premises or private cloud deployment options
- **Training & Onboarding**: Professional services for team training

**Ready to upgrade?** Visit [[PRO-Features]] for detailed pricing and feature comparison, or contact us for enterprise solutions.

## Documentation

### Getting Started
- [[Installation]] - Step-by-step installation guide for all platforms
- [[Getting-Started]] - Quick start tutorial with example usage
- [[Configuration]] - Environment variables and configuration options

### Tool Reference
- [[Geocoding-Tools]] - geocode, reverse_geocode, batch_geocode, POI search (PRO), demographics (PRO)
- [[Elevation-Tools]] - get_elevation, get_elevation_profile
- [[Routing-Tools]] - route, isochrone, multi-stop routing (PRO), route optimization (PRO)
- [[Geometry-Tools]] - distance, buffer, spatial_query, transform_crs, area, length
- [[Vector-Tools]] - spatial joins, clip, dissolve, overlay, merge
- [[Raster-Tools]] - NDVI, hillshade, slope, zonal statistics, raster algebra (PRO)
- [[Visualization-Tools]] - static maps, web maps, choropleth, heatmaps (PRO)
- [[Statistics-Tools]] - Moran's I, LISA, Getis-Ord Gi*, spatial regression (PRO)
- [[File-Tools]] - read_file, write_file, cloud storage integration (PRO)

### Advanced Topics
- [[API-Reference]] - Complete API documentation
- [[Examples]] - Real-world usage examples and recipes
- [[Rate-Limits]] - Service rate limits and best practices
- [[Self-Hosting]] - Host your own geocoding and routing services
- [[Troubleshooting]] - Common issues and solutions

### Development
- [[Contributing]] - How to contribute to the project
- [[Development-Setup]] - Setting up development environment
- [[Testing]] - Running and writing tests
- [[Architecture]] - Server architecture and design

## Available Tools

The following table lists all 50+ tools organized by category. Tools marked with **[PRO]** require a GIS-MCP Cloud PRO subscription.

| Category | Tool | Description |
|----------|------|-------------|
| **Geocoding** | `geocode` | Convert address to coordinates |
| | `reverse_geocode` | Convert coordinates to address |
| | `batch_geocode` | Geocode up to 10 addresses simultaneously |
| | `batch_geocode_unlimited` **[PRO]** | Geocode unlimited addresses with retry logic |
| | `poi_search` **[PRO]** | Search points of interest by category and location |
| | `structured_geocode` **[PRO]** | Geocode using structured address components |
| | `autocomplete` **[PRO]** | Address autocomplete suggestions |
| | `get_demographics` **[PRO]** | Retrieve population and census data for location |
| **Elevation** | `get_elevation` | Get altitude for a single point |
| | `get_elevation_profile` | Get elevation along a path or route |
| | `get_elevation_batch` | Get elevation for multiple points |
| | `terrain_analysis` | Calculate slope, aspect, and terrain metrics |
| **Routing** | `route` | Calculate optimal route between two points |
| | `isochrone` | Generate time-based reachable areas |
| | `route_matrix` | Calculate distances/times between multiple points |
| | `multi_stop_route` **[PRO]** | Optimize routes with multiple waypoints |
| | `tsp_optimize` **[PRO]** | Solve traveling salesman problem |
| | `save_route` **[PRO]** | Save route to favorites |
| | `list_routes` **[PRO]** | List saved routes |
| | `get_route` **[PRO]** | Retrieve saved route by ID |
| | `delete_route` **[PRO]** | Delete saved route |
| **Geometry** | `distance` | Calculate distance between two points |
| | `buffer` | Create buffer zone around geometry |
| | `area` | Calculate area of polygon |
| | `length` | Calculate length of line |
| | `centroid` | Find center point of geometry |
| | `envelope` | Get bounding box of geometry |
| | `convex_hull` | Calculate convex hull |
| | `simplify` | Simplify geometry (reduce vertices) |
| | `transform_crs` | Transform coordinate reference system |
| | `spatial_query` | Perform spatial operations (contains, intersects, etc.) |
| **Vector Analysis** | `spatial_join` | Join features based on spatial relationship |
| | `clip` | Clip features to boundary polygon |
| | `dissolve` | Merge adjacent/overlapping features |
| | `overlay_intersection` | Intersection of two feature layers |
| | `overlay_union` | Union of two feature layers |
| | `overlay_difference` | Difference between two layers |
| | `overlay_symmetric_diff` | Symmetric difference of layers |
| | `merge_layers` | Combine multiple feature layers |
| | `select_by_attribute` | Filter features by attribute query |
| | `select_by_location` | Select features by spatial relationship |
| **Raster Analysis** | `calculate_ndvi` **[PRO]** | Calculate vegetation index from imagery |
| | `hillshade` **[PRO]** | Generate hillshade from elevation data |
| | `slope` **[PRO]** | Calculate slope from elevation |
| | `aspect` **[PRO]** | Calculate aspect (direction) from elevation |
| | `zonal_statistics` **[PRO]** | Summarize raster values by zones |
| | `raster_calculator` **[PRO]** | Perform raster algebra operations |
| | `resample` **[PRO]** | Change raster resolution |
| | `reproject_raster` **[PRO]** | Reproject raster to new CRS |
| **Visualization** | `create_static_map` **[PRO]** | Generate static map image |
| | `create_web_map` **[PRO]** | Create interactive web map |
| | `create_choropleth` **[PRO]** | Create thematic choropleth map |
| | `create_heatmap` **[PRO]** | Generate density heatmap |
| | `style_layer` **[PRO]** | Apply custom styling to layer |
| **Statistics** | `morans_i` **[PRO]** | Global spatial autocorrelation |
| | `local_morans_i` **[PRO]** | Local indicators of spatial association (LISA) |
| | `getis_ord_gi` **[PRO]** | Hot spot analysis (Gi* statistic) |
| | `gwr` **[PRO]** | Geographically weighted regression |
| | `cluster_detection` **[PRO]** | Identify spatial clusters |
| **Files** | `read_file` | Read geospatial file (Shapefile, GeoJSON, GeoPackage) |
| | `write_file` | Write geospatial file |
| | `convert_format` | Convert between file formats |
| | `list_layers` | List layers in multi-layer file |
| | `get_file_info` | Get metadata and properties |
| | `read_cloud_file` **[PRO]** | Read from S3/GCS/Azure |
| | `write_cloud_file` **[PRO]** | Write to cloud storage |

For detailed documentation on each tool, including parameters, examples, and best practices, visit the respective tool reference pages linked in the [[Documentation]] section above.

## Links

### Project Resources
- **PyPI Package**: [https://pypi.org/project/gis-mcp-server/](https://pypi.org/project/gis-mcp-server/)
- **GitHub Repository**: [https://github.com/matbel91765/gis-mcp-server](https://github.com/matbel91765/gis-mcp-server)
- **Issue Tracker**: [https://github.com/matbel91765/gis-mcp-server/issues](https://github.com/matbel91765/gis-mcp-server/issues)
- **Model Context Protocol**: [https://modelcontextprotocol.io](https://modelcontextprotocol.io)

### External Services
- **Nominatim (Geocoding)**: [https://nominatim.org](https://nominatim.org)
- **OSRM (Routing)**: [http://project-osrm.org](http://project-osrm.org)
- **Pelias (Geocoding)**: [https://pelias.io](https://pelias.io)
- **Open-Elevation**: [https://open-elevation.com](https://open-elevation.com)

## Use Cases

### Urban Planning
- Geocode addresses for spatial analysis
- Calculate service area coverage using isochrones
- Analyze elevation profiles for infrastructure planning
- Buffer zones around facilities and points of interest

### Real Estate
- Reverse geocode property locations
- Calculate distances to amenities and services
- Generate drive-time polygons for market analysis
- Read and analyze property boundary shapefiles

### Environmental Analysis
- Calculate elevation changes for watershed analysis
- Create buffer zones around protected areas
- Perform spatial queries on environmental datasets
- Transform data between different coordinate systems

### Logistics and Transportation
- Calculate optimal routes for delivery planning
- Generate isochrones for service area definition
- Batch geocode customer addresses
- Analyze route elevation profiles for fuel estimation

## Requirements

- **Python**: 3.11 or higher
- **Operating Systems**: Windows, macOS, Linux
- **Internet Connection**: Required for geocoding, routing, and elevation services (unless self-hosted)

## License

GIS MCP Server is released under the [MIT License](https://opensource.org/licenses/MIT).

## Support

- **Issues**: Report bugs and request features on [GitHub Issues](https://github.com/matbel91765/gis-mcp-server/issues)
- **Discussions**: Join community discussions on GitHub
- **Documentation**: Browse the wiki for detailed guides and examples

## Version

Current version: **1.1.0**

---

*Last updated: December 4, 2025*
