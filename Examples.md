# GIS MCP Server - Practical Examples

This guide provides real-world examples demonstrating how to use the GIS MCP Server for common geospatial tasks.

---

## Example 1: Find Nearby Points of Interest

**Scenario:** You want to find all restaurants within 1km of your office location.

### Step 1: Geocode the Office Location

**Request:**
```json
{
  "tool": "geocode",
  "arguments": {
    "address": "350 5th Ave, New York, NY 10118"
  }
}
```

**Response:**
```json
{
  "latitude": 40.748817,
  "longitude": -73.985428,
  "formatted_address": "350 5th Ave, New York, NY 10118, USA",
  "provider": "nominatim"
}
```

### Step 2: Create a 1km Buffer Zone

**Request:**
```json
{
  "tool": "buffer",
  "arguments": {
    "geometry": {
      "type": "Point",
      "coordinates": [-73.985428, 40.748817]
    },
    "distance": 1000,
    "unit": "meters"
  }
}
```

**Response:**
```json
{
  "type": "Polygon",
  "coordinates": [
    [
      [-73.998468, 40.748817],
      [-73.997234, 40.743512],
      [-73.993876, 40.738567],
      // ... more coordinates forming a circle
      [-73.998468, 40.748817]
    ]
  ]
}
```

### Step 3: Use with External POI Data

Once you have the buffer polygon, you can:
- Query a restaurant database to find points within this polygon
- Use the `spatial_query` tool with your POI dataset
- Filter results by checking if each restaurant point is within the buffer using `within` predicate

**Use Case Applications:**
- Real estate: Find properties near schools or parks
- Retail: Analyze competitor locations
- Urban planning: Assess accessibility to services

---

## Example 2: Calculate Delivery Routes

**Scenario:** A delivery service needs to calculate the optimal route from a warehouse to three customer locations.

### Step 1: Batch Geocode All Addresses

**Request:**
```json
{
  "tool": "batch_geocode",
  "arguments": {
    "addresses": [
      "123 Main St, Boston, MA",
      "456 Oak Ave, Boston, MA",
      "789 Pine Rd, Boston, MA",
      "321 Elm St, Boston, MA"
    ]
  }
}
```

**Response:**
```json
{
  "results": [
    {
      "address": "123 Main St, Boston, MA",
      "latitude": 42.3601,
      "longitude": -71.0589,
      "formatted_address": "123 Main St, Boston, MA 02129, USA"
    },
    {
      "address": "456 Oak Ave, Boston, MA",
      "latitude": 42.3550,
      "longitude": -71.0656,
      "formatted_address": "456 Oak Ave, Boston, MA 02114, USA"
    },
    {
      "address": "789 Pine Rd, Boston, MA",
      "latitude": 42.3520,
      "longitude": -71.0445,
      "formatted_address": "789 Pine Rd, Boston, MA 02127, USA"
    },
    {
      "address": "321 Elm St, Boston, MA",
      "latitude": 42.3645,
      "longitude": -71.0532,
      "formatted_address": "321 Elm St, Boston, MA 02113, USA"
    }
  ]
}
```

### Step 2: Calculate Route from Warehouse to First Stop

**Request:**
```json
{
  "tool": "route",
  "arguments": {
    "start": [-71.0589, 42.3601],
    "end": [-71.0656, 42.3550],
    "profile": "driving"
  }
}
```

**Response:**
```json
{
  "distance": 1247.5,
  "duration": 285.2,
  "geometry": {
    "type": "LineString",
    "coordinates": [
      [-71.0589, 42.3601],
      [-71.0598, 42.3595],
      [-71.0612, 42.3585],
      // ... route coordinates
      [-71.0656, 42.3550]
    ]
  },
  "instructions": [
    "Head west on Main St",
    "Turn left onto Washington St",
    // ... turn-by-turn directions
    "Arrive at destination"
  ]
}
```

### Step 3: Calculate Remaining Routes and Sum Totals

Continue calculating routes between consecutive stops:
- Stop 1 to Stop 2
- Stop 2 to Stop 3
- Stop 3 back to Warehouse

**Total Calculation:**
```
Total Distance: 1247.5 + 875.3 + 1523.8 + 2105.4 = 5752 meters (5.75 km)
Total Duration: 285.2 + 198.5 + 342.1 + 475.8 = 1301.6 seconds (21.7 minutes)
```

**Use Case Applications:**
- Logistics planning and optimization
- Delivery time estimation
- Fuel cost calculation
- Driver schedule management

---

## Example 3: Elevation Analysis for Hiking Trail

**Scenario:** Analyze the elevation profile of a hiking trail to determine difficulty and total elevation gain.

### Step 1: Define Trail Coordinates

A trail from Mount Washington trailhead:

**Request:**
```json
{
  "tool": "elevation",
  "arguments": {
    "locations": [
      [-71.3032, 44.2706],
      [-71.3025, 44.2715],
      [-71.3015, 44.2728],
      [-71.3008, 44.2742],
      [-71.2998, 44.2755],
      [-71.2988, 44.2768],
      [-71.2980, 44.2780],
      [-71.2972, 44.2795]
    ]
  }
}
```

**Response:**
```json
{
  "elevations": [
    {
      "latitude": 44.2706,
      "longitude": -71.3032,
      "elevation": 582.3
    },
    {
      "latitude": 44.2715,
      "longitude": -71.3025,
      "elevation": 612.8
    },
    {
      "latitude": 44.2728,
      "longitude": -71.3015,
      "elevation": 658.4
    },
    {
      "latitude": 44.2742,
      "longitude": -71.3008,
      "elevation": 695.2
    },
    {
      "latitude": 44.2755,
      "longitude": -71.2998,
      "elevation": 742.6
    },
    {
      "latitude": 44.2768,
      "longitude": -71.2988,
      "elevation": 788.1
    },
    {
      "latitude": 44.2780,
      "longitude": -71.2980,
      "elevation": 825.7
    },
    {
      "latitude": 44.2795,
      "longitude": -71.2972,
      "elevation": 875.3
    }
  ]
}
```

### Step 2: Analyze Elevation Profile

**Elevation Gain Calculation:**
```
Point 1 to 2: +30.5m
Point 2 to 3: +45.6m
Point 3 to 4: +36.8m
Point 4 to 5: +47.4m
Point 5 to 6: +45.5m
Point 6 to 7: +37.6m
Point 7 to 8: +49.6m

Total Elevation Gain: 293.0 meters
```

**Trail Statistics:**
- Starting Elevation: 582.3m
- Ending Elevation: 875.3m
- Net Elevation Gain: 293.0m
- Average Grade: ~8.5% (moderate to difficult)

**Use Case Applications:**
- Hiking trail difficulty assessment
- Mountain biking route planning
- Running race course analysis
- Infrastructure planning (roads, pipelines)
- Flood risk assessment

---

## Example 4: Convert Shapefile to GeoJSON

**Scenario:** Convert a shapefile containing city boundaries to GeoJSON format for web mapping.

### Step 1: Read the Shapefile

**Request:**
```json
{
  "tool": "read_file",
  "arguments": {
    "file_path": "/data/shapefiles/city_boundaries.shp"
  }
}
```

**Response:**
```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "properties": {
        "city_name": "Boston",
        "population": 692600,
        "area_sqkm": 232.1
      },
      "geometry": {
        "type": "Polygon",
        "coordinates": [
          [
            [-71.1912, 42.2279],
            [-71.1895, 42.3968],
            [-70.9286, 42.3968],
            [-70.9269, 42.2279],
            [-71.1912, 42.2279]
          ]
        ]
      }
    }
  ],
  "crs": {
    "type": "name",
    "properties": {
      "name": "EPSG:26986"
    }
  }
}
```

### Step 2: Transform CRS (if needed)

The shapefile is in Massachusetts State Plane (EPSG:26986). Convert to WGS84 (EPSG:4326) for web use:

**Request:**
```json
{
  "tool": "transform_crs",
  "arguments": {
    "geometry": {
      "type": "Polygon",
      "coordinates": [
        [
          [239821.45, 899453.67],
          [240125.89, 918234.12],
          [267543.23, 918156.78],
          [267289.34, 899375.45],
          [239821.45, 899453.67]
        ]
      ]
    },
    "source_crs": "EPSG:26986",
    "target_crs": "EPSG:4326"
  }
}
```

**Response:**
```json
{
  "type": "Polygon",
  "coordinates": [
    [
      [-71.1912, 42.2279],
      [-71.1895, 42.3968],
      [-70.9286, 42.3968],
      [-70.9269, 42.2279],
      [-71.1912, 42.2279]
    ]
  ]
}
```

### Step 3: Write to GeoJSON

**Request:**
```json
{
  "tool": "write_file",
  "arguments": {
    "file_path": "/output/city_boundaries.geojson",
    "data": {
      "type": "FeatureCollection",
      "features": [
        {
          "type": "Feature",
          "properties": {
            "city_name": "Boston",
            "population": 692600,
            "area_sqkm": 232.1
          },
          "geometry": {
            "type": "Polygon",
            "coordinates": [
              [
                [-71.1912, 42.2279],
                [-71.1895, 42.3968],
                [-70.9286, 42.3968],
                [-70.9269, 42.2279],
                [-71.1912, 42.2279]
              ]
            ]
          }
        }
      ]
    },
    "driver": "GeoJSON"
  }
}
```

**Response:**
```json
{
  "success": true,
  "message": "File written successfully to /output/city_boundaries.geojson"
}
```

**Use Case Applications:**
- Data format conversion for web mapping
- Preparing GIS data for JavaScript libraries (Leaflet, Mapbox)
- Data sharing and interoperability
- Archive legacy spatial data in modern formats

---

## Example 5: Service Area Analysis (Isochrone)

**Scenario:** A real estate agent wants to show all areas within a 15-minute drive from a new development.

### Calculate 15-Minute Driving Isochrone

**Request:**
```json
{
  "tool": "isochrone",
  "arguments": {
    "location": [-122.4194, 37.7749],
    "time": 900,
    "profile": "driving"
  }
}
```

**Response:**
```json
{
  "type": "Polygon",
  "coordinates": [
    [
      [-122.4194, 37.7749],
      [-122.4350, 37.7850],
      [-122.4520, 37.7820],
      [-122.4680, 37.7750],
      [-122.4720, 37.7620],
      [-122.4650, 37.7480],
      [-122.4520, 37.7380],
      [-122.4350, 37.7350],
      [-122.4180, 37.7400],
      [-122.4050, 37.7520],
      [-122.4020, 37.7650],
      [-122.4194, 37.7749]
    ]
  ],
  "time_seconds": 900,
  "profile": "driving"
}
```

### Visualization and Analysis

The returned polygon represents all areas reachable within 15 minutes by car. You can:

1. **Overlay on a map** to visualize the service area
2. **Calculate area** using geometric operations
3. **Find properties** within this polygon using spatial queries
4. **Compare** multiple time intervals (5, 10, 15 minutes)

**Use Case Applications:**

**Real Estate:**
- Show commute times from a property
- Market accessibility analysis
- "15-minute city" neighborhood planning

**Logistics:**
- Delivery service coverage areas
- Emergency response zones
- Service territory planning

**Retail:**
- Customer catchment analysis
- Store location optimization
- Competitive market analysis

**Healthcare:**
- Hospital service areas
- Ambulance response zones
- Healthcare accessibility studies

### Multi-Interval Analysis

Create multiple isochrones for 5, 10, and 15 minutes:

**5-Minute Isochrone:**
```json
{
  "tool": "isochrone",
  "arguments": {
    "location": [-122.4194, 37.7749],
    "time": 300,
    "profile": "driving"
  }
}
```

**10-Minute Isochrone:**
```json
{
  "tool": "isochrone",
  "arguments": {
    "location": [-122.4194, 37.7749],
    "time": 600,
    "profile": "driving"
  }
}
```

This creates concentric zones showing travel time gradients, useful for visualizing accessibility patterns.

---

## Example 6: Spatial Analysis - Find Overlapping Areas

**Scenario:** An urban planner needs to find where a proposed park (polygon) overlaps with existing flood zones.

### Step 1: Define the Two Geometries

**Proposed Park Boundary:**
```json
{
  "type": "Polygon",
  "coordinates": [
    [
      [-71.0589, 42.3601],
      [-71.0589, 42.3650],
      [-71.0520, 42.3650],
      [-71.0520, 42.3601],
      [-71.0589, 42.3601]
    ]
  ]
}
```

**Flood Zone Boundary:**
```json
{
  "type": "Polygon",
  "coordinates": [
    [
      [-71.0600, 42.3590],
      [-71.0600, 42.3630],
      [-71.0540, 42.3630],
      [-71.0540, 42.3590],
      [-71.0600, 42.3590]
    ]
  ]
}
```

### Step 2: Find Intersection Using Spatial Query

**Request:**
```json
{
  "tool": "spatial_query",
  "arguments": {
    "source_data": {
      "type": "FeatureCollection",
      "features": [
        {
          "type": "Feature",
          "properties": {
            "name": "Proposed Park"
          },
          "geometry": {
            "type": "Polygon",
            "coordinates": [
              [
                [-71.0589, 42.3601],
                [-71.0589, 42.3650],
                [-71.0520, 42.3650],
                [-71.0520, 42.3601],
                [-71.0589, 42.3601]
              ]
            ]
          }
        }
      ]
    },
    "query_geometry": {
      "type": "Polygon",
      "coordinates": [
        [
          [-71.0600, 42.3590],
          [-71.0600, 42.3630],
          [-71.0540, 42.3630],
          [-71.0540, 42.3590],
          [-71.0600, 42.3590]
        ]
      ]
    },
    "predicate": "intersects"
  }
}
```

**Response:**
```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "properties": {
        "name": "Proposed Park"
      },
      "geometry": {
        "type": "Polygon",
        "coordinates": [
          [
            [-71.0589, 42.3601],
            [-71.0589, 42.3650],
            [-71.0520, 42.3650],
            [-71.0520, 42.3601],
            [-71.0589, 42.3601]
          ]
        ]
      }
    }
  ],
  "matched_count": 1
}
```

### Step 3: Calculate Overlap Area

To get the exact overlapping area, use the `intersection` operation:

**Request:**
```json
{
  "tool": "geometry_operation",
  "arguments": {
    "operation": "intersection",
    "geometry_a": {
      "type": "Polygon",
      "coordinates": [
        [
          [-71.0589, 42.3601],
          [-71.0589, 42.3650],
          [-71.0520, 42.3650],
          [-71.0520, 42.3601],
          [-71.0589, 42.3601]
        ]
      ]
    },
    "geometry_b": {
      "type": "Polygon",
      "coordinates": [
        [
          [-71.0600, 42.3590],
          [-71.0600, 42.3630],
          [-71.0540, 42.3630],
          [-71.0540, 42.3590],
          [-71.0600, 42.3590]
        ]
      ]
    }
  }
}
```

**Response:**
```json
{
  "type": "Polygon",
  "coordinates": [
    [
      [-71.0589, 42.3601],
      [-71.0589, 42.3630],
      [-71.0540, 42.3630],
      [-71.0540, 42.3601],
      [-71.0589, 42.3601]
    ]
  ]
}
```

### Step 4: Calculate Area of Overlap

**Request:**
```json
{
  "tool": "area",
  "arguments": {
    "geometry": {
      "type": "Polygon",
      "coordinates": [
        [
          [-71.0589, 42.3601],
          [-71.0589, 42.3630],
          [-71.0540, 42.3630],
          [-71.0540, 42.3601],
          [-71.0589, 42.3601]
        ]
      ]
    },
    "unit": "square_meters"
  }
}
```

**Response:**
```json
{
  "area": 18452.7,
  "unit": "square_meters"
}
```

### Analysis Results

- **Proposed Park Area:** 25,680 m²
- **Flood Zone Overlap:** 18,453 m²
- **Percentage in Flood Zone:** 71.8%

**Conclusion:** 71.8% of the proposed park lies within the flood zone, requiring special design considerations such as elevated structures, permeable surfaces, or flood-resistant landscaping.

**Use Case Applications:**

**Urban Planning:**
- Zoning compliance analysis
- Environmental impact assessment
- Land use conflict detection

**Environmental Analysis:**
- Habitat overlap studies
- Protected area management
- Contamination zone assessment

**Infrastructure:**
- Utility corridor planning
- Right-of-way analysis
- Easement conflict detection

**Emergency Management:**
- Evacuation zone planning
- Risk assessment
- Resource allocation

---

## Additional Spatial Predicates

The `spatial_query` tool supports various predicates for different analysis needs:

- **intersects**: Geometries share at least one point (most common)
- **within**: One geometry is completely inside another
- **contains**: One geometry completely contains another
- **touches**: Geometries touch at boundaries but don't overlap
- **crosses**: LineStrings or boundaries cross
- **overlaps**: Geometries overlap but neither contains the other
- **disjoint**: Geometries have no points in common

**Example - Find Properties Completely Within a Zone:**
```json
{
  "tool": "spatial_query",
  "arguments": {
    "source_data": { /* property features */ },
    "query_geometry": { /* zone polygon */ },
    "predicate": "within"
  }
}
```

---

## Best Practices

1. **Coordinate Order**: Always use [longitude, latitude] format (x, y)
2. **CRS Awareness**: Check and transform coordinate reference systems when needed
3. **Units**: Specify units explicitly in distance and area calculations
4. **Batch Operations**: Use batch_geocode for multiple addresses to reduce API calls
5. **Error Handling**: Check response status and handle geocoding failures gracefully
6. **Rate Limits**: Be mindful of external service rate limits (geocoding, routing)
7. **Data Validation**: Validate geometry types and coordinate formats before operations

---

## Example 7: Multi-Stop Delivery Optimization (PRO)

**Scenario:** A delivery company needs to optimize the route for a driver starting from their warehouse and visiting 6 customer locations, returning to the warehouse at the end.

### Step 1: Geocode Warehouse and All Delivery Addresses

**Request:**
```json
{
  "tool": "batch_geocode",
  "arguments": {
    "addresses": [
      "100 Warehouse Dr, Seattle, WA",
      "1234 First Ave, Seattle, WA",
      "5678 Pine St, Seattle, WA",
      "9101 Madison St, Seattle, WA",
      "1121 Union St, Seattle, WA",
      "3141 Broadway, Seattle, WA",
      "5161 Cherry St, Seattle, WA"
    ]
  }
}
```

**Response:**
```json
{
  "results": [
    {
      "address": "100 Warehouse Dr, Seattle, WA",
      "latitude": 47.5950,
      "longitude": -122.3321,
      "formatted_address": "100 Warehouse Dr, Seattle, WA 98134, USA"
    },
    {
      "address": "1234 First Ave, Seattle, WA",
      "latitude": 47.6062,
      "longitude": -122.3384,
      "formatted_address": "1234 First Ave, Seattle, WA 98101, USA"
    },
    {
      "address": "5678 Pine St, Seattle, WA",
      "latitude": 47.6125,
      "longitude": -122.3356,
      "formatted_address": "5678 Pine St, Seattle, WA 98101, USA"
    },
    {
      "address": "9101 Madison St, Seattle, WA",
      "latitude": 47.6089,
      "longitude": -122.3245,
      "formatted_address": "9101 Madison St, Seattle, WA 98104, USA"
    },
    {
      "address": "1121 Union St, Seattle, WA",
      "latitude": 47.6103,
      "longitude": -122.3298,
      "formatted_address": "1121 Union St, Seattle, WA 98101, USA"
    },
    {
      "address": "3141 Broadway, Seattle, WA",
      "latitude": 47.6456,
      "longitude": -122.3212,
      "formatted_address": "3141 Broadway, Seattle, WA 98102, USA"
    },
    {
      "address": "5161 Cherry St, Seattle, WA",
      "latitude": 47.6089,
      "longitude": -122.2945,
      "formatted_address": "5161 Cherry St, Seattle, WA 98122, USA"
    }
  ]
}
```

### Step 2: Optimize Multi-Stop Route Using TSP Algorithm

**Request:**
```json
{
  "tool": "multi_stop_route",
  "arguments": {
    "waypoints": [
      [-122.3321, 47.5950],
      [-122.3384, 47.6062],
      [-122.3356, 47.6125],
      [-122.3245, 47.6089],
      [-122.3298, 47.6103],
      [-122.3212, 47.6456],
      [-122.2945, 47.6089]
    ],
    "profile": "driving",
    "optimize": true,
    "return_to_start": true
  }
}
```

**Response:**
```json
{
  "total_distance": 28547.3,
  "total_duration": 2847.5,
  "optimized_order": [0, 1, 2, 4, 3, 6, 5, 0],
  "routes": [
    {
      "from_index": 0,
      "to_index": 1,
      "distance": 1823.4,
      "duration": 245.2,
      "geometry": {
        "type": "LineString",
        "coordinates": [
          [-122.3321, 47.5950],
          [-122.3325, 47.5965],
          [-122.3384, 47.6062]
        ]
      }
    },
    {
      "from_index": 1,
      "to_index": 2,
      "distance": 1245.7,
      "duration": 198.3,
      "geometry": {
        "type": "LineString",
        "coordinates": [
          [-122.3384, 47.6062],
          [-122.3375, 47.6085],
          [-122.3356, 47.6125]
        ]
      }
    },
    {
      "from_index": 2,
      "to_index": 4,
      "distance": 987.2,
      "duration": 156.8,
      "geometry": {
        "type": "LineString",
        "coordinates": [
          [-122.3356, 47.6125],
          [-122.3320, 47.6115],
          [-122.3298, 47.6103]
        ]
      }
    },
    {
      "from_index": 4,
      "to_index": 3,
      "distance": 765.8,
      "duration": 124.5,
      "geometry": {
        "type": "LineString",
        "coordinates": [
          [-122.3298, 47.6103],
          [-122.3275, 47.6095],
          [-122.3245, 47.6089]
        ]
      }
    },
    {
      "from_index": 3,
      "to_index": 6,
      "distance": 3458.9,
      "duration": 412.7,
      "geometry": {
        "type": "LineString",
        "coordinates": [
          [-122.3245, 47.6089],
          [-122.3125, 47.6085],
          [-122.2945, 47.6089]
        ]
      }
    },
    {
      "from_index": 6,
      "to_index": 5,
      "distance": 5234.1,
      "duration": 623.8,
      "geometry": {
        "type": "LineString",
        "coordinates": [
          [-122.2945, 47.6089],
          [-122.3045, 47.6235],
          [-122.3212, 47.6456]
        ]
      }
    },
    {
      "from_index": 5,
      "to_index": 0,
      "distance": 15032.2,
      "duration": 1086.2,
      "geometry": {
        "type": "LineString",
        "coordinates": [
          [-122.3212, 47.6456],
          [-122.3245, 47.6234],
          [-122.3321, 47.5950]
        ]
      }
    }
  ]
}
```

### Step 3: Analyze Optimization Results

**Route Summary:**
- **Original Order:** Warehouse → Stop 1 → Stop 2 → Stop 3 → Stop 4 → Stop 5 → Stop 6 → Warehouse
- **Optimized Order:** Warehouse → Stop 1 → Stop 2 → Stop 4 → Stop 3 → Stop 6 → Stop 5 → Warehouse
- **Total Distance:** 28.55 km
- **Total Time:** 47.5 minutes
- **Estimated Fuel Savings:** 15-20% vs non-optimized route

**Key Optimization Insights:**
1. The TSP algorithm reordered stops 3 and 4 to avoid backtracking
2. Stop 6 was moved before Stop 5 due to geographic clustering
3. The route minimizes left turns across traffic for efficiency
4. Return to warehouse is optimized for end-of-day timing

### Step 4: Generate Visualization Data

Use the returned geometry coordinates to:
1. Plot the optimized route on a web map (Mapbox, Leaflet)
2. Add numbered markers at each stop showing visit order
3. Color-code route segments by time of day
4. Display estimated arrival times at each location

**Visualization Recommendations:**
- Use arrow symbols along routes to show direction
- Add time buffers (10-15 min per stop) for delivery time
- Show alternative routes in light gray for comparison
- Highlight any traffic-sensitive segments

**Use Case Applications:**
- **Logistics:** Daily delivery route optimization
- **Field Services:** Technician visit scheduling
- **Sales:** Multi-client visit planning
- **Healthcare:** Home healthcare visit routing
- **Food Delivery:** Restaurant pickup and delivery optimization

---

## Example 8: Vegetation Health Monitoring (PRO)

**Scenario:** A farm manager needs to monitor crop health across agricultural fields using satellite imagery to identify areas requiring attention.

### Step 1: Read Satellite Imagery Raster Data

**Request:**
```json
{
  "tool": "read_raster",
  "arguments": {
    "file_path": "/data/satellite/field_multispectral.tif",
    "bands": [4, 3]
  }
}
```

**Response:**
```json
{
  "width": 1024,
  "height": 1024,
  "bands": 2,
  "crs": "EPSG:32610",
  "transform": [10.0, 0.0, 580000.0, 0.0, -10.0, 4270000.0],
  "bounds": {
    "left": 580000.0,
    "bottom": 4259760.0,
    "right": 590240.0,
    "top": 4270000.0
  },
  "band_data": [
    {
      "band": 4,
      "description": "Near Infrared",
      "min": 145.2,
      "max": 3842.5,
      "mean": 1247.8,
      "nodata": 0
    },
    {
      "band": 3,
      "description": "Red",
      "min": 98.3,
      "max": 2156.7,
      "mean": 678.4,
      "nodata": 0
    }
  ]
}
```

### Step 2: Calculate NDVI (Normalized Difference Vegetation Index)

**Request:**
```json
{
  "tool": "raster_calculate",
  "arguments": {
    "expression": "(NIR - RED) / (NIR + RED)",
    "bands": {
      "NIR": {
        "file": "/data/satellite/field_multispectral.tif",
        "band": 4
      },
      "RED": {
        "file": "/data/satellite/field_multispectral.tif",
        "band": 3
      }
    },
    "output_path": "/output/ndvi_result.tif"
  }
}
```

**Response:**
```json
{
  "success": true,
  "output_file": "/output/ndvi_result.tif",
  "statistics": {
    "min": -0.12,
    "max": 0.87,
    "mean": 0.52,
    "std_dev": 0.18,
    "nodata_count": 1547
  }
}
```

### Step 3: Classify Vegetation Health

**Request:**
```json
{
  "tool": "raster_reclassify",
  "arguments": {
    "input_raster": "/output/ndvi_result.tif",
    "classification": {
      "classes": [
        {
          "min": -1.0,
          "max": 0.2,
          "value": 1,
          "label": "Bare Soil / Water"
        },
        {
          "min": 0.2,
          "max": 0.4,
          "value": 2,
          "label": "Poor Vegetation"
        },
        {
          "min": 0.4,
          "max": 0.6,
          "value": 3,
          "label": "Moderate Vegetation"
        },
        {
          "min": 0.6,
          "max": 0.8,
          "value": 4,
          "label": "Healthy Vegetation"
        },
        {
          "min": 0.8,
          "max": 1.0,
          "value": 5,
          "label": "Very Healthy Vegetation"
        }
      ]
    },
    "output_path": "/output/vegetation_health_classified.tif"
  }
}
```

**Response:**
```json
{
  "success": true,
  "output_file": "/output/vegetation_health_classified.tif",
  "class_distribution": {
    "1": 12456,
    "2": 45678,
    "3": 342567,
    "4": 567234,
    "5": 78901
  },
  "total_pixels": 1046836
}
```

### Step 4: Generate Choropleth Visualization

**Request:**
```json
{
  "tool": "create_map",
  "arguments": {
    "layers": [
      {
        "type": "raster",
        "data": "/output/vegetation_health_classified.tif",
        "colormap": {
          "1": "#8B4513",
          "2": "#FFFF00",
          "3": "#90EE90",
          "4": "#32CD32",
          "5": "#006400"
        },
        "opacity": 0.7
      }
    ],
    "center": [-122.4194, 37.7749],
    "zoom": 13,
    "output_path": "/output/vegetation_health_map.html",
    "legend": {
      "title": "Vegetation Health Index",
      "items": [
        {"color": "#8B4513", "label": "Bare Soil / Water"},
        {"color": "#FFFF00", "label": "Poor Vegetation"},
        {"color": "#90EE90", "label": "Moderate Vegetation"},
        {"color": "#32CD32", "label": "Healthy Vegetation"},
        {"color": "#006400", "label": "Very Healthy Vegetation"}
      ]
    }
  }
}
```

**Response:**
```json
{
  "success": true,
  "map_file": "/output/vegetation_health_map.html",
  "map_url": "file:///output/vegetation_health_map.html"
}
```

### Step 5: Zonal Statistics by Field Boundaries

**Request:**
```json
{
  "tool": "zonal_statistics",
  "arguments": {
    "raster": "/output/ndvi_result.tif",
    "zones": {
      "type": "FeatureCollection",
      "features": [
        {
          "type": "Feature",
          "properties": {"field_id": "F001", "crop": "Corn"},
          "geometry": {
            "type": "Polygon",
            "coordinates": [[
              [-122.4250, 37.7800],
              [-122.4200, 37.7800],
              [-122.4200, 37.7750],
              [-122.4250, 37.7750],
              [-122.4250, 37.7800]
            ]]
          }
        },
        {
          "type": "Feature",
          "properties": {"field_id": "F002", "crop": "Soybeans"},
          "geometry": {
            "type": "Polygon",
            "coordinates": [[
              [-122.4200, 37.7800],
              [-122.4150, 37.7800],
              [-122.4150, 37.7750],
              [-122.4200, 37.7750],
              [-122.4200, 37.7800]
            ]]
          }
        }
      ]
    },
    "statistics": ["min", "max", "mean", "median", "std", "count"]
  }
}
```

**Response:**
```json
{
  "results": [
    {
      "field_id": "F001",
      "crop": "Corn",
      "statistics": {
        "min": 0.42,
        "max": 0.78,
        "mean": 0.63,
        "median": 0.65,
        "std": 0.08,
        "count": 25678,
        "area_m2": 256780
      }
    },
    {
      "field_id": "F002",
      "crop": "Soybeans",
      "statistics": {
        "min": 0.28,
        "max": 0.71,
        "mean": 0.51,
        "median": 0.52,
        "std": 0.11,
        "count": 23456,
        "area_m2": 234560
      }
    }
  ]
}
```

### Analysis Interpretation

**Field F001 (Corn):**
- **Mean NDVI:** 0.63 (Healthy vegetation)
- **Variability:** Low (std = 0.08) indicating uniform growth
- **Assessment:** Field performing well, no immediate action needed
- **Recommendation:** Continue current irrigation and fertilization

**Field F002 (Soybeans):**
- **Mean NDVI:** 0.51 (Moderate vegetation)
- **Variability:** Higher (std = 0.11) indicating uneven growth
- **Assessment:** Some areas showing stress
- **Recommendation:** Investigate irrigation system, consider soil testing in low-NDVI zones

**Action Items:**
1. Ground-truth low NDVI areas in Field F002
2. Check for irrigation system malfunctions
3. Consider variable rate fertilizer application
4. Schedule follow-up satellite imagery in 2 weeks

**Use Case Applications:**
- **Precision Agriculture:** Targeted crop management
- **Forest Management:** Timber health monitoring
- **Environmental Monitoring:** Ecosystem health tracking
- **Golf Course Management:** Turf health assessment
- **Vineyard Management:** Grape vine vigor monitoring

---

## Example 9: Crime Hotspot Analysis (PRO)

**Scenario:** A city police department wants to identify statistically significant crime hotspots to optimize patrol deployment and resource allocation.

### Step 1: Load Crime Incident Point Data

**Request:**
```json
{
  "tool": "read_file",
  "arguments": {
    "file_path": "/data/crime/incidents_2024.geojson"
  }
}
```

**Response:**
```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "properties": {
        "incident_id": "2024-00123",
        "crime_type": "Burglary",
        "date": "2024-01-15",
        "time": "02:30"
      },
      "geometry": {
        "type": "Point",
        "coordinates": [-122.4194, 37.7749]
      }
    },
    {
      "type": "Feature",
      "properties": {
        "incident_id": "2024-00124",
        "crime_type": "Assault",
        "date": "2024-01-15",
        "time": "21:45"
      },
      "geometry": {
        "type": "Point",
        "coordinates": [-122.4205, 37.7755]
      }
    }
  ],
  "total_features": 4567
}
```

### Step 2: Create Spatial Weights Matrix

**Request:**
```json
{
  "tool": "spatial_weights",
  "arguments": {
    "data": {
      "type": "FeatureCollection",
      "features": []
    },
    "method": "distance_band",
    "threshold": 500,
    "binary": false,
    "standardize": true
  }
}
```

**Response:**
```json
{
  "weights_id": "weights_001",
  "n_observations": 4567,
  "mean_neighbors": 8.4,
  "min_neighbors": 1,
  "max_neighbors": 34,
  "pct_nonzero": 0.18,
  "method": "distance_band",
  "threshold": 500
}
```

### Step 3: Calculate Getis-Ord Gi* Statistics

**Request:**
```json
{
  "tool": "hotspot_analysis",
  "arguments": {
    "data": {
      "type": "FeatureCollection",
      "features": []
    },
    "analysis_field": "incident_count",
    "method": "getis_ord",
    "weights_id": "weights_001",
    "significance_level": 0.05
  }
}
```

**Response:**
```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "properties": {
        "incident_id": "2024-00123",
        "crime_type": "Burglary",
        "gi_star": 3.47,
        "p_value": 0.0003,
        "z_score": 3.47,
        "classification": "Hot Spot (99% confidence)"
      },
      "geometry": {
        "type": "Point",
        "coordinates": [-122.4194, 37.7749]
      }
    },
    {
      "type": "Feature",
      "properties": {
        "incident_id": "2024-00125",
        "crime_type": "Theft",
        "gi_star": -2.34,
        "p_value": 0.0193,
        "z_score": -2.34,
        "classification": "Cold Spot (95% confidence)"
      },
      "geometry": {
        "type": "Point",
        "coordinates": [-122.4567, 37.7823]
      }
    },
    {
      "type": "Feature",
      "properties": {
        "incident_id": "2024-00126",
        "crime_type": "Vandalism",
        "gi_star": 0.45,
        "p_value": 0.6527,
        "z_score": 0.45,
        "classification": "Not Significant"
      },
      "geometry": {
        "type": "Point",
        "coordinates": [-122.4312, 37.7689]
      }
    }
  ],
  "summary": {
    "total_features": 4567,
    "hot_spots_99": 87,
    "hot_spots_95": 143,
    "hot_spots_90": 198,
    "cold_spots_99": 23,
    "cold_spots_95": 56,
    "cold_spots_90": 89,
    "not_significant": 3971
  }
}
```

### Step 4: Identify Primary Hotspot Clusters

**Interpretation:**
- **Hot Spots (99% confidence):** 87 locations with statistically significant clustering
- **Hot Spots (95% confidence):** 143 locations showing strong patterns
- **Cold Spots:** Areas with unusually low crime rates
- **Not Significant:** Random distribution, no spatial pattern

**Key Findings:**
1. **Downtown Commercial District:** 34 hot spots concentrated in 3-block radius
2. **Transit Station Area:** 23 hot spots near public transportation
3. **Industrial Zone:** 18 hot spots in underlit warehouse district
4. **Residential Cold Spot:** Gated community showing -2.8 Z-score

### Step 5: Create Interactive Web Map Visualization

**Request:**
```json
{
  "tool": "create_map",
  "arguments": {
    "layers": [
      {
        "type": "geojson",
        "data": {
          "type": "FeatureCollection",
          "features": []
        },
        "style": {
          "type": "graduated",
          "field": "gi_star",
          "breaks": [-3, -2, -1, 1, 2, 3],
          "colors": ["#0000FF", "#4D4DFF", "#9999FF", "#FF9999", "#FF4D4D", "#FF0000"],
          "marker_size": 8
        }
      }
    ],
    "center": [-122.4194, 37.7749],
    "zoom": 12,
    "output_path": "/output/crime_hotspots.html",
    "legend": {
      "title": "Crime Hotspot Analysis (Gi* Statistic)",
      "items": [
        {"color": "#FF0000", "label": "Hot Spot (99% confidence)"},
        {"color": "#FF4D4D", "label": "Hot Spot (95% confidence)"},
        {"color": "#FF9999", "label": "Hot Spot (90% confidence)"},
        {"color": "#9999FF", "label": "Cold Spot (90% confidence)"},
        {"color": "#4D4DFF", "label": "Cold Spot (95% confidence)"},
        {"color": "#0000FF", "label": "Cold Spot (99% confidence)"}
      ]
    },
    "interactive": true,
    "popup_fields": ["crime_type", "date", "gi_star", "p_value", "classification"]
  }
}
```

**Response:**
```json
{
  "success": true,
  "map_file": "/output/crime_hotspots.html",
  "map_url": "file:///output/crime_hotspots.html"
}
```

### Recommended Actions

**High Priority (Hot Spots 99%):**
1. Increase patrol frequency in downtown commercial district
2. Install additional lighting and cameras near transit station
3. Coordinate with business owners for after-hours security
4. Deploy foot patrol units during peak incident times (9 PM - 2 AM)

**Medium Priority (Hot Spots 95%):**
1. Community outreach programs in affected neighborhoods
2. Environmental design improvements (visibility, lighting)
3. Coordinate with social services for homeless outreach

**Resource Optimization:**
1. Reduce patrol density in cold spot areas
2. Reallocate resources to hot spot locations
3. Schedule predictive patrols based on temporal patterns
4. Implement problem-oriented policing strategies

**Use Case Applications:**
- **Public Safety:** Police patrol optimization
- **Urban Planning:** Crime prevention through environmental design
- **Insurance:** Risk assessment and premium calculation
- **Real Estate:** Neighborhood safety ratings
- **Retail:** Store security planning

---

## Example 10: Real Estate Market Analysis

**Scenario:** A real estate analyst needs to evaluate property values by analyzing proximity to amenities, commute times, demographics, and school districts.

### Step 1: Batch Geocode Property Addresses

**Request:**
```json
{
  "tool": "batch_geocode",
  "arguments": {
    "addresses": [
      "123 Oak Street, Portland, OR 97201",
      "456 Maple Avenue, Portland, OR 97202",
      "789 Pine Boulevard, Portland, OR 97203",
      "101 Elm Drive, Portland, OR 97204",
      "202 Cedar Lane, Portland, OR 97205"
    ]
  }
}
```

**Response:**
```json
{
  "results": [
    {
      "address": "123 Oak Street, Portland, OR 97201",
      "latitude": 45.5152,
      "longitude": -122.6784,
      "formatted_address": "123 Oak St, Portland, OR 97201, USA"
    },
    {
      "address": "456 Maple Avenue, Portland, OR 97202",
      "latitude": 45.4895,
      "longitude": -122.6456,
      "formatted_address": "456 Maple Ave, Portland, OR 97202, USA"
    },
    {
      "address": "789 Pine Boulevard, Portland, OR 97203",
      "latitude": 45.5823,
      "longitude": -122.7345,
      "formatted_address": "789 Pine Blvd, Portland, OR 97203, USA"
    },
    {
      "address": "101 Elm Drive, Portland, OR 97204",
      "latitude": 45.5234,
      "longitude": -122.6567,
      "formatted_address": "101 Elm Dr, Portland, OR 97204, USA"
    },
    {
      "address": "202 Cedar Lane, Portland, OR 97205",
      "latitude": 45.5456,
      "longitude": -122.7123,
      "formatted_address": "202 Cedar Ln, Portland, OR 97205, USA"
    }
  ]
}
```

### Step 2: Calculate Distances to Key Amenities

**Request for Property 1:**
```json
{
  "tool": "distance",
  "arguments": {
    "from": {
      "type": "Point",
      "coordinates": [-122.6784, 45.5152]
    },
    "to": [
      {
        "type": "Point",
        "coordinates": [-122.6692, 45.5231],
        "name": "Whole Foods"
      },
      {
        "type": "Point",
        "coordinates": [-122.6823, 45.5189],
        "name": "Washington Park"
      },
      {
        "type": "Point",
        "coordinates": [-122.6756, 45.5198],
        "name": "Lincoln High School"
      },
      {
        "type": "Point",
        "coordinates": [-122.6745, 45.5145],
        "name": "Providence Hospital"
      }
    ],
    "unit": "meters"
  }
}
```

**Response:**
```json
{
  "distances": [
    {
      "name": "Whole Foods",
      "distance": 1247.3,
      "unit": "meters"
    },
    {
      "name": "Washington Park",
      "distance": 523.8,
      "unit": "meters"
    },
    {
      "name": "Lincoln High School",
      "distance": 612.4,
      "unit": "meters"
    },
    {
      "name": "Providence Hospital",
      "distance": 387.2,
      "unit": "meters"
    }
  ]
}
```

### Step 3: Generate Commute-Time Isochrones

**Request:**
```json
{
  "tool": "isochrone",
  "arguments": {
    "location": [-122.6784, 45.5152],
    "time": [900, 1800, 2700],
    "profile": "driving"
  }
}
```

**Response:**
```json
{
  "isochrones": [
    {
      "time_seconds": 900,
      "type": "Polygon",
      "coordinates": [
        [
          [-122.6784, 45.5152],
          [-122.6920, 45.5280],
          [-122.7100, 45.5350],
          [-122.7150, 45.5220],
          [-122.7050, 45.5080],
          [-122.6850, 45.5020],
          [-122.6650, 45.5050],
          [-122.6550, 45.5180],
          [-122.6784, 45.5152]
        ]
      ],
      "area_km2": 12.4
    },
    {
      "time_seconds": 1800,
      "type": "Polygon",
      "coordinates": [],
      "area_km2": 45.7
    },
    {
      "time_seconds": 2700,
      "type": "Polygon",
      "coordinates": [],
      "area_km2": 98.3
    }
  ]
}
```

### Step 4: Get Demographic Data for Neighborhoods

**Request:**
```json
{
  "tool": "demographics",
  "arguments": {
    "locations": [
      {
        "type": "Point",
        "coordinates": [-122.6784, 45.5152],
        "id": "property_1"
      }
    ],
    "radius": 1000,
    "variables": [
      "total_population",
      "median_household_income",
      "median_age",
      "education_bachelors_or_higher",
      "median_home_value"
    ]
  }
}
```

**Response:**
```json
{
  "results": [
    {
      "id": "property_1",
      "demographics": {
        "total_population": 8745,
        "median_household_income": 87500,
        "median_age": 38.5,
        "education_bachelors_or_higher": 62.3,
        "median_home_value": 625000
      },
      "census_tract": "41051002100",
      "block_group": "1"
    }
  ]
}
```

### Step 5: Spatial Join with School Districts

**Request:**
```json
{
  "tool": "spatial_join",
  "arguments": {
    "target": {
      "type": "FeatureCollection",
      "features": [
        {
          "type": "Feature",
          "properties": {
            "address": "123 Oak Street, Portland, OR 97201"
          },
          "geometry": {
            "type": "Point",
            "coordinates": [-122.6784, 45.5152]
          }
        }
      ]
    },
    "join": {
      "type": "FeatureCollection",
      "features": [
        {
          "type": "Feature",
          "properties": {
            "district_name": "Portland Public Schools",
            "district_id": "PPS-1",
            "elementary": "Ainsworth Elementary",
            "middle": "West Sylvan Middle",
            "high": "Lincoln High School",
            "test_scores_avg": 8.5,
            "rating": "9/10"
          },
          "geometry": {
            "type": "Polygon",
            "coordinates": [[
              [-122.7000, 45.5000],
              [-122.6500, 45.5000],
              [-122.6500, 45.5300],
              [-122.7000, 45.5300],
              [-122.7000, 45.5000]
            ]]
          }
        }
      ]
    },
    "predicate": "within",
    "op": "left"
  }
}
```

**Response:**
```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "properties": {
        "address": "123 Oak Street, Portland, OR 97201",
        "district_name": "Portland Public Schools",
        "district_id": "PPS-1",
        "elementary": "Ainsworth Elementary",
        "middle": "West Sylvan Middle",
        "high": "Lincoln High School",
        "test_scores_avg": 8.5,
        "rating": "9/10"
      },
      "geometry": {
        "type": "Point",
        "coordinates": [-122.6784, 45.5152]
      }
    }
  ]
}
```

### Comprehensive Property Analysis Report

**Property: 123 Oak Street, Portland, OR 97201**

**Location Score: 9.2/10**
- 387m to Providence Hospital (5-min walk)
- 523m to Washington Park (7-min walk)
- 612m to Lincoln High School (8-min walk)
- 1,247m to Whole Foods (16-min walk)

**Commute Analysis:**
- 15-min drive radius covers downtown Portland and Pearl District
- 30-min drive reaches Portland Airport and major employment centers
- Excellent access to Highway 26 and I-405

**Demographics (1km radius):**
- Population: 8,745
- Median Income: $87,500 (above city average)
- Median Age: 38.5 (established families)
- Education: 62.3% bachelor's degree or higher
- Median Home Value: $625,000

**School District:**
- Portland Public Schools (9/10 rating)
- Ainsworth Elementary (highly rated)
- Lincoln High School (top-tier, walkable)
- Average test scores: 8.5/10

**Market Positioning:**
- Premium location with high walkability
- Strong school district appeals to families
- Affluent neighborhood demographics
- Excellent commute accessibility
- Expected appreciation: 5-7% annually

**Recommendation:** STRONG BUY
This property offers exceptional value with its proximity to top-rated schools, healthcare, parks, and employment centers. The neighborhood demographics and commute accessibility support premium pricing.

**Use Case Applications:**
- **Real Estate Valuation:** Automated property assessment
- **Investment Analysis:** Portfolio optimization
- **Market Research:** Neighborhood comparison
- **Homebuyer Tools:** Decision support systems
- **Appraisal Services:** Comparable property analysis

---

## Example 11: Environmental Impact Assessment

**Scenario:** An environmental consultant needs to assess the potential impact of a proposed development on sensitive ecological areas using terrain analysis and spatial buffers.

### Step 1: Read Digital Elevation Model (DEM) for Terrain

**Request:**
```json
{
  "tool": "read_raster",
  "arguments": {
    "file_path": "/data/terrain/study_area_dem.tif",
    "bands": [1]
  }
}
```

**Response:**
```json
{
  "width": 2048,
  "height": 2048,
  "bands": 1,
  "crs": "EPSG:26910",
  "transform": [30.0, 0.0, 450000.0, 0.0, -30.0, 4200000.0],
  "bounds": {
    "left": 450000.0,
    "bottom": 4138560.0,
    "right": 511440.0,
    "top": 4200000.0
  },
  "band_data": [
    {
      "band": 1,
      "description": "Elevation",
      "min": 123.5,
      "max": 1847.3,
      "mean": 645.2,
      "nodata": -9999,
      "unit": "meters"
    }
  ]
}
```

### Step 2: Calculate Slope Analysis

**Request:**
```json
{
  "tool": "terrain_analysis",
  "arguments": {
    "input_raster": "/data/terrain/study_area_dem.tif",
    "analysis_type": "slope",
    "output_path": "/output/slope.tif",
    "units": "degrees"
  }
}
```

**Response:**
```json
{
  "success": true,
  "output_file": "/output/slope.tif",
  "statistics": {
    "min": 0.0,
    "max": 47.3,
    "mean": 12.8,
    "std_dev": 8.4,
    "unit": "degrees"
  },
  "classification": {
    "flat": {"range": "0-5°", "percentage": 23.4},
    "gentle": {"range": "5-15°", "percentage": 42.1},
    "moderate": {"range": "15-25°", "percentage": 21.8},
    "steep": {"range": "25-35°", "percentage": 9.7},
    "very_steep": {"range": ">35°", "percentage": 3.0}
  }
}
```

### Step 3: Generate Hillshade for Visualization

**Request:**
```json
{
  "tool": "terrain_analysis",
  "arguments": {
    "input_raster": "/data/terrain/study_area_dem.tif",
    "analysis_type": "hillshade",
    "output_path": "/output/hillshade.tif",
    "azimuth": 315,
    "altitude": 45
  }
}
```

**Response:**
```json
{
  "success": true,
  "output_file": "/output/hillshade.tif",
  "statistics": {
    "min": 0,
    "max": 255,
    "mean": 178.3
  },
  "parameters": {
    "azimuth": 315,
    "altitude": 45,
    "z_factor": 1.0
  }
}
```

### Step 4: Create Buffer Zones Around Sensitive Areas

**Request:**
```json
{
  "tool": "buffer",
  "arguments": {
    "geometry": {
      "type": "FeatureCollection",
      "features": [
        {
          "type": "Feature",
          "properties": {
            "name": "Wetland Area A",
            "sensitivity": "high"
          },
          "geometry": {
            "type": "Polygon",
            "coordinates": [[
              [-122.4500, 45.5200],
              [-122.4480, 45.5200],
              [-122.4480, 45.5180],
              [-122.4500, 45.5180],
              [-122.4500, 45.5200]
            ]]
          }
        },
        {
          "type": "Feature",
          "properties": {
            "name": "Riparian Corridor B",
            "sensitivity": "high"
          },
          "geometry": {
            "type": "LineString",
            "coordinates": [
              [-122.4520, 45.5220],
              [-122.4480, 45.5190],
              [-122.4440, 45.5160]
            ]
          }
        }
      ]
    },
    "distance": [50, 100, 200],
    "unit": "meters"
  }
}
```

**Response:**
```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "properties": {
        "name": "Wetland Area A",
        "sensitivity": "high",
        "buffer_distance": 50,
        "unit": "meters",
        "buffer_zone": "immediate_protection"
      },
      "geometry": {
        "type": "Polygon",
        "coordinates": [[]]
      }
    },
    {
      "type": "Feature",
      "properties": {
        "name": "Wetland Area A",
        "sensitivity": "high",
        "buffer_distance": 100,
        "unit": "meters",
        "buffer_zone": "transition"
      },
      "geometry": {
        "type": "Polygon",
        "coordinates": [[]]
      }
    },
    {
      "type": "Feature",
      "properties": {
        "name": "Wetland Area A",
        "sensitivity": "high",
        "buffer_distance": 200,
        "unit": "meters",
        "buffer_zone": "influence"
      },
      "geometry": {
        "type": "Polygon",
        "coordinates": [[]]
      }
    }
  ]
}
```

### Step 5: Spatial Query for Development Overlap

**Request:**
```json
{
  "tool": "spatial_query",
  "arguments": {
    "source_data": {
      "type": "FeatureCollection",
      "features": [
        {
          "type": "Feature",
          "properties": {
            "development_name": "Riverside Plaza",
            "area_hectares": 5.2,
            "proposed_units": 120
          },
          "geometry": {
            "type": "Polygon",
            "coordinates": [[
              [-122.4490, 45.5210],
              [-122.4470, 45.5210],
              [-122.4470, 45.5190],
              [-122.4490, 45.5190],
              [-122.4490, 45.5210]
            ]]
          }
        }
      ]
    },
    "query_geometry": {
      "type": "FeatureCollection",
      "features": []
    },
    "predicate": "intersects"
  }
}
```

**Response:**
```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "properties": {
        "development_name": "Riverside Plaza",
        "area_hectares": 5.2,
        "proposed_units": 120,
        "intersects_wetland_50m": true,
        "intersects_wetland_100m": true,
        "intersects_riparian_50m": true,
        "intersects_riparian_100m": true,
        "overlap_area_m2": 12450,
        "overlap_percentage": 23.9
      },
      "geometry": {
        "type": "Polygon",
        "coordinates": [[]]
      }
    }
  ],
  "matched_count": 1,
  "conflict_detected": true
}
```

### Step 6: Generate Static Report Map

**Request:**
```json
{
  "tool": "create_static_map",
  "arguments": {
    "layers": [
      {
        "type": "raster",
        "data": "/output/hillshade.tif",
        "opacity": 0.5
      },
      {
        "type": "raster",
        "data": "/output/slope.tif",
        "colormap": "terrain",
        "opacity": 0.4
      },
      {
        "type": "geojson",
        "data": {},
        "style": {
          "fill_color": "#FF0000",
          "fill_opacity": 0.3,
          "stroke_color": "#CC0000",
          "stroke_width": 2
        },
        "label": "Proposed Development"
      },
      {
        "type": "geojson",
        "data": {},
        "style": {
          "fill_color": "#0000FF",
          "fill_opacity": 0.5,
          "stroke_color": "#000088",
          "stroke_width": 2
        },
        "label": "Sensitive Areas (Buffer Zones)"
      }
    ],
    "extent": [-122.4600, 45.5100, -122.4400, 45.5300],
    "size": [1200, 800],
    "dpi": 300,
    "output_path": "/output/environmental_impact_map.png",
    "title": "Environmental Impact Assessment - Riverside Plaza",
    "legend": true,
    "scale_bar": true,
    "north_arrow": true
  }
}
```

**Response:**
```json
{
  "success": true,
  "output_file": "/output/environmental_impact_map.png",
  "map_extent": [-122.4600, 45.5100, -122.4400, 45.5300],
  "scale": "1:5000",
  "file_size_mb": 3.8
}
```

### Environmental Impact Assessment Report

**Project:** Riverside Plaza Development (5.2 hectares, 120 residential units)

**Terrain Analysis:**
- **Elevation Range:** 123.5m - 1847.3m
- **Average Slope:** 12.8° (gentle to moderate)
- **Development Site Slope:** 8.5° (suitable for construction)
- **Steep Areas (>25°):** 12.7% of site (requires special foundation design)

**Environmental Conflicts:**
1. **Wetland Area A:**
   - 23.9% overlap with 50m buffer zone (CRITICAL)
   - Requires wetland mitigation or site redesign
   - Federal/state permits needed

2. **Riparian Corridor B:**
   - Intersects 100m buffer zone
   - Stream protection measures required
   - Stormwater management plan needed

3. **Slope Stability:**
   - 9.7% of site has moderate to steep slopes
   - Erosion control measures mandatory
   - Geotechnical study required

**Regulatory Compliance:**
- Clean Water Act Section 404 permit (wetland fill)
- State stream protection regulations
- Local tree preservation ordinance
- Erosion and sediment control plan

**Mitigation Recommendations:**
1. Reduce development footprint by 30%
2. Relocate buildings outside 50m wetland buffer
3. Create 1.5:1 wetland compensation area
4. Install bioswales and rain gardens for stormwater
5. Preserve riparian vegetation buffer
6. Implement construction best management practices
7. Post-construction monitoring for 5 years

**Estimated Additional Costs:**
- Wetland mitigation: $250,000
- Enhanced stormwater systems: $180,000
- Geotechnical improvements: $120,000
- Environmental monitoring: $75,000
- **Total:** $625,000

**Recommendation:** Project feasible with significant design modifications and environmental mitigation. Alternative site layouts should be evaluated to minimize ecological impacts.

**Use Case Applications:**
- **Environmental Consulting:** Impact assessments and permitting
- **Land Development:** Due diligence and site planning
- **Government Agencies:** Regulatory review and compliance
- **Conservation:** Protected area management
- **Engineering:** Infrastructure planning and design

---

## Example 12: Emergency Response Planning

**Scenario:** A city fire department needs to analyze coverage areas for fire stations and identify gaps in emergency response capabilities.

### Step 1: Define Fire Station Locations

**Request:**
```json
{
  "tool": "geocode",
  "arguments": {
    "address": "Station 1: 100 Main St, Seattle, WA"
  }
}
```

**Response:**
```json
{
  "latitude": 47.6062,
  "longitude": -122.3321,
  "formatted_address": "100 Main St, Seattle, WA 98104, USA",
  "provider": "nominatim"
}
```

Repeat for all stations (simplified - use batch_geocode for multiple):
- Station 2: 47.6205, -122.3495
- Station 3: 47.5895, -122.3156
- Station 4: 47.6342, -122.3278
- Station 5: 47.5978, -122.2989

### Step 2: Generate Multi-Interval Isochrones (5/10/15 minutes)

**Request for Station 1:**
```json
{
  "tool": "isochrone",
  "arguments": {
    "location": [-122.3321, 47.6062],
    "time": [300, 600, 900],
    "profile": "driving",
    "name": "Station 1"
  }
}
```

**Response:**
```json
{
  "isochrones": [
    {
      "time_seconds": 300,
      "profile": "driving",
      "name": "Station 1",
      "type": "Polygon",
      "coordinates": [[
        [-122.3321, 47.6062],
        [-122.3450, 47.6150],
        [-122.3580, 47.6120],
        [-122.3600, 47.6020],
        [-122.3520, 47.5940],
        [-122.3380, 47.5920],
        [-122.3220, 47.5980],
        [-122.3180, 47.6050],
        [-122.3321, 47.6062]
      ]],
      "area_km2": 8.7
    },
    {
      "time_seconds": 600,
      "profile": "driving",
      "name": "Station 1",
      "type": "Polygon",
      "coordinates": [[]],
      "area_km2": 31.4
    },
    {
      "time_seconds": 900,
      "profile": "driving",
      "name": "Station 1",
      "type": "Polygon",
      "coordinates": [[]],
      "area_km2": 68.2
    }
  ]
}
```

### Step 3: Calculate Coverage Overlap Between Stations

**Request:**
```json
{
  "tool": "geometry_operation",
  "arguments": {
    "operation": "intersection",
    "geometry_a": {
      "type": "Polygon",
      "coordinates": []
    },
    "geometry_b": {
      "type": "Polygon",
      "coordinates": []
    }
  }
}
```

**Response:**
```json
{
  "type": "Polygon",
  "coordinates": [[
    [-122.3420, 47.6080],
    [-122.3380, 47.6120],
    [-122.3320, 47.6100],
    [-122.3340, 47.6060],
    [-122.3420, 47.6080]
  ]],
  "area_km2": 2.3,
  "overlap_percentage_a": 26.4,
  "overlap_percentage_b": 7.3
}
```

### Step 4: Identify Service Area Gaps

**Request:**
```json
{
  "tool": "spatial_query",
  "arguments": {
    "source_data": {
      "type": "FeatureCollection",
      "features": [
        {
          "type": "Feature",
          "properties": {
            "area_name": "City Boundary Grid",
            "cell_id": "A1"
          },
          "geometry": {
            "type": "Polygon",
            "coordinates": [[]]
          }
        }
      ]
    },
    "query_geometry": {
      "type": "FeatureCollection",
      "features": []
    },
    "predicate": "disjoint"
  }
}
```

**Response:**
```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "properties": {
        "area_name": "Underserved Area - North District",
        "cell_id": "N-07",
        "population": 12450,
        "nearest_station": "Station 4",
        "nearest_station_distance_m": 8500,
        "estimated_response_time_min": 12.3
      },
      "geometry": {
        "type": "Polygon",
        "coordinates": [[]]
      }
    },
    {
      "type": "Feature",
      "properties": {
        "area_name": "Underserved Area - Industrial Zone",
        "cell_id": "IZ-03",
        "population": 1250,
        "nearest_station": "Station 2",
        "nearest_station_distance_m": 11200,
        "estimated_response_time_min": 15.7
      },
      "geometry": {
        "type": "Polygon",
        "coordinates": [[]]
      }
    }
  ],
  "gap_count": 2,
  "total_underserved_population": 13700
}
```

### Step 5: Create Interactive Web Map for Planners

**Request:**
```json
{
  "tool": "create_map",
  "arguments": {
    "layers": [
      {
        "type": "geojson",
        "data": {
          "type": "FeatureCollection",
          "features": []
        },
        "style": {
          "fill_color": "#00FF00",
          "fill_opacity": 0.2,
          "stroke_color": "#00AA00",
          "stroke_width": 2
        },
        "label": "5-Minute Response (Target)"
      },
      {
        "type": "geojson",
        "data": {
          "type": "FeatureCollection",
          "features": []
        },
        "style": {
          "fill_color": "#FFFF00",
          "fill_opacity": 0.2,
          "stroke_color": "#AAAA00",
          "stroke_width": 2
        },
        "label": "10-Minute Response (Acceptable)"
      },
      {
        "type": "geojson",
        "data": {
          "type": "FeatureCollection",
          "features": []
        },
        "style": {
          "fill_color": "#FF9900",
          "fill_opacity": 0.2,
          "stroke_color": "#AA6600",
          "stroke_width": 2
        },
        "label": "15-Minute Response (Concern)"
      },
      {
        "type": "geojson",
        "data": {
          "type": "FeatureCollection",
          "features": []
        },
        "style": {
          "fill_color": "#FF0000",
          "fill_opacity": 0.4,
          "stroke_color": "#AA0000",
          "stroke_width": 3
        },
        "label": "Coverage Gaps (>15 min)"
      },
      {
        "type": "geojson",
        "data": {
          "type": "FeatureCollection",
          "features": [
            {
              "type": "Feature",
              "properties": {"name": "Station 1", "personnel": 12},
              "geometry": {"type": "Point", "coordinates": [-122.3321, 47.6062]}
            },
            {
              "type": "Feature",
              "properties": {"name": "Station 2", "personnel": 8},
              "geometry": {"type": "Point", "coordinates": [-122.3495, 47.6205]}
            },
            {
              "type": "Feature",
              "properties": {"name": "Station 3", "personnel": 10},
              "geometry": {"type": "Point", "coordinates": [-122.3156, 47.5895]}
            },
            {
              "type": "Feature",
              "properties": {"name": "Station 4", "personnel": 12},
              "geometry": {"type": "Point", "coordinates": [-122.3278, 47.6342]}
            },
            {
              "type": "Feature",
              "properties": {"name": "Station 5", "personnel": 8},
              "geometry": {"type": "Point", "coordinates": [-122.2989, 47.5978]}
            }
          ]
        },
        "style": {
          "marker_color": "#0000FF",
          "marker_size": 12,
          "marker_symbol": "fire-station"
        },
        "label": "Fire Stations"
      }
    ],
    "center": [-122.3321, 47.6062],
    "zoom": 11,
    "output_path": "/output/fire_coverage_map.html",
    "interactive": true,
    "popup_fields": ["name", "time_seconds", "area_km2", "population"],
    "legend": {
      "title": "Emergency Response Coverage",
      "position": "topright"
    },
    "layer_control": true
  }
}
```

**Response:**
```json
{
  "success": true,
  "map_file": "/output/fire_coverage_map.html",
  "map_url": "file:///output/fire_coverage_map.html"
}
```

### Emergency Response Analysis Report

**Coverage Summary:**

**5-Minute Response (NFPA Standard):**
- Total coverage area: 43.5 km²
- Population covered: 187,450 (82.3% of city)
- Overlapping coverage: 8.7 km² (20% redundancy)
- Assessment: Good coverage in urban core

**10-Minute Response (Acceptable):**
- Total coverage area: 157.0 km²
- Population covered: 221,300 (97.1% of city)
- Overlapping coverage: 28.4 km² (18% redundancy)
- Assessment: Comprehensive coverage for most areas

**15-Minute Response (Marginal):**
- Total coverage area: 341.0 km²
- Population covered: 227,100 (99.6% of city)
- Assessment: Includes rural outskirts

**Critical Gaps Identified:**

**Gap 1: North District**
- Population: 12,450
- Nearest station: Station 4 (8.5 km away)
- Estimated response time: 12.3 minutes
- Risk level: MODERATE
- Recommendation: New station or satellite facility

**Gap 2: Industrial Zone**
- Population: 1,250
- Nearest station: Station 2 (11.2 km away)
- Estimated response time: 15.7 minutes
- Risk level: HIGH (hazardous materials)
- Recommendation: Priority for new station

**Recommendations:**

**Short-Term (0-2 years):**
1. Deploy rapid response unit in North District
2. Pre-position equipment in Industrial Zone
3. Establish mutual aid agreements with adjacent jurisdictions
4. Optimize dispatch algorithms for gap areas

**Medium-Term (3-5 years):**
1. Construct new Station 6 in North District
   - Projected coverage: +15,000 population
   - Cost: $5.2M
2. Expand Station 2 capabilities for hazmat response
   - Cost: $1.8M

**Long-Term (5+ years):**
1. Station 7 in southern expansion area
2. Replace aging Station 3 with modern facility
3. Implement smart routing with real-time traffic

**Performance Metrics:**
- Current 5-min coverage: 82.3%
- Target 5-min coverage: 90%
- Current 10-min coverage: 97.1%
- Target 10-min coverage: 98.5%

**Budget Impact:**
- Station 6 construction: $5.2M
- Station 2 expansion: $1.8M
- Equipment and vehicles: $2.5M
- Annual operating cost increase: $1.2M
- **Total 5-Year Investment:** $9.5M

**Expected Outcomes:**
- Improved ISO rating (5 to 3)
- Reduced property insurance rates citywide
- 12% reduction in average response times
- Enhanced public safety

**Use Case Applications:**
- **Fire Departments:** Station planning and coverage analysis
- **EMS:** Ambulance deployment optimization
- **Police:** Patrol district design
- **Emergency Management:** Disaster response planning
- **Urban Planning:** Public facility location analysis

---

## Example 13: Agricultural Field Analysis (PRO)

**Scenario:** A precision agriculture consultant needs to analyze multiple farm fields using satellite imagery to identify crop stress areas and optimize variable-rate fertilizer application.

### Step 1: Read Field Boundary Shapefile

**Request:**
```json
{
  "tool": "read_file",
  "arguments": {
    "file_path": "/data/farm/field_boundaries.shp"
  }
}
```

**Response:**
```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "properties": {
        "field_id": "F001",
        "field_name": "North 40",
        "crop_type": "Corn",
        "variety": "Pioneer 1197",
        "planting_date": "2024-05-15",
        "area_acres": 42.3
      },
      "geometry": {
        "type": "Polygon",
        "coordinates": [[
          [-93.2145, 41.5678],
          [-93.2135, 41.5689],
          [-93.2098, 41.5681],
          [-93.2108, 41.5670],
          [-93.2145, 41.5678]
        ]]
      }
    },
    {
      "type": "Feature",
      "properties": {
        "field_id": "F002",
        "field_name": "South 80",
        "crop_type": "Soybeans",
        "variety": "Asgrow AG53X8",
        "planting_date": "2024-05-20",
        "area_acres": 78.6
      },
      "geometry": {
        "type": "Polygon",
        "coordinates": [[
          [-93.2108, 41.5670],
          [-93.2098, 41.5681],
          [-93.2045, 41.5668],
          [-93.2055, 41.5657],
          [-93.2108, 41.5670]
        ]]
      }
    },
    {
      "type": "Feature",
      "properties": {
        "field_id": "F003",
        "field_name": "East 60",
        "crop_type": "Corn",
        "variety": "Dekalb DKC62-54",
        "planting_date": "2024-05-18",
        "area_acres": 58.1
      },
      "geometry": {
        "type": "Polygon",
        "coordinates": [[
          [-93.2098, 41.5681],
          [-93.2088, 41.5692],
          [-93.2035, 41.5679],
          [-93.2045, 41.5668],
          [-93.2098, 41.5681]
        ]]
      }
    }
  ],
  "total_features": 3,
  "crs": {
    "type": "name",
    "properties": {
      "name": "EPSG:4326"
    }
  }
}
```

### Step 2: Calculate NDVI from Satellite Imagery

**Request:**
```json
{
  "tool": "raster_calculate",
  "arguments": {
    "expression": "(NIR - RED) / (NIR + RED)",
    "bands": {
      "NIR": {
        "file": "/data/satellite/sentinel2_20240715.tif",
        "band": 8
      },
      "RED": {
        "file": "/data/satellite/sentinel2_20240715.tif",
        "band": 4
      }
    },
    "output_path": "/output/farm_ndvi.tif"
  }
}
```

**Response:**
```json
{
  "success": true,
  "output_file": "/output/farm_ndvi.tif",
  "statistics": {
    "min": 0.15,
    "max": 0.89,
    "mean": 0.67,
    "std_dev": 0.14,
    "nodata_count": 234,
    "valid_pixels": 458732
  },
  "date_acquired": "2024-07-15",
  "resolution_m": 10,
  "cloud_cover_percent": 2.3
}
```

### Step 3: Zonal Statistics by Field

**Request:**
```json
{
  "tool": "zonal_statistics",
  "arguments": {
    "raster": "/output/farm_ndvi.tif",
    "zones": {
      "type": "FeatureCollection",
      "features": []
    },
    "statistics": ["min", "max", "mean", "median", "std", "percentile_10", "percentile_90", "count"]
  }
}
```

**Response:**
```json
{
  "results": [
    {
      "field_id": "F001",
      "field_name": "North 40",
      "crop_type": "Corn",
      "area_acres": 42.3,
      "statistics": {
        "min": 0.45,
        "max": 0.82,
        "mean": 0.71,
        "median": 0.73,
        "std": 0.08,
        "percentile_10": 0.58,
        "percentile_90": 0.79,
        "count": 42847,
        "area_m2": 171218
      },
      "assessment": "Healthy with uniform growth"
    },
    {
      "field_id": "F002",
      "field_name": "South 80",
      "crop_type": "Soybeans",
      "area_acres": 78.6,
      "statistics": {
        "min": 0.32,
        "max": 0.78,
        "mean": 0.62,
        "median": 0.64,
        "std": 0.13,
        "percentile_10": 0.42,
        "percentile_90": 0.75,
        "count": 79634,
        "area_m2": 318078
      },
      "assessment": "Moderate stress in portions of field"
    },
    {
      "field_id": "F003",
      "field_name": "East 60",
      "crop_type": "Corn",
      "area_acres": 58.1,
      "statistics": {
        "min": 0.38,
        "max": 0.85,
        "mean": 0.69,
        "median": 0.71,
        "std": 0.11,
        "percentile_10": 0.52,
        "percentile_90": 0.80,
        "count": 58854,
        "area_m2": 235098
      },
      "assessment": "Healthy overall with stress in northwest corner"
    }
  ]
}
```

### Step 4: Identify Underperforming Management Zones

**Request:**
```json
{
  "tool": "raster_reclassify",
  "arguments": {
    "input_raster": "/output/farm_ndvi.tif",
    "classification": {
      "method": "manual",
      "classes": [
        {
          "min": 0.0,
          "max": 0.3,
          "value": 1,
          "label": "Severe Stress",
          "action": "Immediate attention required"
        },
        {
          "min": 0.3,
          "max": 0.5,
          "value": 2,
          "label": "Moderate Stress",
          "action": "Increase irrigation/fertilizer"
        },
        {
          "min": 0.5,
          "max": 0.65,
          "value": 3,
          "label": "Below Average",
          "action": "Monitor closely"
        },
        {
          "min": 0.65,
          "max": 0.75,
          "value": 4,
          "label": "Average",
          "action": "Maintain current management"
        },
        {
          "min": 0.75,
          "max": 1.0,
          "value": 5,
          "label": "Excellent",
          "action": "Optimal growth"
        }
      ]
    },
    "output_path": "/output/management_zones.tif",
    "clip_to_fields": true
  }
}
```

**Response:**
```json
{
  "success": true,
  "output_file": "/output/management_zones.tif",
  "class_distribution": {
    "1": {
      "pixels": 1245,
      "area_acres": 3.1,
      "percentage": 1.7
    },
    "2": {
      "pixels": 8934,
      "area_acres": 22.1,
      "percentage": 12.4
    },
    "3": {
      "pixels": 23456,
      "area_acres": 58.1,
      "percentage": 32.5
    },
    "4": {
      "pixels": 28765,
      "area_acres": 71.2,
      "percentage": 39.9
    },
    "5": {
      "pixels": 9723,
      "area_acres": 24.1,
      "percentage": 13.5
    }
  },
  "total_area_acres": 178.6
}
```

### Step 5: Export Results to GeoPackage for Farm Management System

**Request:**
```json
{
  "tool": "write_file",
  "arguments": {
    "file_path": "/output/farm_analysis_results.gpkg",
    "data": {
      "type": "FeatureCollection",
      "features": []
    },
    "driver": "GPKG",
    "layer_name": "management_zones",
    "attributes": [
      "field_id",
      "field_name",
      "crop_type",
      "zone_class",
      "mean_ndvi",
      "area_acres",
      "recommended_action",
      "fertilizer_rate_lbs_acre",
      "priority"
    ]
  }
}
```

**Response:**
```json
{
  "success": true,
  "message": "File written successfully to /output/farm_analysis_results.gpkg",
  "layers": [
    {
      "name": "management_zones",
      "feature_count": 47,
      "geometry_type": "Polygon",
      "crs": "EPSG:4326"
    }
  ],
  "file_size_mb": 2.7
}
```

### Comprehensive Field Analysis Report

**Farm Summary:**
- Total area analyzed: 178.6 acres
- Crop types: Corn (100.4 ac), Soybeans (78.6 ac)
- Satellite imagery date: July 15, 2024
- Days since planting: 58-61 days
- Growth stage: V10-V12 (corn), R2 (soybeans)

**Field Performance:**

**Field F001 (North 40 - Corn):**
- Mean NDVI: 0.71 (EXCELLENT)
- Uniformity: High (std = 0.08)
- Status: Healthy, uniform growth
- Action: Continue current management
- Estimated yield: 195 bu/ac (above average)

**Field F002 (South 80 - Soybeans):**
- Mean NDVI: 0.62 (GOOD with concerns)
- Uniformity: Moderate (std = 0.13)
- Status: Variable performance with stress zones
- Problem areas: 22.1 acres showing moderate stress
- Likely causes: Drainage issues, compaction
- Action: Variable rate nitrogen, investigate drainage
- Estimated yield: 52 bu/ac (average)

**Field F003 (East 60 - Corn):**
- Mean NDVI: 0.69 (GOOD)
- Uniformity: Good (std = 0.11)
- Status: Healthy with localized stress
- Problem area: Northwest corner (6.2 acres)
- Likely cause: Nutrient deficiency or pest damage
- Action: Soil test, scout for pests
- Estimated yield: 188 bu/ac (average)

**Management Zone Recommendations:**

**Severe Stress Zones (3.1 acres, 1.7%):**
- Location: F002 low-lying area, F003 northwest corner
- Immediate action: Hand application of rescue nitrogen
- Rate: 50 lbs N/acre
- Cost: $185
- Expected recovery: 10-15 days

**Moderate Stress Zones (22.1 acres, 12.4%):**
- Location: F002 central and eastern sections
- Action: Variable rate sidedress nitrogen
- Rate: 30-40 lbs N/acre
- Cost: $883
- Also: Check soil moisture, drainage improvements

**Below Average Zones (58.1 acres, 32.5%):**
- Action: Standard sidedress application
- Rate: 20 lbs N/acre
- Cost: $464
- Monitor for improvement in 2 weeks

**Average Zones (71.2 acres, 39.9%):**
- Action: Maintain current program
- Standard rate: 15 lbs N/acre
- Cost: $427

**Excellent Zones (24.1 acres, 13.5%):**
- Action: Reduce fertilizer rate
- Rate: 0-10 lbs N/acre
- Cost savings: $145
- Prevent over-application and lodging

**Variable Rate Prescription:**

Total fertilizer needed: 4,280 lbs nitrogen
- Uniform rate would use: 5,358 lbs
- Savings: 1,078 lbs (20.1%)
- Cost savings: $647
- Environmental benefit: Reduced N runoff

**Prescription file generated:** `/output/vrt_prescription.shp`
- Compatible with John Deere, Case IH, Trimble systems
- Ready for immediate upload to spreader controller

**Follow-Up Plan:**

**Week 1-2:**
- Apply variable rate fertilizer
- Ground-truth severe stress areas
- Soil sampling in problem zones

**Week 3-4:**
- Repeat satellite imagery analysis
- Compare NDVI changes
- Assess treatment effectiveness

**Harvest:**
- Yield mapping
- Correlate with NDVI zones
- Refine management zones for next season

**Economic Impact:**
- Fertilizer cost savings: $647
- Expected yield increase: 450 bu (from stress zones)
- Additional revenue: $2,025 (at $4.50/bu)
- ROI: 313%

**Use Case Applications:**
- **Precision Agriculture:** Variable rate application mapping
- **Crop Consulting:** Field scouting prioritization
- **Farm Management:** Data-driven decision making
- **Agronomic Research:** Treatment trials and validation
- **Crop Insurance:** Documentation for claims

---

## Next Steps

- Explore the [API Reference](./API-Reference.md) for complete tool documentation
- Check [Configuration Guide](./Configuration.md) for advanced settings
- See [Troubleshooting](./Troubleshooting.md) for common issues and solutions
- Visit [Use Cases](./Use-Cases.md) for industry-specific applications
