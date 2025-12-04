# GIS-MCP Cloud PRO Features

## Overview

GIS-MCP Cloud offers a **PRO subscription** tier that unlocks advanced geospatial capabilities for professional workflows. While the FREE tier provides essential geocoding and routing tools, PRO delivers enterprise-grade features including advanced analytics, raster processing, spatial statistics, visualization, and personal data management.

**Pricing:**
- **FREE**: €0/month - 100 requests/day, 10 basic tools
- **PRO**: €9.99/month - Unlimited requests, 46+ tools
- **ENTERPRISE**: Custom pricing - Unlimited requests, custom limits, dedicated support

---

## PRO-Exclusive Tools (27 Tools)

### Advanced Geocoding & Routing (6 Tools)

#### 1. `batch_geocode`
Geocode up to **500 addresses** in a single request (vs 50 for FREE tier).

**Features:**
- Parallel processing for faster results
- Automatic geocode caching with SHA256 address hashing
- Partial failure handling
- Much faster than sequential calls
- Cache hit tracking and metrics

**Example:**
```json
{
  "tool": "batch_geocode",
  "arguments": {
    "addresses": [
      "1600 Amphitheatre Parkway, Mountain View, CA",
      "1 Apple Park Way, Cupertino, CA",
      "350 5th Ave, New York, NY"
    ]
  }
}
```

**Returns:**
```json
{
  "results": [
    {
      "address": "1600 Amphitheatre Parkway, Mountain View, CA",
      "lat": 37.4224764,
      "lon": -122.0842499,
      "display_name": "1600 Amphitheatre Pkwy, Mountain View, CA 94043, USA",
      "success": true,
      "cached": false
    }
  ],
  "total": 3,
  "successful": 3,
  "failed": 0,
  "cache_hits": 0
}
```

---

#### 2. `poi_search`
Search for points of interest within a **25km radius** (vs 5km for FREE tier).

**Features:**
- Extended 25km search radius
- 8 POI categories (restaurant, hotel, hospital, school, park, gas_station, atm, bank)
- OpenStreetMap data
- Detailed metadata for each POI

**Example:**
```json
{
  "tool": "poi_search",
  "arguments": {
    "lat": 37.7749,
    "lon": -122.4194,
    "category": "restaurant",
    "radius": 25000
  }
}
```

---

#### 3. `geocode_autocomplete`
Real-time address suggestions as users type.

**Features:**
- Real-time address suggestions
- Country filtering support
- Address component breakdown
- Ranked by relevance
- Ideal for search boxes and input fields

**Example:**
```json
{
  "tool": "geocode_autocomplete",
  "arguments": {
    "query": "Champs Ely",
    "country": "FR"
  }
}
```

**Returns:**
```json
{
  "suggestions": [
    {
      "display_name": "Champs-Élysées, 8th arrondissement, Paris, France",
      "lat": 48.8698,
      "lon": 2.3078
    }
  ]
}
```

---

#### 4. `address_validation`
Validate and standardize addresses by cross-checking multiple geocoding services.

**Features:**
- Cross-checks 2+ geocoding services
- Returns confidence score (0-1)
- Standardized address format
- Coordinate accuracy metrics
- Detects invalid or ambiguous addresses

**Example:**
```json
{
  "tool": "address_validation",
  "arguments": {
    "address": "123 Main St, Springfield"
  }
}
```

**Returns:**
```json
{
  "valid": true,
  "confidence": 0.85,
  "standardized_address": "123 Main Street, Springfield, IL 62701, USA",
  "lat": 39.7817,
  "lon": -89.6501,
  "sources_agree": 2,
  "total_sources": 2
}
```

---

#### 5. `demographics`
Get **US Census demographic data** for any location.

**Features:**
- US Census Bureau data (ACS 5-Year estimates)
- Population & housing statistics
- Median income & home values
- Age distribution
- Census tract level detail
- Perfect for market analysis and site selection

**Example:**
```json
{
  "tool": "demographics",
  "arguments": {
    "lat": 38.8977,
    "lon": -77.0365
  }
}
```

**Returns:**
```json
{
  "census_tract": "11001006202",
  "population": 4821,
  "median_age": 34.2,
  "median_household_income": 98750,
  "median_home_value": 725000,
  "housing_units": 2156
}
```

---

#### 6. `multi_stop_route`
Calculate optimized routes through **up to 25 waypoints** using TSP (Traveling Salesman Problem) algorithm.

**Features:**
- Up to 25 waypoints (50 for Enterprise)
- Automatic route optimization
- Supports driving, walking, cycling modes
- Returns optimized stop order
- Segment-by-segment details
- Perfect for delivery optimization and sales territory planning

**Example:**
```json
{
  "tool": "multi_stop_route",
  "arguments": {
    "waypoints": [
      {"lat": 37.7749, "lon": -122.4194},
      {"lat": 37.7899, "lon": -122.3999},
      {"lat": 37.7694, "lon": -122.4862}
    ],
    "mode": "driving"
  }
}
```

**Returns:**
```json
{
  "optimized_order": [0, 2, 1],
  "total_distance": 15280,
  "total_duration": 1845,
  "segments": [
    {
      "from": 0,
      "to": 2,
      "distance": 8046,
      "duration": 980
    }
  ]
}
```

---

### Raster Analysis (7 Tools)

All raster tools require **PRO subscription**.

#### 7. `read_raster`
Read and analyze raster data (GeoTIFF, etc.).

**Features:**
- Read metadata (CRS, bounds, resolution)
- Sample pixel values
- Extract band statistics
- Supports multi-band rasters

---

#### 8. `ndvi`
Calculate **Normalized Difference Vegetation Index** from satellite imagery.

**Features:**
- Red and NIR band input
- NDVI range: -1 to 1
- Vegetation health analysis
- Environmental monitoring

---

#### 9. `hillshade`
Generate hillshade visualization from elevation data.

**Features:**
- Configurable azimuth and altitude
- 3D terrain visualization
- Cartographic quality output

---

#### 10. `slope`
Calculate slope from elevation data.

**Features:**
- Degrees or percent output
- Terrain analysis
- Landslide risk assessment

---

#### 11. `zonal_stats`
Calculate statistics for zones defined by vector geometries.

**Features:**
- Mean, min, max, sum, count
- Zone-based aggregation
- Combine raster and vector data

---

#### 12. `reproject_raster`
Reproject rasters to different coordinate reference systems.

**Features:**
- Any CRS transformation
- Multiple resampling methods
- Preserve or modify resolution

---

#### 13. `raster_calc`
Perform raster calculations and band math.

**Features:**
- Custom mathematical expressions
- Multi-band operations
- Index calculations (NDVI, NDWI, etc.)

---

### Visualization (3 Tools)

#### 14. `static_map`
Generate static map images with markers and overlays.

**Features:**
- PNG/JPEG output
- Custom markers and styles
- Multiple base layers
- Embeddable in reports

---

#### 15. `web_map`
Create interactive web maps (Leaflet/Folium).

**Features:**
- HTML output
- Interactive zoom/pan
- Custom markers and popups
- Layer controls

---

#### 16. `choropleth_map`
Create choropleth maps from statistical data.

**Features:**
- Color-coded regions
- Statistical binning
- Custom color schemes
- Perfect for data visualization

---

### Spatial Statistics (4 Tools)

#### 17. `moran_i`
Calculate **Moran's I** global spatial autocorrelation.

**Features:**
- Detect spatial clustering
- Statistical significance testing
- Spatial pattern analysis

---

#### 18. `local_moran`
Calculate **Local Moran's I** (LISA) for hotspot analysis.

**Features:**
- Identify local clusters
- Hotspot and coldspot detection
- Spatial outlier detection

---

#### 19. `getis_ord`
Calculate **Getis-Ord Gi*** statistic for hotspot analysis.

**Features:**
- Statistical hotspot identification
- Z-scores and p-values
- Cluster significance testing

---

#### 20. `spatial_weights`
Create spatial weights matrices for spatial analysis.

**Features:**
- K-nearest neighbors
- Distance-based weights
- Contiguity-based weights
- Required for spatial statistics

---

### Personal Data Management (6 Tools)

#### 21. `list_favorites`
List all saved favorite locations.

**Returns:**
```json
{
  "favorites": [
    {
      "id": 1,
      "name": "Home",
      "address": "123 Main St, San Francisco, CA",
      "latitude": 37.7749,
      "longitude": -122.4194,
      "category": "personal",
      "notes": "Primary residence"
    }
  ]
}
```

---

#### 22. `add_favorite`
Save a new favorite location.

**Example:**
```json
{
  "tool": "add_favorite",
  "arguments": {
    "name": "Office",
    "address": "456 Market St, San Francisco, CA",
    "latitude": 37.7899,
    "longitude": -122.3999,
    "category": "work",
    "notes": "Main office location"
  }
}
```

---

#### 23. `remove_favorite`
Remove a favorite location by ID.

**Example:**
```json
{
  "tool": "remove_favorite",
  "arguments": {
    "favorite_id": 1
  }
}
```

---

#### 24. `list_saved_routes`
List all saved routes.

**Returns:**
```json
{
  "routes": [
    {
      "id": 1,
      "name": "Daily Commute",
      "waypoints": [...],
      "mode": "driving",
      "distance_meters": 5280,
      "duration_seconds": 900
    }
  ]
}
```

---

#### 25. `save_route`
Save a route configuration for reuse.

**Example:**
```json
{
  "tool": "save_route",
  "arguments": {
    "name": "Weekend Bike Ride",
    "waypoints": [
      {"latitude": 37.7749, "longitude": -122.4194},
      {"latitude": 37.7694, "longitude": -122.4862}
    ],
    "mode": "cycling",
    "distance_meters": 8046,
    "duration_seconds": 1800
  }
}
```

---

#### 26. `remove_saved_route`
Remove a saved route by ID.

**Example:**
```json
{
  "tool": "remove_saved_route",
  "arguments": {
    "route_id": 1
  }
}
```

---

#### 27. Tool Limit Increases
PRO also increases limits on FREE tools:

| Feature | FREE | PRO | Enterprise |
|---------|------|-----|------------|
| Batch Geocode | 50 addresses | 500 addresses | 1000 addresses |
| POI Search Radius | 5 km | 25 km | 50 km |
| Isochrone Duration | 60 minutes | 120 minutes | 180 minutes |
| Multi-Stop Route | Not available | 25 waypoints | 50 waypoints |

---

## Cloud Features

### Geocode Caching

**Automatic caching** of all geocoding results for faster performance.

**Features:**
- SHA256 address hashing for cache keys
- 30-day cache TTL (Time To Live)
- Automatic cache hit tracking
- Hit count metrics per entry
- Provider tracking (which service geocoded)
- Address normalization for better hit rates

**Benefits:**
- **Instant results** for cached addresses
- **Reduced API costs** by minimizing external calls
- **Improved reliability** - cached results available even if provider is down
- **Usage analytics** - hit counts reveal popular locations

**Cache Entry Example:**
```json
{
  "address_hash": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
  "original_address": "1600 Amphitheatre Parkway, Mountain View, CA",
  "lat": 37.4224764,
  "lon": -122.0842499,
  "display_name": "1600 Amphitheatre Pkwy, Mountain View, CA 94043, USA",
  "provider": "nominatim",
  "hit_count": 42,
  "last_hit_at": "2025-01-15T10:30:00Z",
  "expires_at": "2025-02-14T10:30:00Z"
}
```

---

### Usage Analytics Dashboard

PRO users get access to a **comprehensive analytics dashboard** at [gis-mcp.com/dashboard](https://gis-mcp.com/dashboard).

**Features:**

1. **Real-time Usage Tracking**
   - Current daily request count
   - Requests remaining
   - Plan limit status

2. **Tool Usage Breakdown**
   - Visual charts showing usage by tool
   - Pie chart of tool distribution
   - Historical usage trends

3. **Success Rate Monitoring**
   - Per-tool success rates
   - Error counts and types
   - Failed request details

4. **Execution Time Statistics**
   - Average execution time per tool
   - Performance trends over time
   - Slow request identification

5. **Usage History**
   - Daily, weekly, monthly views
   - Filterable by tool name
   - Date range selection
   - Granular drill-down

6. **CSV Export**
   - Export full usage history
   - Includes all metadata
   - For custom analysis and reporting

**API Endpoints:**
- `GET /api/user/usage` - Current usage stats
- `GET /api/user/usage/by-tool` - Usage aggregated by tool
- `GET /api/user/usage/history` - Historical usage data
- `GET /api/user/logs/detailed` - Detailed request logs
- `GET /api/export/usage` - Export CSV

---

### Favorites & Saved Routes

**Personal data management** for frequently used locations and routes.

**Favorites System:**
- Save unlimited favorite locations
- Categorize (personal, work, recreation, etc.)
- Add custom notes
- Quick access from AI agents
- REST API and MCP tool access

**Saved Routes System:**
- Save route configurations
- Store waypoints and settings
- Replay routes instantly
- Perfect for recurring deliveries/commutes

**Use Cases:**
- **Sales teams**: Save client locations
- **Delivery drivers**: Store common stops
- **Field service**: Favorite service locations
- **Real estate**: Bookmark properties
- **Research**: Save study areas

---

### Webhook Integrations

**Real-time event notifications** for tool usage, errors, and thresholds.

**Features:**

1. **Event Types:**
   - `tool.call` - Any tool is called
   - `tool.success` - Tool call succeeds
   - `tool.error` - Tool call fails
   - `usage.limit` - Approaching or hit usage limits
   - `*` - Wildcard for all events

2. **HMAC-SHA256 Signing:**
   - Secure webhook verification
   - Optional secret key
   - Signature in `X-GIS-MCP-Signature` header
   - Prevents spoofing

3. **Retry Mechanism:**
   - Automatic retry on failures
   - Exponential backoff
   - Auto-disable after 10 consecutive failures
   - Failure count tracking

4. **Webhook Logs:**
   - Delivery history
   - Response status codes
   - Error messages
   - Duration tracking
   - Debugging support

5. **Test Endpoint:**
   - Send test events
   - Verify configuration
   - Check endpoint availability

**Webhook Payload Example:**
```json
{
  "event": "tool.success",
  "timestamp": "2025-01-15T10:30:00Z",
  "user_id": 123,
  "data": {
    "tool_name": "geocode",
    "request_params": {
      "address": "1600 Amphitheatre Parkway, Mountain View, CA"
    },
    "execution_time_ms": 145,
    "success": true
  }
}
```

**Verification Example (Node.js):**
```javascript
import crypto from 'crypto';

function verifyWebhookSignature(payload, signature, secret) {
  const expectedSignature = crypto
    .createHmac('sha256', secret)
    .update(payload)
    .digest('hex');

  const receivedSignature = signature.replace('sha256=', '');

  return crypto.timingSafeEqual(
    Buffer.from(expectedSignature),
    Buffer.from(receivedSignature)
  );
}
```

**API Endpoints:**
- `GET /api/webhooks` - List all webhooks
- `POST /api/webhooks` - Create webhook
- `GET /api/webhooks/:id` - Get webhook details
- `PUT /api/webhooks/:id` - Update webhook
- `DELETE /api/webhooks/:id` - Delete webhook
- `POST /api/webhooks/:id/test` - Send test event
- `GET /api/webhooks/:id/logs` - View delivery logs

**Integration Examples:**
- **Slack**: Error notifications
- **Discord**: Usage alerts
- **Zapier**: Workflow automation
- **Custom apps**: Real-time monitoring
- **Analytics platforms**: Usage tracking

---

### Rate Limits

| Plan | Daily Limit | Hourly Limit |
|------|-------------|--------------|
| FREE | 100 requests/day | N/A |
| PRO | **Unlimited** | N/A |
| ENTERPRISE | **Unlimited** | N/A |

**Rate Limit Headers:**
All API responses include:
- `X-RateLimit-Limit` - Your daily limit
- `X-RateLimit-Remaining` - Requests remaining
- `X-RateLimit-Reset` - Unix timestamp when limit resets

**Example Response Headers:**
```
X-RateLimit-Limit: unlimited
X-RateLimit-Remaining: unlimited
X-RateLimit-Reset: 1736899200
```

---

## Getting Started with PRO

### 1. Create Account

Visit [gis-mcp.com/signup](https://gis-mcp.com/signup) to create a free account.

### 2. Subscribe to PRO

1. Navigate to [gis-mcp.com/pricing](https://gis-mcp.com/pricing)
2. Click "Upgrade to Pro" (€9.99/month)
3. Complete payment via Stripe
4. Instant activation

### 3. Get API Key

1. Log in to [gis-mcp.com/dashboard](https://gis-mcp.com/dashboard)
2. Copy your API key from the dashboard
3. Keep it secure - never commit to version control

### 4. Configure MCP Client

**Claude Desktop Configuration:**

Edit your Claude Desktop config file:
- **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`

Add the GIS-MCP Cloud server:

```json
{
  "mcpServers": {
    "gis-mcp-cloud": {
      "url": "https://gis-mcp-cloud-production.up.railway.app/sse",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY_HERE"
      }
    }
  }
}
```

**Replace `YOUR_API_KEY_HERE`** with your actual API key from the dashboard.

### 5. Restart Claude Desktop

Close and reopen Claude Desktop to load the new configuration.

### 6. Test PRO Tools

Try a PRO-exclusive tool to verify:

**Prompt:**
```
"Geocode these 3 addresses using batch_geocode:
- 1600 Amphitheatre Parkway, Mountain View, CA
- 1 Apple Park Way, Cupertino, CA
- 350 5th Ave, New York, NY"
```

If successful, you'll see results from all 3 addresses! 🎉

---

## Example Use Cases

### 1. Delivery Route Optimization

**Scenario:** Optimize a delivery route with 15 stops.

```
"I have 15 delivery addresses. Optimize the route for fastest delivery:
[list 15 addresses]
Use multi_stop_route with driving mode."
```

**Benefits:**
- Saves fuel and time
- Reduces delivery windows
- Increases daily capacity

---

### 2. Market Analysis with Demographics

**Scenario:** Analyze demographic data for retail site selection.

```
"Get demographic data for these 5 potential store locations:
[list 5 addresses]
Compare population, median income, and median home values."
```

**Benefits:**
- Data-driven site selection
- Target market identification
- Revenue forecasting

---

### 3. Real-time Address Validation

**Scenario:** Validate customer addresses during checkout.

```
"Validate this shipping address and standardize the format:
123 Main St, Springfield"
```

**Benefits:**
- Reduce failed deliveries
- Standardized address format
- Improved data quality

---

### 4. Vegetation Health Monitoring

**Scenario:** Monitor crop health using NDVI from satellite imagery.

```
"Calculate NDVI for this farm location:
Latitude: 40.7128, Longitude: -74.0060
Use latest Landsat imagery."
```

**Benefits:**
- Early disease detection
- Irrigation optimization
- Yield prediction

---

### 5. Hotspot Analysis

**Scenario:** Identify crime hotspots for police deployment.

```
"Analyze these crime incident locations for hotspots:
[list coordinates]
Use Getis-Ord Gi* statistic."
```

**Benefits:**
- Targeted patrol deployment
- Resource optimization
- Crime prevention

---

## Frequently Asked Questions

### Can I upgrade from FREE to PRO anytime?

Yes! Upgrade instantly at [gis-mcp.com/pricing](https://gis-mcp.com/pricing). Your new limits take effect immediately.

### Can I downgrade from PRO to FREE?

Yes, you can cancel your subscription anytime via the [Stripe Customer Portal](https://gis-mcp.com/dashboard) (click "Manage Subscription"). PRO access continues until the end of your billing period.

### What happens to my data if I downgrade?

- Favorites and saved routes remain accessible
- Usage history is preserved
- PRO tools become unavailable
- Rate limits revert to FREE tier (100 requests/day)

### Do you offer annual subscriptions?

Contact us at [contact@gis-mcp.com](mailto:contact@gis-mcp.com) for annual pricing and discounts.

### Can I use PRO tools in production applications?

Absolutely! PRO is designed for production use. For high-volume applications, consider our ENTERPRISE plan.

### What payment methods do you accept?

We accept all major credit cards via Stripe (Visa, Mastercard, Amex, Discover).

### Is there an API key limit?

Each account gets one API key. You can regenerate it anytime from the dashboard.

### How do I get support?

- **FREE users**: Community support via GitHub Discussions
- **PRO users**: Priority email support (48-hour response)
- **ENTERPRISE**: Dedicated support with SLA

---

## Enterprise Plan

Need higher limits or custom features?

**ENTERPRISE includes:**
- **Unlimited requests**
- **50+ waypoints** for multi-stop routes
- **1000 addresses** for batch geocoding
- **50km POI search radius**
- **Custom SLA**
- **Dedicated support**
- **On-premise deployment options**
- **Custom tool development**
- **White-label solutions**

**Contact:** [contact@gis-mcp.com](mailto:contact@gis-mcp.com)

---

## Resources

- **Website**: [gis-mcp.com](https://gis-mcp.com)
- **Documentation**: [gis-mcp.com/docs](https://gis-mcp.com/docs)
- **Dashboard**: [gis-mcp.com/dashboard](https://gis-mcp.com/dashboard)
- **Pricing**: [gis-mcp.com/pricing](https://gis-mcp.com/pricing)
- **Support**: [contact@gis-mcp.com](mailto:contact@gis-mcp.com)
- **GitHub**: [github.com/MathisVerstrepen/gis-mcp](https://github.com/MathisVerstrepen/gis-mcp)

---

## Summary

GIS-MCP Cloud PRO provides **27 exclusive tools** across advanced geocoding, raster analysis, visualization, spatial statistics, and personal data management. Combined with cloud features like geocode caching, usage analytics, webhooks, and unlimited requests, PRO delivers enterprise-grade geospatial capabilities for just **€9.99/month**.

Whether you're optimizing delivery routes, analyzing demographics, validating addresses, or monitoring environmental changes, GIS-MCP Cloud PRO has the tools you need.

**Ready to upgrade?** Visit [gis-mcp.com/pricing](https://gis-mcp.com/pricing) to get started today!
