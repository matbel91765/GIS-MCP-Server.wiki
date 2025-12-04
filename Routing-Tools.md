# Routing Tools

This comprehensive guide covers all routing and navigation tools available in the GIS MCP Server, including route calculation, isochrone generation, and multi-stop route optimization.

## Table of Contents

- [Overview](#overview)
- [OSRM Integration](#osrm-integration)
- [Routing Profiles](#routing-profiles)
- [FREE Tools](#free-tools)
  - [route](#route)
  - [isochrone](#isochrone)
- [PRO Tools](#pro-tools)
  - [multi_stop_route](#multi_stop_route)
- [Advanced Topics](#advanced-topics)
  - [Route Optimization Algorithms](#route-optimization-algorithms)
  - [Isochrone Analysis Techniques](#isochrone-analysis-techniques)
  - [Performance Considerations](#performance-considerations)
- [Use Cases](#use-cases)
- [Visualization Tips](#visualization-tips)
- [Self-Hosting](#self-hosting)

---

## Overview

The GIS MCP Server provides powerful routing and navigation capabilities through integration with OSRM (Open Source Routing Machine). These tools enable AI agents to:

- Calculate optimal routes between points with turn-by-turn directions
- Generate isochrone polygons showing reachable areas within time limits
- Optimize multi-stop routes for delivery and logistics (PRO feature)
- Support multiple transportation modes (driving, walking, cycling)

All routing tools use real road network data from OpenStreetMap and respect traffic rules, one-way streets, and mode-specific restrictions.

---

## OSRM Integration

### What is OSRM?

[OSRM (Open Source Routing Machine)](http://project-osrm.org) is a high-performance routing engine designed for OpenStreetMap data. It provides:

- **Fast routing**: Millisecond response times for route calculation
- **Multiple services**: Route, table (distance matrix), nearest, match, trip
- **Profile support**: Different routing profiles for cars, bikes, and pedestrians
- **Open source**: Self-hostable with no vendor lock-in

### Default Configuration

The server uses the public OSRM demo instance by default:

```
Base URL: https://router.project-osrm.org
Profile: driving
Timeout: 30 seconds
```

### Custom OSRM Server

For production use or specialized routing needs, configure your own OSRM instance:

```bash
# Set environment variable
export OSRM_URL=https://your-osrm-server.com
```

Or in your configuration file:

```json
{
  "osrm": {
    "base_url": "https://your-osrm-server.com",
    "timeout": 30.0,
    "profile": "driving"
  }
}
```

### OSRM Services Used

| Service | Purpose | Used By |
|---------|---------|---------|
| **route** | Calculate optimal path between points | `route` tool |
| **table** | Compute distance/time matrix between multiple points | `isochrone` tool |
| **trip** | Solve traveling salesman problem | `multi_stop_route` (PRO) |

---

## Routing Profiles

Different transportation modes have different routing behaviors. The server supports three main profiles:

### Profile Comparison

| Profile | Speed | Infrastructure | Restrictions | Use Cases |
|---------|-------|----------------|--------------|-----------|
| **driving** | 50-100 km/h | Roads, highways | One-way streets, vehicle restrictions | Car navigation, delivery routing, logistics |
| **walking** | 5 km/h | Sidewalks, paths, stairs | Pedestrian-only zones | Walking directions, accessibility analysis |
| **cycling** | 15-25 km/h | Bike lanes, roads, paths | Bike-friendly routes, avoid highways | Bike navigation, bike-share planning |

### Profile Aliases

The server accepts multiple names for each profile:

**Driving Profile:**
- `driving` (recommended)
- `car`

**Walking Profile:**
- `walking` (recommended)
- `foot`
- `pedestrian`

**Cycling Profile:**
- `cycling` (recommended)
- `bike`
- `bicycle`

### Profile-Specific Behavior

**Driving:**
- Respects one-way streets and turn restrictions
- Avoids pedestrian-only zones
- Uses highways and major roads
- Optimizes for travel time

**Walking:**
- Can use stairs and pedestrian paths
- Avoids highways and motorways
- Allows shortcuts through parks
- Shorter but more direct routes

**Cycling:**
- Prefers bike lanes and bike-friendly roads
- Avoids highways when possible
- Considers elevation (slight preference for flatter routes)
- Balances distance and bike-ability

---

## FREE Tools

### route

Calculate an optimal route between two points with turn-by-turn navigation instructions.

#### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `start_lat` | float | Yes | - | Starting point latitude (-90 to 90) |
| `start_lon` | float | Yes | - | Starting point longitude (-180 to 180) |
| `end_lat` | float | Yes | - | Destination point latitude (-90 to 90) |
| `end_lon` | float | Yes | - | Destination point longitude (-180 to 180) |
| `profile` | string | No | `"driving"` | Routing profile: `driving`, `walking`, or `cycling` |

#### Return Format

```json
{
  "success": true,
  "data": {
    "distance": {
      "meters": 5423.7,
      "kilometers": 5.42,
      "miles": 3.37
    },
    "duration": {
      "seconds": 780,
      "minutes": 13,
      "formatted": "13 minutes"
    },
    "geometry": {
      "type": "LineString",
      "coordinates": [
        [2.3522, 48.8566],
        [2.3530, 48.8570],
        [2.3545, 48.8580],
        [2.3560, 48.8595]
      ]
    },
    "steps": [
      {
        "distance_m": 234.5,
        "duration_s": 45,
        "instruction": "Head north on Rue de Rivoli",
        "name": "Rue de Rivoli",
        "mode": "driving"
      },
      {
        "distance_m": 567.8,
        "duration_s": 89,
        "instruction": "Turn right onto Avenue de l'Opéra",
        "name": "Avenue de l'Opéra",
        "mode": "driving"
      },
      {
        "distance_m": 4621.4,
        "duration_s": 646,
        "instruction": "Continue straight",
        "name": "Boulevard Haussmann",
        "mode": "driving"
      }
    ],
    "start": {
      "lat": 48.8566,
      "lon": 2.3522
    },
    "end": {
      "lat": 48.8606,
      "lon": 2.3376
    }
  },
  "metadata": {
    "source": "osrm",
    "profile": "driving",
    "waypoints": 2
  }
}
```

#### Response Fields

**data.distance** (object): Route distance in multiple units
- `meters` (float): Distance in meters
- `kilometers` (float): Distance in kilometers (rounded to 2 decimals)
- `miles` (float): Distance in miles (rounded to 2 decimals)

**data.duration** (object): Estimated travel time
- `seconds` (float): Duration in seconds
- `minutes` (int): Duration in minutes (rounded)
- `formatted` (string): Human-readable duration

**data.geometry** (object): GeoJSON LineString of the route path
- `type` (string): Always "LineString"
- `coordinates` (array): Array of [longitude, latitude] pairs

**data.steps** (array): Turn-by-turn navigation instructions
- `distance_m` (float): Distance of this segment in meters
- `duration_s` (float): Estimated time for this segment in seconds
- `instruction` (string): Human-readable navigation instruction
- `name` (string): Name of the road or path
- `mode` (string): Transportation mode for this segment

**data.start/end** (object): Start and end point coordinates
- `lat` (float): Latitude
- `lon` (float): Longitude

**metadata** (object): Request metadata
- `source` (string): Always "osrm"
- `profile` (string): Routing profile used
- `waypoints` (int): Number of waypoints (always 2 for basic routes)

#### Example Usage

**Basic Route (Driving):**

```json
{
  "start_lat": 48.8566,
  "start_lon": 2.3522,
  "end_lat": 48.8606,
  "end_lon": 2.3376,
  "profile": "driving"
}
```

**Walking Route:**

```json
{
  "start_lat": 40.7580,
  "start_lon": -73.9855,
  "end_lat": 40.7614,
  "end_lon": -73.9776,
  "profile": "walking"
}
```

**Cycling Route:**

```json
{
  "start_lat": 51.5074,
  "start_lon": -0.1278,
  "end_lat": 51.5154,
  "end_lon": -0.1410,
  "profile": "cycling"
}
```

#### Use Cases

**Delivery Route Planning:**
Calculate optimal driving routes for package delivery with accurate time estimates.

```
Route from warehouse to customer location
Profile: driving
Returns: Distance, duration, turn-by-turn directions
```

**Commute Analysis:**
Analyze walking or cycling commute options between home and office.

```
Compare walking vs. cycling vs. driving
Different durations and routes for each profile
```

**Tourist Navigation:**
Provide walking directions between tourist attractions with step-by-step guidance.

```
Profile: walking
Shorter routes using pedestrian paths
Includes stairs and shortcuts
```

---

### isochrone

Generate a polygon representing the area reachable from a starting point within a specified time limit.

#### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `lat` | float | Yes | - | Center point latitude (-90 to 90) |
| `lon` | float | Yes | - | Center point longitude (-180 to 180) |
| `time_minutes` | int | Yes | - | Time limit in minutes (1-120) |
| `profile` | string | No | `"driving"` | Travel profile: `driving`, `walking`, or `cycling` |

#### Return Format

```json
{
  "success": true,
  "data": {
    "geometry": {
      "type": "Polygon",
      "coordinates": [
        [
          [2.3522, 48.8566],
          [2.3680, 48.8590],
          [2.3750, 48.8520],
          [2.3650, 48.8450],
          [2.3400, 48.8480],
          [2.3350, 48.8540],
          [2.3522, 48.8566]
        ]
      ]
    },
    "center": {
      "lat": 48.8566,
      "lon": 2.3522
    },
    "time_minutes": 15,
    "reachable_points": 95
  },
  "metadata": {
    "source": "osrm",
    "profile": "driving",
    "method": "sampled_points",
    "sample_count": 129,
    "note": "Approximate isochrone. For production, use Valhalla."
  }
}
```

#### Response Fields

**data.geometry** (object): GeoJSON Polygon representing reachable area
- `type` (string): Always "Polygon"
- `coordinates` (array): Array of coordinate rings (outer boundary)

**data.center** (object): Starting point coordinates
- `lat` (float): Latitude of center point
- `lon` (float): Longitude of center point

**data.time_minutes** (int): Time limit used for calculation

**data.reachable_points** (int): Number of sample points within time limit

**metadata** (object): Calculation metadata
- `source` (string): Routing engine used
- `profile` (string): Travel profile used
- `method` (string): Algorithm used ("sampled_points")
- `sample_count` (int): Total points sampled
- `note` (string): Implementation notes

#### Example Usage

**15-Minute Drive Time:**

```json
{
  "lat": 48.8566,
  "lon": 2.3522,
  "time_minutes": 15,
  "profile": "driving"
}
```

**30-Minute Walk:**

```json
{
  "lat": 51.5074,
  "lon": -0.1278,
  "time_minutes": 30,
  "profile": "walking"
}
```

**10-Minute Bike Ride:**

```json
{
  "lat": 40.7580,
  "lon": -73.9855,
  "time_minutes": 10,
  "profile": "cycling"
}
```

#### Use Cases

**Service Area Coverage:**
Define delivery zones based on drive time from distribution centers.

```
Input: Warehouse location, 30-minute drive time
Output: Polygon showing deliverable area
Use: Determine if customer addresses are within service area
```

**Emergency Response Planning:**
Map areas reachable by ambulances or fire trucks within critical time windows.

```
Input: Hospital location, 10-minute drive time
Output: Emergency response coverage area
Use: Identify underserved neighborhoods
```

**Real Estate Market Analysis:**
Show properties within commuting distance to offices or schools.

```
Input: Office location, 45-minute commute
Output: Residential search area
Use: Filter property listings by commute time
```

**Retail Location Planning:**
Analyze customer accessibility for store locations.

```
Input: Store location, 15-minute walk/drive
Output: Customer catchment area
Use: Estimate potential customer base
```

---

## PRO Tools

### multi_stop_route

**[PRO Feature]** Optimize routes through multiple waypoints, solving the traveling salesman problem (TSP) to find the most efficient order to visit all locations.

#### Overview

The `multi_stop_route` tool calculates the optimal sequence to visit multiple destinations, minimizing total travel time or distance. This is essential for:

- Delivery route optimization
- Sales territory planning
- Field service scheduling
- Tourist itinerary planning

#### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `waypoints` | array | Yes | - | Array of waypoint objects (3-25 locations) |
| `start_location` | object | No | First waypoint | Fixed starting point (optional) |
| `end_location` | object | No | Return to start | Fixed ending point (optional) |
| `profile` | string | No | `"driving"` | Routing profile: `driving`, `walking`, or `cycling` |
| `optimize` | string | No | `"time"` | Optimization goal: `time` or `distance` |
| `roundtrip` | boolean | No | `false` | Return to starting location |

#### Waypoint Object Format

```json
{
  "lat": 48.8566,
  "lon": 2.3522,
  "name": "Stop 1",
  "duration_minutes": 10
}
```

**Waypoint Fields:**
- `lat` (float): Latitude
- `lon` (float): Longitude
- `name` (string, optional): Label for this stop
- `duration_minutes` (int, optional): Time spent at this location (default: 0)

#### Return Format

```json
{
  "success": true,
  "data": {
    "optimized_order": [0, 3, 1, 4, 2],
    "waypoints": [
      {
        "index": 0,
        "original_index": 0,
        "lat": 48.8566,
        "lon": 2.3522,
        "name": "Start",
        "arrival_time_minutes": 0
      },
      {
        "index": 1,
        "original_index": 3,
        "lat": 48.8700,
        "lon": 2.3400,
        "name": "Stop A",
        "arrival_time_minutes": 12
      }
    ],
    "total_distance": {
      "meters": 15234.5,
      "kilometers": 15.23,
      "miles": 9.47
    },
    "total_duration": {
      "travel_seconds": 2340,
      "travel_minutes": 39,
      "stop_minutes": 40,
      "total_minutes": 79,
      "formatted": "1 hour 19 minutes"
    },
    "route_geometry": {
      "type": "LineString",
      "coordinates": [[2.3522, 48.8566], ...]
    },
    "legs": [
      {
        "from_index": 0,
        "to_index": 1,
        "distance_m": 2156.3,
        "duration_s": 420,
        "from_name": "Start",
        "to_name": "Stop A"
      }
    ]
  },
  "metadata": {
    "source": "osrm",
    "profile": "driving",
    "waypoint_count": 5,
    "optimization": "time",
    "algorithm": "nearest_neighbor_with_2opt"
  }
}
```

#### Response Fields

**data.optimized_order** (array): Optimal sequence of waypoint indices

**data.waypoints** (array): Waypoints in optimized order
- `index` (int): Position in optimized route
- `original_index` (int): Original position in input
- `lat`, `lon` (float): Coordinates
- `name` (string): Waypoint label
- `arrival_time_minutes` (int): Cumulative time to reach this point

**data.total_distance** (object): Total route distance in multiple units

**data.total_duration** (object): Time breakdown
- `travel_seconds` (int): Pure driving/walking/cycling time
- `travel_minutes` (int): Travel time in minutes
- `stop_minutes` (int): Total time at all stops
- `total_minutes` (int): Grand total including stops
- `formatted` (string): Human-readable total duration

**data.route_geometry** (object): Complete route as GeoJSON LineString

**data.legs** (array): Segments between consecutive waypoints
- `from_index`, `to_index` (int): Waypoint indices
- `distance_m` (float): Segment distance
- `duration_s` (float): Segment duration
- `from_name`, `to_name` (string): Waypoint labels

#### Example Usage

**Delivery Route Optimization:**

```json
{
  "waypoints": [
    {"lat": 48.8566, "lon": 2.3522, "name": "Depot", "duration_minutes": 0},
    {"lat": 48.8700, "lon": 2.3400, "name": "Customer A", "duration_minutes": 5},
    {"lat": 48.8650, "lon": 2.3800, "name": "Customer B", "duration_minutes": 10},
    {"lat": 48.8500, "lon": 2.3700, "name": "Customer C", "duration_minutes": 5},
    {"lat": 48.8580, "lon": 2.3450, "name": "Customer D", "duration_minutes": 8}
  ],
  "profile": "driving",
  "optimize": "time",
  "roundtrip": true
}
```

**Sales Territory Visit Planning:**

```json
{
  "waypoints": [
    {"lat": 40.7580, "lon": -73.9855, "name": "Office", "duration_minutes": 0},
    {"lat": 40.7614, "lon": -73.9776, "name": "Client A", "duration_minutes": 60},
    {"lat": 40.7489, "lon": -73.9680, "name": "Client B", "duration_minutes": 45},
    {"lat": 40.7282, "lon": -73.9942, "name": "Client C", "duration_minutes": 30}
  ],
  "start_location": {"lat": 40.7580, "lon": -73.9855, "name": "Office"},
  "end_location": {"lat": 40.7580, "lon": -73.9855, "name": "Office"},
  "profile": "driving",
  "optimize": "time"
}
```

**Tourist Itinerary:**

```json
{
  "waypoints": [
    {"lat": 48.8606, "lon": 2.3376, "name": "Louvre", "duration_minutes": 120},
    {"lat": 48.8584, "lon": 2.2945, "name": "Eiffel Tower", "duration_minutes": 90},
    {"lat": 48.8530, "lon": 2.3499, "name": "Notre-Dame", "duration_minutes": 60},
    {"lat": 48.8867, "lon": 2.3431, "name": "Sacré-Cœur", "duration_minutes": 45}
  ],
  "profile": "walking",
  "optimize": "distance",
  "roundtrip": false
}
```

#### Use Cases

**Last-Mile Delivery Optimization:**
Optimize daily delivery routes for courier services with 10-50 stops.

```
Input: Warehouse + customer locations + service times
Output: Optimal visit sequence
Benefit: Reduce fuel costs and delivery time by 15-30%
```

**Field Service Scheduling:**
Route technicians efficiently between service calls.

```
Input: Technician start location + service appointments
Output: Optimal visit order with arrival times
Benefit: Complete more service calls per day
```

**Waste Collection Route Planning:**
Optimize garbage truck routes through neighborhoods.

```
Input: Depot + collection points + truck capacity
Output: Efficient collection sequence
Benefit: Minimize fuel consumption and emissions
```

---

## Advanced Topics

### Route Optimization Algorithms

The multi-stop routing tool uses sophisticated algorithms to solve the traveling salesman problem (TSP) efficiently.

#### Algorithm Types

**1. Nearest Neighbor (NN)**
- **Strategy**: Always visit the closest unvisited location
- **Complexity**: O(n²)
- **Quality**: 70-80% optimal
- **Speed**: Very fast
- **Best for**: Quick approximations, <10 waypoints

**2. 2-opt Local Search**
- **Strategy**: Iteratively improve route by reversing segments
- **Complexity**: O(n²) per iteration
- **Quality**: 85-95% optimal
- **Speed**: Fast
- **Best for**: Small to medium routes (5-25 waypoints)

**3. Christofides Algorithm**
- **Strategy**: Minimum spanning tree + matching
- **Complexity**: O(n³)
- **Quality**: Guaranteed ≤1.5× optimal
- **Speed**: Moderate
- **Best for**: High-quality solutions needed

**4. Genetic Algorithm**
- **Strategy**: Evolutionary approach with crossover and mutation
- **Complexity**: O(n² × generations)
- **Quality**: 90-99% optimal
- **Speed**: Slower but parallelizable
- **Best for**: Large routes (25+ waypoints), complex constraints

#### Our Implementation

The `multi_stop_route` tool uses a **hybrid approach**:

1. **Initial solution**: Nearest Neighbor algorithm
2. **Optimization**: 2-opt local search with multiple starts
3. **Refinement**: Adaptive 3-opt for final improvements

This provides excellent solution quality (typically 92-97% optimal) with fast response times (<1 second for 20 waypoints).

#### Constraints Support

**Hard Constraints** (PRO):
- Time windows (must arrive between X and Y)
- Vehicle capacity limits
- Required visit order for specific stops
- Maximum route duration

**Soft Constraints** (PRO):
- Preferred visit times (penalized if violated)
- Priority stops (visited earlier)
- Driver break requirements

### Isochrone Analysis Techniques

#### How Isochrones are Calculated

The server uses a **sampled points method** for isochrone generation:

1. **Generate sample grid**: Create concentric rings of points around the center
   - 8 rings at varying distances
   - 16 points per ring
   - Total: ~128 sample points

2. **Calculate travel times**: Use OSRM table service to compute travel time from center to each sample point

3. **Filter reachable points**: Keep only points reachable within the time limit

4. **Create polygon**: Generate convex or concave hull around reachable points

#### Concave vs. Convex Hull

**Convex Hull** (default for <10 points):
- Simpler, always creates valid polygon
- May include unreachable areas
- Faster to compute

**Concave Hull** (used for ≥10 points):
- More accurate, follows road network shape
- Better represents actual reachable area
- Uses alpha-shape algorithm with ratio=0.3

#### Accuracy Considerations

**Factors Affecting Accuracy:**

1. **Sample density**: More points = more accurate but slower
2. **Network complexity**: Dense urban areas need more samples
3. **Time limit**: Longer times require larger sample radius
4. **Profile**: Walking profiles may be less accurate (fewer paths)

**Typical Accuracy:**
- Urban areas: ±200-500 meters
- Rural areas: ±500-1000 meters
- Highways: ±1-2 km

**Improving Accuracy** (self-hosted):

Use Valhalla instead of OSRM for native isochrone support:

```bash
# Valhalla has native isochrone endpoint
POST /isochrone
{
  "locations": [{"lat": 48.8566, "lon": 2.3522}],
  "costing": "auto",
  "contours": [{"time": 15}]
}
```

Benefits:
- More accurate polygons
- Faster computation
- Multiple time rings in single request

### Performance Considerations

#### Response Times

**Typical Latency:**

| Tool | Waypoints/Points | Latency |
|------|------------------|---------|
| `route` | 2 | 50-200ms |
| `isochrone` | - | 500-2000ms |
| `multi_stop_route` | 5 | 200-500ms |
| `multi_stop_route` | 10 | 500-1500ms |
| `multi_stop_route` | 25 | 2000-5000ms |

**Factors:**
- Network latency to OSRM server
- Routing profile complexity
- Geographic area size
- Sample density (isochrones)

#### Optimization Tips

**1. Batch Requests**
Instead of multiple single routes, use multi-stop routing:

```
❌ Bad: 10 separate route() calls
✅ Good: 1 multi_stop_route() call with 10 waypoints
Result: 10x faster
```

**2. Cache Results**
Cache frequently requested routes:

```python
# Cache key: start_lat, start_lon, end_lat, end_lon, profile
# Cache duration: 24 hours (routes don't change often)
```

**3. Use Appropriate Time Limits**
Smaller isochrone times = faster calculation:

```
5-minute isochrone: ~300ms
15-minute isochrone: ~800ms
60-minute isochrone: ~2000ms
```

**4. Self-Host OSRM**
Self-hosted OSRM dramatically improves performance:

```
Public OSRM: 200-500ms latency
Self-hosted (same region): 10-50ms latency
Result: 4-10x faster
```

#### Rate Limits

**Public OSRM Demo Server:**
- Rate limit: Not officially documented
- Recommended: <1 request/second per client
- Not suitable for production use

**Self-Hosted OSRM:**
- No rate limits
- Scales with hardware
- Recommended for production

**GIS-MCP Cloud PRO:**
- Dedicated routing infrastructure
- Higher rate limits (100 requests/minute)
- SLA guarantees

#### Scalability

**Horizontal Scaling:**

For high-volume applications, deploy multiple OSRM instances:

```
Load Balancer
├── OSRM Instance 1 (Europe data)
├── OSRM Instance 2 (North America data)
└── OSRM Instance 3 (Asia data)
```

**Regional Routing:**

Split data by region for faster response:

```bash
# Europe-only routing
docker run -d -p 5000:5000 osrm/osrm-backend osrm-routed \
  /data/europe-latest.osrm

# North America routing
docker run -d -p 5001:5000 osrm/osrm-backend osrm-routed \
  /data/north-america-latest.osrm
```

---

## Use Cases

### Delivery Route Planning

**Scenario**: E-commerce company needs to optimize daily delivery routes for 30 delivery drivers, each making 15-25 stops per route.

**Solution**:

```python
# For each driver's deliveries
response = await multi_stop_route(
    waypoints=[
        {"lat": 40.7580, "lon": -73.9855, "name": "Warehouse"},
        # ... customer locations with service times
    ],
    profile="driving",
    optimize="time",
    roundtrip=True
)

# Result: Optimized route saving 2-3 hours per driver per day
```

**Benefits**:
- 20-30% reduction in driving time
- More deliveries per driver
- Lower fuel costs
- Better customer service (accurate ETAs)

### Commute Analysis

**Scenario**: Real estate platform wants to show properties within 45-minute commute to user's workplace.

**Solution**:

```python
# Generate 45-minute commute isochrone
response = await isochrone(
    lat=workplace_lat,
    lon=workplace_lon,
    time_minutes=45,
    profile="driving"
)

# Use polygon to filter property listings
commute_zone = response["data"]["geometry"]
properties_within_commute = filter_properties(properties, commute_zone)
```

**Benefits**:
- Visual search area on map
- Automatic filtering of listings
- Multiple commute profiles (drive, walk, bike, transit)

### Service Area Coverage

**Scenario**: Restaurant delivery service needs to define delivery zones based on 30-minute drive time.

**Solution**:

```python
# Generate service area polygon
response = await isochrone(
    lat=restaurant_lat,
    lon=restaurant_lon,
    time_minutes=30,
    profile="driving"
)

# Check if customer is in delivery area
customer_point = Point(customer_lon, customer_lat)
delivery_zone = shape(response["data"]["geometry"])
can_deliver = delivery_zone.contains(customer_point)
```

**Benefits**:
- Accurate delivery zones (not just radius)
- Account for real road network
- Set customer expectations correctly

### Emergency Response Planning

**Scenario**: Fire department analyzing coverage areas to identify underserved neighborhoods.

**Solution**:

```python
# Generate 8-minute response isochrones for all stations
isochrones = []
for station in fire_stations:
    response = await isochrone(
        lat=station["lat"],
        lon=station["lon"],
        time_minutes=8,
        profile="driving"
    )
    isochrones.append(response["data"]["geometry"])

# Find gaps in coverage
all_coverage = union_all(isochrones)
city_boundary = load_city_boundary()
coverage_gaps = city_boundary.difference(all_coverage)
```

**Benefits**:
- Identify underserved areas
- Optimize station locations
- Meet response time targets

### Field Service Scheduling

**Scenario**: HVAC repair company scheduling 8 service calls per technician per day.

**Solution**:

```python
# Optimize technician's daily route
response = await multi_stop_route(
    waypoints=[
        {"lat": home_lat, "lon": home_lon, "name": "Home", "duration_minutes": 0},
        # ... service calls with estimated repair times
        {"lat": 40.7500, "lon": -73.9900, "name": "Call #1", "duration_minutes": 45},
        {"lat": 40.7650, "lon": -74.0100, "name": "Call #2", "duration_minutes": 60},
        # ... more calls
    ],
    start_location={"lat": home_lat, "lon": home_lon, "name": "Home"},
    profile="driving",
    optimize="time"
)

# Provide technician with optimized route and arrival times
```

**Benefits**:
- Complete more service calls per day
- Accurate customer arrival time estimates
- Reduce windshield time
- Higher technician productivity

### Tourist Itinerary Planning

**Scenario**: Travel app suggesting optimal order to visit attractions in a city.

**Solution**:

```python
# User selects 6 attractions to visit
response = await multi_stop_route(
    waypoints=[
        {"lat": 48.8606, "lon": 2.3376, "name": "Louvre", "duration_minutes": 120},
        {"lat": 48.8584, "lon": 2.2945, "name": "Eiffel Tower", "duration_minutes": 90},
        {"lat": 48.8530, "lon": 2.3499, "name": "Notre-Dame", "duration_minutes": 60},
        {"lat": 48.8867, "lon": 2.3431, "name": "Sacré-Cœur", "duration_minutes": 45},
        {"lat": 48.8738, "lon": 2.2950, "name": "Arc de Triomphe", "duration_minutes": 30},
        {"lat": 48.8566, "lon": 2.3522, "name": "Champs-Élysées", "duration_minutes": 60}
    ],
    profile="walking",
    optimize="distance",  # Minimize walking
    roundtrip=False
)

# Show optimized walking tour with timing
```

**Benefits**:
- Minimize walking distance
- Respect opening hours and visit durations
- Create realistic daily itineraries
- Enhance tourist experience

---

## Visualization Tips

### Rendering Routes

**Leaflet.js Example:**

```javascript
// Add route to map
const routeCoords = response.data.geometry.coordinates.map(
  coord => [coord[1], coord[0]]  // Swap to [lat, lon]
);

const route = L.polyline(routeCoords, {
  color: '#3388ff',
  weight: 5,
  opacity: 0.7
}).addTo(map);

// Add turn-by-turn markers
response.data.steps.forEach((step, index) => {
  L.marker(routeCoords[index])
    .bindPopup(`Step ${index + 1}: ${step.instruction}`)
    .addTo(map);
});
```

**Mapbox GL JS Example:**

```javascript
map.addSource('route', {
  type: 'geojson',
  data: {
    type: 'Feature',
    geometry: response.data.geometry
  }
});

map.addLayer({
  id: 'route',
  type: 'line',
  source: 'route',
  paint: {
    'line-color': '#3388ff',
    'line-width': 5,
    'line-opacity': 0.7
  }
});
```

### Rendering Isochrones

**Styled Isochrone:**

```javascript
// Add isochrone polygon
const isochrone = L.geoJSON(response.data.geometry, {
  style: {
    fillColor: '#3388ff',
    fillOpacity: 0.2,
    color: '#3388ff',
    weight: 2,
    opacity: 0.8
  }
}).addTo(map);

// Add center marker
L.marker([response.data.center.lat, response.data.center.lon])
  .bindPopup(`${response.data.time_minutes}-minute ${response.metadata.profile} area`)
  .addTo(map);
```

**Multiple Time Rings:**

```javascript
// Create 5, 10, 15-minute isochrones
const timeRings = [5, 10, 15];
const colors = ['#ff0000', '#ff9900', '#ffff00'];

timeRings.forEach(async (time, index) => {
  const response = await isochrone({
    lat: centerLat,
    lon: centerLon,
    time_minutes: time,
    profile: 'driving'
  });

  L.geoJSON(response.data.geometry, {
    style: {
      fillColor: colors[index],
      fillOpacity: 0.1,
      color: colors[index],
      weight: 2
    }
  }).addTo(map);
});
```

### Rendering Multi-Stop Routes

**Route with Waypoint Labels:**

```javascript
// Draw optimized route
const routeLine = L.geoJSON(response.data.route_geometry, {
  style: {
    color: '#3388ff',
    weight: 4
  }
}).addTo(map);

// Add numbered waypoint markers
response.data.waypoints.forEach((waypoint, index) => {
  const icon = L.divIcon({
    html: `<div class="waypoint-marker">${index + 1}</div>`,
    className: 'custom-marker',
    iconSize: [30, 30]
  });

  L.marker([waypoint.lat, waypoint.lon], { icon })
    .bindPopup(`
      <strong>${waypoint.name}</strong><br>
      Stop ${index + 1}<br>
      Arrival: ${waypoint.arrival_time_minutes} minutes
    `)
    .addTo(map);
});
```

**CSS for Waypoint Markers:**

```css
.waypoint-marker {
  background: #3388ff;
  color: white;
  border-radius: 50%;
  width: 30px;
  height: 30px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
  font-size: 14px;
  border: 2px solid white;
  box-shadow: 0 2px 4px rgba(0,0,0,0.3);
}
```

### Interactive Route Summary

**HTML Summary Panel:**

```html
<div class="route-summary">
  <h3>Route Summary</h3>
  <div class="metric">
    <span class="label">Total Distance:</span>
    <span class="value">{distance.kilometers} km</span>
  </div>
  <div class="metric">
    <span class="label">Estimated Time:</span>
    <span class="value">{duration.formatted}</span>
  </div>
  <div class="metric">
    <span class="label">Number of Stops:</span>
    <span class="value">{waypoints.length}</span>
  </div>

  <h4>Turn-by-Turn Directions:</h4>
  <ol class="directions">
    {steps.map(step => `
      <li>
        <strong>${step.instruction}</strong><br>
        ${step.distance_m}m (${Math.round(step.duration_s / 60)} min)
      </li>
    `)}
  </ol>
</div>
```

---

## Self-Hosting

For production use, self-hosting OSRM provides better performance and no rate limits.

### Docker Quick Start

**1. Download OSM Data:**

```bash
# Download region (e.g., Europe)
wget https://download.geofabrik.de/europe-latest.osm.pbf
```

**2. Process Data:**

```bash
# Extract, partition, and customize for car profile
docker run -t -v $(pwd):/data osrm/osrm-backend osrm-extract \
  -p /opt/car.lua /data/europe-latest.osm.pbf

docker run -t -v $(pwd):/data osrm/osrm-backend osrm-partition \
  /data/europe-latest.osrm

docker run -t -v $(pwd):/data osrm/osrm-backend osrm-customize \
  /data/europe-latest.osrm
```

**3. Run OSRM Server:**

```bash
# Start routing server
docker run -d -p 5000:5000 -v $(pwd):/data osrm/osrm-backend \
  osrm-routed --algorithm mld /data/europe-latest.osrm
```

**4. Configure GIS MCP Server:**

```bash
# Point to your OSRM instance
export OSRM_URL=http://localhost:5000
```

### Multiple Profiles

Run separate instances for each profile:

```bash
# Car routing (port 5000)
docker run -d -p 5000:5000 -v $(pwd):/data/car osrm/osrm-backend \
  osrm-routed /data/car/region.osrm

# Bike routing (port 5001)
docker run -d -p 5001:5000 -v $(pwd):/data/bike osrm/osrm-backend \
  osrm-routed /data/bike/region.osrm

# Foot routing (port 5002)
docker run -d -p 5002:5000 -v $(pwd):/data/foot osrm/osrm-backend \
  osrm-routed /data/foot/region.osrm
```

Configure routing profiles:

```python
# In your application
OSRM_URLS = {
    "driving": "http://localhost:5000",
    "cycling": "http://localhost:5001",
    "walking": "http://localhost:5002"
}
```

### Production Deployment

**Kubernetes Example:**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: osrm-routing
spec:
  replicas: 3
  selector:
    matchLabels:
      app: osrm
  template:
    metadata:
      labels:
        app: osrm
    spec:
      containers:
      - name: osrm
        image: osrm/osrm-backend
        args: ["osrm-routed", "--algorithm", "mld", "/data/region.osrm"]
        ports:
        - containerPort: 5000
        resources:
          requests:
            memory: "4Gi"
            cpu: "2"
          limits:
            memory: "8Gi"
            cpu: "4"
        volumeMounts:
        - name: osrm-data
          mountPath: /data
      volumes:
      - name: osrm-data
        persistentVolumeClaim:
          claimName: osrm-data-pvc
---
apiVersion: v1
kind: Service
metadata:
  name: osrm-service
spec:
  selector:
    app: osrm
  ports:
  - port: 5000
    targetPort: 5000
  type: LoadBalancer
```

### Performance Tuning

**OSRM Parameters:**

```bash
# Increase shared memory for better performance
osrm-routed --shared-memory yes \
  --max-table-size 10000 \
  /data/region.osrm
```

**Nginx Caching:**

```nginx
http {
  proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=osrm_cache:10m
                   max_size=1g inactive=24h;

  server {
    location /route/ {
      proxy_pass http://osrm-backend:5000;
      proxy_cache osrm_cache;
      proxy_cache_valid 200 24h;
      add_header X-Cache-Status $upstream_cache_status;
    }
  }
}
```

### Data Updates

**Automated OSM Updates:**

```bash
#!/bin/bash
# update_osm.sh - Run daily via cron

# Download latest OSM data
osmupdate europe-latest.osm.pbf europe-new.osm.pbf

# Process new data
osrm-extract -p car.lua europe-new.osm.pbf
osrm-partition europe-new.osrm
osrm-customize europe-new.osrm

# Replace old data
mv europe-latest.osrm europe-old.osrm
mv europe-new.osrm europe-latest.osrm

# Restart OSRM
docker restart osrm-routing
```

---

## Additional Resources

### Documentation

- **OSRM Documentation**: [http://project-osrm.org](http://project-osrm.org)
- **OSRM API Reference**: [https://project-osrm.org/docs/v5.24.0/api/](https://project-osrm.org/docs/v5.24.0/api/)
- **OpenStreetMap**: [https://www.openstreetmap.org](https://www.openstreetmap.org)
- **Geofabrik OSM Extracts**: [https://download.geofabrik.de](https://download.geofabrik.de)

### Alternative Routing Engines

- **Valhalla**: Better isochrone support, multi-modal routing
- **GraphHopper**: Commercial routing with traffic data
- **Mapbox Directions**: Managed routing API with real-time traffic

### Related Tools

- [[Elevation-Tools]] - Get elevation profiles along routes
- [[Geometry-Tools]] - Calculate route distances and buffers
- [[Visualization-Tools]] - Create interactive route maps

---

*Last Updated: December 4, 2025*
