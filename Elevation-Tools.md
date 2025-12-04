# Elevation Tools

This comprehensive guide covers all elevation and terrain analysis tools available in the GIS MCP Server, including single-point elevation lookup and elevation profile generation along paths.

## Table of Contents

- [Overview](#overview)
- [Open-Elevation Integration](#open-elevation-integration)
- [Elevation Data Sources](#elevation-data-sources)
- [FREE Tools](#free-tools)
  - [get_elevation](#get_elevation)
  - [get_elevation_profile](#get_elevation_profile)
- [Advanced Topics](#advanced-topics)
  - [DEM Accuracy Considerations](#dem-accuracy-considerations)
  - [Coordinate Order](#coordinate-order)
  - [Path Sampling Best Practices](#path-sampling-best-practices)
  - [Elevation Gain/Loss Interpretation](#elevation-gainloss-interpretation)
- [Use Cases](#use-cases)
- [Visualization Tips](#visualization-tips)

---

## Overview

The GIS MCP Server provides powerful elevation and terrain analysis capabilities through integration with Open-Elevation API. These tools enable AI agents to:

- Query elevation (altitude) for any point on Earth
- Generate elevation profiles along paths for hiking trails, cycling routes, or roads
- Analyze terrain characteristics including elevation gain, loss, and statistics
- Support infrastructure planning, outdoor recreation, and flood risk assessment

All elevation tools use high-quality Digital Elevation Model (DEM) data from SRTM (Shuttle Radar Topography Mission) and are completely **FREE** with no API key required.

---

## Open-Elevation Integration

### What is Open-Elevation?

[Open-Elevation](https://open-elevation.com) is a free, open-source elevation API that provides global terrain data. It offers:

- **Free access**: No API key or authentication required
- **Global coverage**: Worldwide elevation data
- **High quality**: SRTM and ASTER GDEM datasets
- **Batch support**: Query multiple points in a single request
- **Open source**: Self-hostable with no vendor lock-in

### Default Configuration

The server uses the public Open-Elevation instance by default:

```
Base URL: https://api.open-elevation.com
Timeout: 30 seconds
Dataset: SRTM (Shuttle Radar Topography Mission)
```

### Custom Open-Elevation Server

For production use or guaranteed availability, you can self-host Open-Elevation:

```bash
# Set environment variable
export OPEN_ELEVATION_URL=https://your-elevation-server.com
```

Or in your configuration file:

```json
{
  "open_elevation": {
    "base_url": "https://your-elevation-server.com",
    "timeout": 30.0
  }
}
```

---

## Elevation Data Sources

The elevation tools use data from multiple Digital Elevation Model (DEM) sources, primarily SRTM with ASTER GDEM filling gaps.

### SRTM (Shuttle Radar Topography Mission)

**Coverage:**
- Latitude: 60°N to 56°S
- Resolution: 30m (1 arc-second) for USA, 90m (3 arc-second) globally
- Acquisition: February 2000 via Space Shuttle

**Characteristics:**
- High accuracy: ±10-16m vertical error (90% confidence)
- Radar-based: Penetrates vegetation canopy
- Best for: Most applications worldwide
- Limitations: No coverage at high latitudes (>60°N or <56°S)

### ASTER GDEM (Advanced Spaceborne Thermal Emission and Reflection Radiometer)

**Coverage:**
- Latitude: 83°N to 83°S
- Resolution: 30m (1 arc-second)
- Acquisition: 2000-2013 via Terra satellite

**Characteristics:**
- Near-global coverage
- Optical-based: Surface elevation including tree canopy
- Best for: Filling SRTM gaps, high-latitude areas
- Limitations: Higher noise level than SRTM, artifacts in some areas

### Data Source Priority

Open-Elevation uses the following priority:

1. **SRTM** (primary): Used where available (60°N to 56°S)
2. **ASTER GDEM** (secondary): Used to fill gaps
3. **Interpolation**: Used for small data voids

---

## FREE Tools

### get_elevation

Get elevation (altitude) for a single geographic point.

#### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `lat` | float | Yes | - | Latitude of the point (-90 to 90) |
| `lon` | float | Yes | - | Longitude of the point (-180 to 180) |

#### Return Format

```json
{
  "success": true,
  "data": {
    "elevation_meters": 35.5,
    "location": {
      "lat": 48.8566,
      "lon": 2.3522
    }
  },
  "metadata": {
    "source": "open-elevation",
    "dataset": "SRTM (Shuttle Radar Topography Mission)"
  },
  "error": null
}
```

#### Response Fields

**data.elevation_meters** (float): Elevation above sea level in meters
- Positive values: Above sea level
- Negative values: Below sea level (e.g., Dead Sea, Death Valley)
- Rounded to 2 decimal places

**data.location** (object): Queried point coordinates
- `lat` (float): Latitude of the point
- `lon` (float): Longitude of the point

**metadata** (object): Data source information
- `source` (string): Always "open-elevation"
- `dataset` (string): DEM dataset used (SRTM)

#### Example Usage

**City Elevation:**

```json
{
  "lat": 48.8566,
  "lon": 2.3522
}
```

Response: `35.5 meters` (Paris, France)

**Mountain Peak:**

```json
{
  "lat": 45.8326,
  "lon": 6.8652
}
```

Response: `4808.0 meters` (Mont Blanc summit)

**Below Sea Level:**

```json
{
  "lat": 31.5,
  "lon": 35.5
}
```

Response: `-400.0 meters` (Dead Sea area)

**Coastal Location:**

```json
{
  "lat": 40.7580,
  "lon": -73.9855
}
```

Response: `10.2 meters` (Manhattan, New York)

#### Use Cases

**Building Site Analysis:**
Determine ground elevation for construction planning.

```
Query: Building location coordinates
Returns: Base elevation for foundation design
Use: Calculate cut/fill requirements
```

**Flood Risk Assessment:**
Check if property is within flood-prone elevation zones.

```
Query: Property location
Returns: Ground elevation
Use: Compare against flood plain elevation (e.g., 100-year flood level)
```

**Radio Tower Planning:**
Calculate line-of-sight for radio/cell tower placement.

```
Query: Tower location + target location
Returns: Base elevations
Use: Calculate required tower height for line-of-sight
```

---

### get_elevation_profile

Get elevation values along a path defined by multiple coordinates, with statistics including elevation gain, loss, and distance.

#### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `coordinates` | array | Yes | - | Array of [lon, lat] coordinate pairs (2-100 points) |

**Coordinate Format:** `[longitude, latitude]` (GeoJSON order)

**Constraints:**
- Minimum: 2 points (start and end)
- Maximum: 100 points per request
- Order: Points define path from start to end

#### Return Format

```json
{
  "success": true,
  "data": {
    "profile": [
      {
        "index": 0,
        "location": {
          "lat": 48.8566,
          "lon": 2.3522
        },
        "elevation_meters": 35.5
      },
      {
        "index": 1,
        "location": {
          "lat": 48.8606,
          "lon": 2.3376
        },
        "elevation_meters": 67.8
      },
      {
        "index": 2,
        "location": {
          "lat": 48.8584,
          "lon": 2.2945
        },
        "elevation_meters": 30.0
      }
    ],
    "statistics": {
      "min_elevation_meters": 30.0,
      "max_elevation_meters": 67.8,
      "elevation_gain_meters": 37.8,
      "avg_elevation_meters": 44.43
    },
    "total_points": 3
  },
  "metadata": {
    "source": "open-elevation",
    "dataset": "SRTM (Shuttle Radar Topography Mission)"
  },
  "error": null
}
```

#### Response Fields

**data.profile** (array): Elevation at each point along the path
- `index` (int): Point index in the path (0-based)
- `location` (object): Coordinate location
  - `lat` (float): Latitude
  - `lon` (float): Longitude
- `elevation_meters` (float): Elevation at this point (null if unavailable)

**data.statistics** (object): Elevation statistics for the entire path
- `min_elevation_meters` (float): Lowest point elevation
- `max_elevation_meters` (float): Highest point elevation
- `elevation_gain_meters` (float): Total elevation gain (max - min)
- `avg_elevation_meters` (float): Average elevation across all points

**data.total_points** (int): Number of points in the profile

**metadata** (object): Data source information
- `source` (string): Always "open-elevation"
- `dataset` (string): DEM dataset used

#### Example Usage

**Hiking Trail Profile:**

```json
{
  "coordinates": [
    [2.3522, 48.8566],
    [2.3600, 48.8590],
    [2.3680, 48.8610],
    [2.3750, 48.8620],
    [2.3820, 48.8630]
  ]
}
```

**Cycling Route Analysis:**

```json
{
  "coordinates": [
    [-122.4194, 37.7749],
    [-122.4084, 37.7849],
    [-122.4000, 37.7950],
    [-122.3900, 37.8050],
    [-122.3800, 37.8100]
  ]
}
```

**Road Construction Planning:**

```json
{
  "coordinates": [
    [10.0, 45.0],
    [10.1, 45.1],
    [10.2, 45.2],
    [10.3, 45.3],
    [10.4, 45.4],
    [10.5, 45.5]
  ]
}
```

#### Use Cases

**Trail Difficulty Assessment:**
Calculate elevation gain to classify hiking trail difficulty.

```
Input: Trail waypoints
Returns: Elevation profile with gain/loss
Use: Classify as easy (<300m gain), moderate (300-600m), hard (>600m)
```

**Cycling Route Planning:**
Identify challenging climbs and descents along bike routes.

```
Input: Proposed cycling route
Returns: Elevation profile
Use: Estimate cycling time, plan rest stops at peaks
```

**Pipeline and Road Design:**
Analyze terrain for infrastructure planning.

```
Input: Proposed road/pipeline alignment
Returns: Elevation profile
Use: Calculate cut/fill volumes, identify bridge locations
```

**Flood Risk Analysis:**
Map low-lying areas along waterways.

```
Input: River or coast coordinates
Returns: Elevation profile
Use: Identify areas below flood threshold elevation
```

---

## Advanced Topics

### DEM Accuracy Considerations

Understanding elevation data accuracy is crucial for proper application and interpretation.

#### Vertical Accuracy

**SRTM Accuracy:**
- **Absolute accuracy**: ±16m (90% confidence level)
- **Relative accuracy**: ±10m (90% confidence level)
- **Best case**: ±5-7m in flat, open terrain
- **Worst case**: ±20-30m in mountainous, vegetated areas

**ASTER GDEM Accuracy:**
- **Absolute accuracy**: ±17m (95% confidence level)
- **Best case**: ±8-12m in clear terrain
- **Worst case**: ±30-50m with artifacts

#### Factors Affecting Accuracy

**Terrain Type:**

| Terrain | Typical Error | Notes |
|---------|---------------|-------|
| Flat plains | ±5-10m | Best accuracy |
| Rolling hills | ±10-15m | Good accuracy |
| Mountains | ±15-25m | Moderate accuracy |
| Dense forest | ±20-30m | Vegetation interference |
| Urban areas | ±15-30m | Building interference |
| Steep slopes | ±20-35m | Radar/optical limitations |

**Vegetation:**
- SRTM penetrates canopy somewhat (C-band radar)
- ASTER measures tree canopy top (optical)
- Dense forest can add 10-20m error
- Expect higher elevations in forested areas

**Data Voids:**
- Small voids interpolated from surrounding data
- Large voids (water bodies, steep terrain) may have artifacts
- Antarctica has limited SRTM coverage

**Resolution:**
- 30m resolution: Point represents ~900m² area average
- May miss narrow valleys or sharp peaks
- Better suited for regional analysis than point-specific

#### Accuracy Guidelines

**Acceptable Use Cases:**
- ✅ Regional terrain analysis
- ✅ Trail planning and hiking routes
- ✅ Preliminary site analysis
- ✅ Flood risk screening
- ✅ Viewshed analysis
- ✅ Relative elevation comparisons

**Requires Higher Accuracy:**
- ❌ Precise surveying (use GPS/LIDAR)
- ❌ Legal boundary determinations
- ❌ Final engineering design
- ❌ Aircraft navigation
- ❌ High-precision flood modeling

#### Error Mitigation

**Multiple Points:**
Average elevation from nearby points to reduce random error:

```python
# Query 5 points in 50m radius
points = generate_circle_points(center_lat, center_lon, radius=50, count=5)
elevations = [get_elevation(pt.lat, pt.lon) for pt in points]
avg_elevation = sum(elevations) / len(elevations)
# Reduces random error by ~50%
```

**Cross-Validation:**
Compare with known benchmarks when available:

```python
# Check against surveyed benchmark
surveyed_elevation = 234.5  # meters (from survey marker)
dem_elevation = get_elevation(lat, lon)  # 241.2 meters
error = dem_elevation - surveyed_elevation  # +6.7 meters
# Apply correction to nearby points if needed
```

---

### Coordinate Order

**CRITICAL:** GeoJSON and the elevation profile tool use `[longitude, latitude]` order, **NOT** `[latitude, longitude]`.

#### Correct Usage

```json
{
  "coordinates": [
    [2.3522, 48.8566],
    [2.3600, 48.8590]
  ]
}
```

This is `[lon, lat]` = `[2.3522°E, 48.8566°N]` (Paris)

#### Incorrect Usage

```json
{
  "coordinates": [
    [48.8566, 2.3522],
    [48.8590, 2.3600]
  ]
}
```

This would query `[48.8566°E, 2.3522°N]` which is in Kazakhstan, not Paris!

#### Memory Aid

**GeoJSON = X, Y = Longitude, Latitude**

- **X-axis**: East-West = Longitude (-180 to +180)
- **Y-axis**: North-South = Latitude (-90 to +90)
- **GeoJSON**: Always [X, Y] = [Lon, Lat]

**GPS/Casual = Latitude, Longitude**

Most people say "48.8566°N, 2.3522°E" (lat, lon), but GeoJSON reverses this!

#### Validation

Check your coordinates:

```python
# Valid longitude: -180 to +180
# Valid latitude: -90 to +90

def validate_geojson_coord(coord):
    lon, lat = coord
    if not (-180 <= lon <= 180):
        raise ValueError(f"Invalid longitude: {lon}")
    if not (-90 <= lat <= 90):
        raise ValueError(f"Invalid latitude: {lat}")
    return True
```

---

### Path Sampling Best Practices

The quality of elevation profiles depends on appropriate sampling of the path.

#### Sampling Density

**Too Few Points:**
- Misses terrain details
- Smooth profile hides climbs/descents
- Inaccurate elevation gain calculation

**Too Many Points:**
- Hits 100-point API limit
- Slower response
- No additional accuracy (limited by 30m DEM resolution)

**Optimal Density:**

| Path Type | Recommended Spacing | Example |
|-----------|---------------------|---------|
| Flat terrain | 200-500m | Roads, flat trails |
| Rolling hills | 100-200m | Moderate trails |
| Mountains | 50-100m | Steep trails, passes |
| Urban | 100-150m | City streets |

#### Calculating Sample Points

**Distance-Based Sampling:**

```python
def sample_path_by_distance(path_coords, sample_distance_m=100):
    """Sample path at regular distance intervals."""
    samples = [path_coords[0]]  # Start point

    for i in range(len(path_coords) - 1):
        start = path_coords[i]
        end = path_coords[i + 1]
        segment_dist = calculate_distance(start, end)

        # Number of samples needed for this segment
        num_samples = int(segment_dist / sample_distance_m)

        for j in range(1, num_samples + 1):
            # Interpolate point along segment
            fraction = j / (num_samples + 1)
            sample = interpolate_point(start, end, fraction)
            samples.append(sample)

    samples.append(path_coords[-1])  # End point
    return samples[:100]  # Limit to API max
```

**Simplify Before Sampling:**

For complex paths (e.g., GPS tracks with 1000+ points):

```python
from shapely.geometry import LineString

# Original path with 1000 points
original_line = LineString(path_coords)

# Simplify to ~30 points using Douglas-Peucker
simplified_line = original_line.simplify(tolerance=0.0001)

# Sample the simplified line
coords = list(simplified_line.coords)
elevation_profile = get_elevation_profile(coords)
```

#### Key Points to Include

Always include these critical points in your samples:

1. **Start and end points**: Required
2. **Known peaks**: Mountain summits, high points
3. **Trailheads**: Where trails begin/intersect
4. **Passes**: Saddles, cols, mountain passes
5. **Stream crossings**: Valley bottoms
6. **Switchbacks**: Tight curves on steep terrain

**Example:**

```python
# Hike planning: Sample at key features
samples = [
    [lon_start, lat_start],      # Trailhead (0m)
    [lon_stream, lat_stream],    # Stream crossing (1.2km)
    [lon_switch, lat_switch],    # Switchback start (2.5km)
    [lon_peak, lat_peak],        # Summit (4.8km)
    [lon_end, lat_end]           # Return to trailhead (9.6km)
]
# Add intermediate points for smooth profile
```

---

### Elevation Gain/Loss Interpretation

Understanding how to interpret elevation statistics for different applications.

#### Definitions

**Elevation Gain:**
- Total upward vertical distance climbed
- Sum of all positive elevation changes
- Critical for hiking difficulty assessment

**Elevation Loss:**
- Total downward vertical distance descended
- Sum of all negative elevation changes
- Important for descent time estimates

**Net Elevation Change:**
- Final elevation - Starting elevation
- Can be positive (net gain) or negative (net loss)
- Zero for loops/round trips

#### Calculation Methods

The `get_elevation_profile` tool currently returns:
- `elevation_gain_meters`: Simple max - min (not cumulative)

**Note:** This is a simplified calculation. For true cumulative gain/loss, you need to sum changes between consecutive points.

**Cumulative Gain/Loss Calculation:**

```python
def calculate_cumulative_elevation_changes(profile):
    """Calculate true cumulative elevation gain and loss."""
    elevations = [pt['elevation_meters'] for pt in profile if pt['elevation_meters'] is not None]

    total_gain = 0
    total_loss = 0

    for i in range(1, len(elevations)):
        change = elevations[i] - elevations[i-1]
        if change > 0:
            total_gain += change
        else:
            total_loss += abs(change)

    return {
        'total_gain_meters': round(total_gain, 2),
        'total_loss_meters': round(total_loss, 2),
        'net_change_meters': round(elevations[-1] - elevations[0], 2)
    }

# Example usage
profile = get_elevation_profile(coordinates)['data']['profile']
changes = calculate_cumulative_elevation_changes(profile)

print(f"Total climb: {changes['total_gain_meters']}m")
print(f"Total descent: {changes['total_loss_meters']}m")
print(f"Net change: {changes['net_change_meters']}m")
```

#### Example Calculations

**Out-and-Back Hike:**

```
Trailhead: 1000m
Peak: 1500m
Return: 1000m

Simple gain (max-min): 500m ❌ Incomplete
Cumulative gain: 500m (up) ✓
Cumulative loss: 500m (down) ✓
Net change: 0m (same start/end) ✓
```

**Traverse with Multiple Peaks:**

```
Start: 800m
Peak 1: 1200m (+400m)
Saddle: 1000m (-200m)
Peak 2: 1400m (+400m)
End: 600m (-800m)

Simple gain (max-min): 600m (1400-800) ❌ Incomplete
Cumulative gain: 800m (400+400) ✓
Cumulative loss: 1000m (200+800) ✓
Net change: -200m (800-600) ✓
```

#### Hiking Time Estimation

Use elevation gain to estimate hiking time:

**Naismith's Rule:**
- 3-4 km/h on flat ground
- Add 1 hour per 600m elevation gain
- Add 1 hour per 1000m elevation loss (on steep descents)

```python
def estimate_hiking_time(distance_km, elevation_gain_m, elevation_loss_m):
    """Estimate hiking time using modified Naismith's rule."""
    # Base time for distance (3.5 km/h)
    flat_time_hours = distance_km / 3.5

    # Time for elevation gain (600m/hour)
    gain_time_hours = elevation_gain_m / 600

    # Time for steep descents (1000m/hour penalty)
    loss_time_hours = max(0, (elevation_loss_m - 300)) / 1000

    total_hours = flat_time_hours + gain_time_hours + loss_time_hours

    # Add 10% for breaks
    total_with_breaks = total_hours * 1.1

    return {
        'total_hours': round(total_with_breaks, 2),
        'formatted': f"{int(total_with_breaks)}h {int((total_with_breaks % 1) * 60)}min"
    }

# Example: 12km hike, 800m gain, 200m loss
time = estimate_hiking_time(12, 800, 200)
print(f"Estimated time: {time['formatted']}")  # ~5h 30min
```

#### Difficulty Classification

**Hiking Trail Difficulty:**

| Class | Elevation Gain | Distance | Example |
|-------|----------------|----------|---------|
| Easy | <300m | <8km | Nature walks, family trails |
| Moderate | 300-600m | 8-15km | Day hikes, fit beginners |
| Difficult | 600-1000m | 15-20km | Experienced hikers |
| Strenuous | >1000m | >20km | Mountain peaks, long trails |

**Cycling Difficulty:**

| Class | Elevation Gain per km | Average Grade | Example |
|-------|----------------------|---------------|---------|
| Flat | <10m/km | <1% | City rides, bike paths |
| Rolling | 10-20m/km | 1-2% | Recreational routes |
| Hilly | 20-40m/km | 2-4% | Training rides |
| Mountainous | >40m/km | >4% | Mountain passes, racing |

```python
def classify_trail_difficulty(distance_km, elevation_gain_m):
    """Classify trail difficulty."""
    gain_per_km = elevation_gain_m / distance_km if distance_km > 0 else 0

    if elevation_gain_m < 300:
        return "Easy"
    elif elevation_gain_m < 600:
        return "Moderate" if distance_km < 15 else "Difficult"
    elif elevation_gain_m < 1000:
        return "Difficult"
    else:
        return "Strenuous"

# Example
difficulty = classify_trail_difficulty(12, 750)  # "Difficult"
```

---

## Use Cases

### Hiking Trail Analysis

**Scenario:** Outdoor recreation app providing trail information and difficulty ratings.

**Solution:**

```python
# Get elevation profile for trail
trail_coords = load_trail_gpx("mountain_trail.gpx")
profile = get_elevation_profile(trail_coords)

# Calculate cumulative stats
changes = calculate_cumulative_elevation_changes(profile['data']['profile'])

# Estimate hiking time
distance_km = calculate_trail_distance(trail_coords)
time = estimate_hiking_time(
    distance_km,
    changes['total_gain_meters'],
    changes['total_loss_meters']
)

# Classify difficulty
difficulty = classify_trail_difficulty(distance_km, changes['total_gain_meters'])

# Display to user
print(f"Trail: {trail_name}")
print(f"Distance: {distance_km} km")
print(f"Elevation Gain: {changes['total_gain_meters']} m")
print(f"Estimated Time: {time['formatted']}")
print(f"Difficulty: {difficulty}")
```

**Benefits:**
- Accurate difficulty ratings
- Realistic time estimates
- Better trip planning
- Safer hiking experiences

---

### Cycling Route Planning

**Scenario:** Cycling app optimizing routes to avoid steep climbs or find training routes with specific elevation gain.

**Solution:**

```python
# Compare multiple route options
routes = [route_a, route_b, route_c]
best_route = None
min_elevation_gain = float('inf')

for route in routes:
    profile = get_elevation_profile(route['coordinates'])
    changes = calculate_cumulative_elevation_changes(profile['data']['profile'])

    # Find flattest route (or hilliest for training)
    if changes['total_gain_meters'] < min_elevation_gain:
        min_elevation_gain = changes['total_gain_meters']
        best_route = route

print(f"Recommended route: {best_route['name']}")
print(f"Total climb: {min_elevation_gain} m")

# Or find training route with specific elevation target
target_gain = 1000  # meters
training_route = find_route_with_elevation(target_gain, tolerance=100)
```

**Benefits:**
- Route options for different fitness levels
- Training routes with specific climb targets
- Avoid surprises (hidden climbs)
- Accurate energy/time estimates

---

### Infrastructure Planning

**Scenario:** Civil engineering firm planning new road alignment through mountainous terrain.

**Solution:**

```python
# Proposed road alignment
alignment_coords = [
    [lon1, lat1],  # Start
    [lon2, lat2],  # Control point 1
    [lon3, lat3],  # Control point 2
    [lon4, lat4]   # End
]

# Sample every 50m for detailed profile
detailed_coords = sample_path_by_distance(alignment_coords, 50)
profile = get_elevation_profile(detailed_coords)

# Calculate cut/fill volumes
for i, point in enumerate(profile['data']['profile']):
    design_elevation = calculate_design_grade(i)  # Target road elevation
    ground_elevation = point['elevation_meters']

    if design_elevation > ground_elevation:
        fill_volume = calculate_fill(design_elevation - ground_elevation)
    else:
        cut_volume = calculate_cut(ground_elevation - design_elevation)

# Identify steep sections requiring bridges/retaining walls
steep_sections = find_steep_sections(profile, max_grade=8)  # 8% max grade
```

**Benefits:**
- Estimate earthwork volumes
- Identify bridge/tunnel locations
- Minimize cut/fill balance
- Optimize construction costs

---

### Flood Risk Assessment

**Scenario:** Insurance company assessing flood risk for properties near rivers or coastlines.

**Solution:**

```python
# Get elevation for property location
property_elevation = get_elevation(property_lat, property_lon)['data']['elevation_meters']

# Define flood risk levels
flood_plain_100yr = 12.5  # meters (100-year flood elevation)
flood_plain_500yr = 15.0  # meters (500-year flood elevation)

if property_elevation < flood_plain_100yr:
    risk = "High Risk - 100-year flood zone"
    insurance_rate = "High"
elif property_elevation < flood_plain_500yr:
    risk = "Moderate Risk - 500-year flood zone"
    insurance_rate = "Moderate"
else:
    risk = "Low Risk - Above flood zones"
    insurance_rate = "Standard"

# Generate elevation profile along nearby river
river_coords = load_river_path(property_location, radius_km=5)
river_profile = get_elevation_profile(river_coords)

# Find low-lying areas vulnerable to flooding
vulnerable_points = [
    p for p in river_profile['data']['profile']
    if p['elevation_meters'] < flood_plain_100yr
]
```

**Benefits:**
- Accurate flood risk classification
- Data-driven insurance rates
- Identify vulnerable properties
- Support evacuation planning

---

### Line-of-Sight Analysis

**Scenario:** Telecommunications company planning cell tower placement for optimal coverage.

**Solution:**

```python
# Tower location and target coverage area
tower_lat, tower_lon = 48.8566, 2.3522
tower_height = 50  # meters

# Check line-of-sight to target location
target_lat, target_lon = 48.9000, 2.4000

# Get elevations
tower_ground = get_elevation(tower_lat, tower_lon)['data']['elevation_meters']
target_ground = get_elevation(target_lat, target_lon)['data']['elevation_meters']

# Get terrain profile between tower and target
path = generate_line(tower_lon, tower_lat, target_lon, target_lat, num_points=50)
profile = get_elevation_profile(path)

# Check if any terrain blocks line-of-sight
tower_top = tower_ground + tower_height
target_height = target_ground + 2  # 2m antenna height

has_line_of_sight = check_clearance(
    profile['data']['profile'],
    tower_top,
    target_height,
    min_clearance=20  # 20m Fresnel zone clearance
)

if has_line_of_sight:
    print("Clear line-of-sight - good coverage")
else:
    print("Terrain obstruction - consider taller tower or different location")
```

**Benefits:**
- Optimize tower placement
- Predict coverage areas
- Minimize number of towers needed
- Calculate required tower heights

---

## Visualization Tips

### Elevation Profile Chart

**Chart.js Example:**

```javascript
// Process elevation profile data
const profileData = response.data.profile;
const labels = profileData.map((p, i) => `Point ${i + 1}`);
const elevations = profileData.map(p => p.elevation_meters);

// Create elevation profile chart
const ctx = document.getElementById('elevationChart').getContext('2d');
const chart = new Chart(ctx, {
  type: 'line',
  data: {
    labels: labels,
    datasets: [{
      label: 'Elevation (m)',
      data: elevations,
      borderColor: '#3388ff',
      backgroundColor: 'rgba(51, 136, 255, 0.1)',
      fill: true,
      tension: 0.4
    }]
  },
  options: {
    responsive: true,
    scales: {
      y: {
        title: {
          display: true,
          text: 'Elevation (meters)'
        },
        beginAtZero: false
      },
      x: {
        title: {
          display: true,
          text: 'Distance along path'
        }
      }
    },
    plugins: {
      title: {
        display: true,
        text: 'Elevation Profile'
      },
      tooltip: {
        callbacks: {
          label: function(context) {
            return `Elevation: ${context.parsed.y} m`;
          }
        }
      }
    }
  }
});
```

**D3.js Advanced Profile:**

```javascript
// Calculate distances between points for x-axis
let cumulativeDistance = 0;
const profileWithDistance = profileData.map((point, i) => {
  if (i > 0) {
    const dist = calculateDistance(
      profileData[i-1].location,
      point.location
    );
    cumulativeDistance += dist;
  }
  return {
    distance_km: cumulativeDistance / 1000,
    elevation_m: point.elevation_meters
  };
});

// Create area chart with D3
const svg = d3.select("#elevation-profile")
  .append("svg")
  .attr("width", 800)
  .attr("height", 400);

const xScale = d3.scaleLinear()
  .domain([0, d3.max(profileWithDistance, d => d.distance_km)])
  .range([50, 750]);

const yScale = d3.scaleLinear()
  .domain([
    d3.min(profileWithDistance, d => d.elevation_m) - 50,
    d3.max(profileWithDistance, d => d.elevation_m) + 50
  ])
  .range([350, 50]);

// Draw area
const area = d3.area()
  .x(d => xScale(d.distance_km))
  .y0(350)
  .y1(d => yScale(d.elevation_m))
  .curve(d3.curveMonotoneX);

svg.append("path")
  .datum(profileWithDistance)
  .attr("fill", "rgba(51, 136, 255, 0.3)")
  .attr("stroke", "#3388ff")
  .attr("stroke-width", 2)
  .attr("d", area);

// Add axes
svg.append("g")
  .attr("transform", "translate(0, 350)")
  .call(d3.axisBottom(xScale));

svg.append("g")
  .attr("transform", "translate(50, 0)")
  .call(d3.axisLeft(yScale));
```

### 3D Terrain Visualization

**Mapbox GL JS with Terrain:**

```javascript
map.on('load', () => {
  // Add terrain source
  map.addSource('mapbox-dem', {
    type: 'raster-dem',
    url: 'mapbox://mapbox.terrain-rgb',
    tileSize: 512,
    maxzoom: 14
  });

  // Add terrain layer for 3D effect
  map.setTerrain({ source: 'mapbox-dem', exaggeration: 1.5 });

  // Add sky layer
  map.addLayer({
    id: 'sky',
    type: 'sky',
    paint: {
      'sky-type': 'atmosphere',
      'sky-atmosphere-sun': [0.0, 0.0],
      'sky-atmosphere-sun-intensity': 15
    }
  });

  // Draw elevation profile path on map
  map.addSource('elevation-path', {
    type: 'geojson',
    data: {
      type: 'Feature',
      geometry: {
        type: 'LineString',
        coordinates: profileData.map(p => [p.location.lon, p.location.lat])
      }
    }
  });

  map.addLayer({
    id: 'elevation-path-layer',
    type: 'line',
    source: 'elevation-path',
    paint: {
      'line-color': '#ff0000',
      'line-width': 4
    }
  });
});
```

### Interactive Elevation Tooltip

**Leaflet with Elevation Hover:**

```javascript
// Add elevation markers
const elevationMarkers = profileData.map((point, index) => {
  const marker = L.circleMarker(
    [point.location.lat, point.location.lon],
    {
      radius: 4,
      color: '#3388ff',
      fillColor: '#ffffff',
      fillOpacity: 1,
      weight: 2
    }
  ).addTo(map);

  // Tooltip with elevation info
  marker.bindTooltip(`
    <strong>Point ${index + 1}</strong><br>
    Elevation: ${point.elevation_meters} m<br>
    Lat: ${point.location.lat.toFixed(4)}<br>
    Lon: ${point.location.lon.toFixed(4)}
  `);

  // Sync with chart
  marker.on('mouseover', () => {
    highlightChartPoint(index);
  });

  return marker;
});
```

### Statistics Display

**HTML Summary Card:**

```html
<div class="elevation-stats">
  <h3>Elevation Statistics</h3>

  <div class="stat-row">
    <span class="stat-label">Minimum Elevation:</span>
    <span class="stat-value">{min_elevation_meters} m</span>
  </div>

  <div class="stat-row">
    <span class="stat-label">Maximum Elevation:</span>
    <span class="stat-value">{max_elevation_meters} m</span>
  </div>

  <div class="stat-row">
    <span class="stat-label">Elevation Gain:</span>
    <span class="stat-value highlight">{elevation_gain_meters} m ↑</span>
  </div>

  <div class="stat-row">
    <span class="stat-label">Average Elevation:</span>
    <span class="stat-value">{avg_elevation_meters} m</span>
  </div>

  <div class="stat-row">
    <span class="stat-label">Total Distance:</span>
    <span class="stat-value">{total_distance_km} km</span>
  </div>
</div>
```

**CSS Styling:**

```css
.elevation-stats {
  background: white;
  border-radius: 8px;
  padding: 20px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}

.stat-row {
  display: flex;
  justify-content: space-between;
  padding: 10px 0;
  border-bottom: 1px solid #eee;
}

.stat-label {
  font-weight: 500;
  color: #666;
}

.stat-value {
  font-weight: 600;
  color: #333;
}

.stat-value.highlight {
  color: #3388ff;
  font-size: 1.1em;
}
```

---

## Additional Resources

### Documentation

- **Open-Elevation API**: [https://open-elevation.com](https://open-elevation.com)
- **SRTM Documentation**: [https://www2.jpl.nasa.gov/srtm/](https://www2.jpl.nasa.gov/srtm/)
- **ASTER GDEM**: [https://asterweb.jpl.nasa.gov/gdem.asp](https://asterweb.jpl.nasa.gov/gdem.asp)

### Data Sources

- **NASA Earthdata**: [https://earthdata.nasa.gov](https://earthdata.nasa.gov)
- **USGS Earth Explorer**: [https://earthexplorer.usgs.gov](https://earthexplorer.usgs.gov)
- **OpenTopography**: [https://opentopography.org](https://opentopography.org)

### Alternative Elevation APIs

- **Mapbox Tilequery**: High-resolution terrain data (commercial)
- **Google Elevation API**: Global coverage (requires API key)
- **Open-Meteo Elevation**: Free API with high-resolution options

### Related Tools

- [[Routing-Tools]] - Calculate routes along paths for hiking/cycling
- [[Geometry-Tools]] - Calculate distances and analyze terrain geometry
- [[Visualization-Tools]] - Create elevation maps and 3D terrain views

---

*Last Updated: December 4, 2025*
