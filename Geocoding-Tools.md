# Geocoding Tools

This page provides comprehensive documentation for all geocoding tools in the GIS MCP Server, including both FREE and PRO features.

## Table of Contents

- [Overview](#overview)
- [FREE Tools](#free-tools)
  - [geocode](#geocode)
  - [reverse_geocode](#reverse_geocode)
- [PRO Tools](#pro-tools)
  - [batch_geocode](#batch_geocode)
  - [poi_search](#poi_search)
  - [geocode_autocomplete](#geocode_autocomplete)
  - [address_validation](#address_validation)
  - [demographics](#demographics)
- [Providers](#providers)
- [Caching](#caching)
- [Error Handling](#error-handling)
- [Best Practices](#best-practices)
- [Common Use Cases](#common-use-cases)

---

## Overview

Geocoding tools convert between human-readable addresses and geographic coordinates (latitude/longitude). The GIS MCP Server provides both basic geocoding capabilities (FREE) and advanced enterprise features (PRO).

**Key Features:**
- Forward geocoding (address → coordinates)
- Reverse geocoding (coordinates → address)
- Batch processing for multiple addresses
- Point of Interest (POI) search
- Address autocomplete and validation
- Demographic data enrichment
- Multiple provider support (Nominatim, Pelias)
- Automatic caching (PRO feature)

---

## FREE Tools

### geocode

Convert an address or place name into geographic coordinates (latitude and longitude).

**Availability:** FREE

**Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `address` | string | Yes | - | The address or place name to geocode |
| `provider` | string | No | `"nominatim"` | Geocoding provider: `"nominatim"` or `"pelias"` |

**Returns:**

```json
{
  "success": true,
  "data": {
    "lat": 48.8566,
    "lon": 2.3522,
    "display_name": "Paris, Île-de-France, France métropolitaine, France",
    "type": "city",
    "class": "place",
    "address": {
      "city": "Paris",
      "state": "Île-de-France",
      "country": "France",
      "country_code": "fr"
    }
  },
  "metadata": {
    "source": "nominatim",
    "confidence": 0.95,
    "osm_type": "relation",
    "osm_id": 7444,
    "place_rank": 16,
    "bbox": {
      "south": 48.8155,
      "north": 48.9021,
      "west": 2.2242,
      "east": 2.4697
    }
  },
  "error": null
}
```

**Response Fields:**

- `success` (boolean): Whether the operation was successful
- `data` (object): Geocoding result
  - `lat` (float): Latitude in decimal degrees
  - `lon` (float): Longitude in decimal degrees
  - `display_name` (string): Human-readable formatted address
  - `type` (string): Location type (e.g., "city", "building", "road")
  - `class` (string): OpenStreetMap class
  - `address` (object): Structured address components
- `metadata` (object): Additional information
  - `source` (string): Provider used ("nominatim" or "pelias")
  - `confidence` (float): Confidence score (0-1)
  - `osm_type` (string): OpenStreetMap type (Nominatim only)
  - `osm_id` (integer): OpenStreetMap ID (Nominatim only)
  - `place_rank` (integer): Place importance rank (Nominatim only)
  - `bbox` (object): Bounding box coordinates (when available)

**Usage Examples:**

**Example 1: Geocode a simple city name**

```json
{
  "address": "Paris, France"
}
```

Result: Returns coordinates for Paris city center (48.8566, 2.3522)

**Example 2: Geocode a full street address**

```json
{
  "address": "1600 Pennsylvania Avenue NW, Washington, DC"
}
```

Result: Returns coordinates for the White House (38.8977, -77.0365)

**Example 3: Use Pelias provider for better accuracy**

```json
{
  "address": "Eiffel Tower, Paris",
  "provider": "pelias"
}
```

Result: Returns precise coordinates for the Eiffel Tower with enhanced metadata

**Real-World Scenario: Customer Address Geocoding**

You're building a delivery service and need to geocode customer addresses:

```json
{
  "address": "123 Main Street, Springfield, MA 01101"
}
```

The service returns:
- Exact coordinates for route planning
- Structured address components for database storage
- Confidence score to flag potentially incorrect addresses
- Bounding box for proximity calculations

**Best Practices:**

- Always include city/state/country for better accuracy
- Check the `confidence` score (aim for > 0.7)
- Use structured address components rather than `display_name` for database storage
- Fall back to Nominatim if Pelias is not configured
- Handle empty results gracefully (no results found)

**Rate Limits:**
- Nominatim: 1 request/second (enforced automatically)
- Pelias: Depends on your deployment configuration

---

### reverse_geocode

Convert geographic coordinates into a human-readable address (reverse geocoding).

**Availability:** FREE

**Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `lat` | float | Yes | - | Latitude in decimal degrees (-90 to 90) |
| `lon` | float | Yes | - | Longitude in decimal degrees (-180 to 180) |
| `provider` | string | No | `"nominatim"` | Geocoding provider: `"nominatim"` or `"pelias"` |

**Returns:**

```json
{
  "success": true,
  "data": {
    "display_name": "Tour Eiffel, 5 Avenue Anatole France, Gros-Caillou, 7e, Paris, Île-de-France, France métropolitaine, 75007, France",
    "type": "tourism",
    "class": "attraction",
    "address": {
      "tourism": "Tour Eiffel",
      "house_number": "5",
      "road": "Avenue Anatole France",
      "neighbourhood": "Gros-Caillou",
      "suburb": "7e",
      "city": "Paris",
      "postcode": "75007",
      "country": "France",
      "country_code": "fr"
    },
    "structured": {
      "house_number": "5",
      "road": "Avenue Anatole France",
      "neighbourhood": "Gros-Caillou",
      "city": "Paris",
      "state": "Île-de-France",
      "postcode": "75007",
      "country": "France",
      "country_code": "fr"
    }
  },
  "metadata": {
    "source": "nominatim",
    "lat": 48.8584,
    "lon": 2.2945,
    "osm_type": "way",
    "osm_id": 5013364,
    "place_rank": 30,
    "bbox": {
      "south": 48.8577,
      "north": 48.8591,
      "west": 2.2937,
      "east": 2.2953
    }
  },
  "error": null
}
```

**Response Fields:**

- `success` (boolean): Whether the operation was successful
- `data` (object): Reverse geocoding result
  - `display_name` (string): Full formatted address
  - `type` (string): Location type
  - `class` (string): OpenStreetMap class
  - `address` (object): Raw address components from provider
  - `structured` (object): Standardized address fields
- `metadata` (object): Additional information
  - `source` (string): Provider used
  - `lat` (float): Input latitude
  - `lon` (float): Input longitude
  - `osm_type` (string): OpenStreetMap type
  - `osm_id` (integer): OpenStreetMap ID
  - `bbox` (object): Bounding box

**Usage Examples:**

**Example 1: Find address from GPS coordinates**

```json
{
  "lat": 40.7128,
  "lon": -74.0060
}
```

Result: Returns address in New York City

**Example 2: Reverse geocode with Pelias**

```json
{
  "lat": 51.5074,
  "lon": -0.1278,
  "provider": "pelias"
}
```

Result: Returns address near London city center

**Real-World Scenario: Mobile App Location Tagging**

A user takes a photo with GPS coordinates embedded:

```json
{
  "lat": 48.8584,
  "lon": 2.2945
}
```

Your app uses reverse geocoding to display:
- "Tour Eiffel, Paris, France" as the photo location
- Structured address for search/filter capabilities
- City and country for organizing photo albums

**Best Practices:**

- Use the `structured` object for consistent address formatting
- Check if result is close to input coordinates
- Handle cases where no address is found (ocean, remote areas)
- Use building-level zoom (zoom=18) for precise results with Nominatim
- Cache results for frequently queried coordinates

**Rate Limits:**
- Nominatim: 1 request/second (enforced automatically)
- Pelias: Depends on your deployment

---

## PRO Tools

### batch_geocode

Geocode multiple addresses in a single request with automatic rate limiting and retry logic.

**Availability:** PRO

**Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `addresses` | array[string] | Yes | - | Array of addresses to geocode (max 10 for FREE, unlimited for PRO) |
| `provider` | string | No | `"nominatim"` | Geocoding provider to use |
| `use_cache` | boolean | No | `true` | Use geocode cache for faster results (PRO only) |

**Returns:**

```json
{
  "success": true,
  "data": {
    "results": [
      {
        "index": 0,
        "address": "Paris, France",
        "result": {
          "success": true,
          "data": {
            "lat": 48.8566,
            "lon": 2.3522,
            "display_name": "Paris, Île-de-France, France",
            "confidence": 0.95
          }
        }
      },
      {
        "index": 1,
        "address": "London, UK",
        "result": {
          "success": true,
          "data": {
            "lat": 51.5074,
            "lon": -0.1278,
            "display_name": "London, Greater London, England, United Kingdom",
            "confidence": 0.92
          }
        }
      },
      {
        "index": 2,
        "address": "Invalid Address XYZ123",
        "result": {
          "success": false,
          "error": "No results found for address: Invalid Address XYZ123"
        }
      }
    ],
    "summary": {
      "total": 3,
      "successful": 2,
      "failed": 1,
      "cache_hits": 1,
      "cache_misses": 2
    }
  },
  "metadata": {
    "source": "nominatim",
    "batch_size": 3,
    "rate_limited": true,
    "execution_time_ms": 3421
  },
  "error": null
}
```

**Response Fields:**

- `results` (array): Array of geocoding results
  - `index` (integer): Original position in input array
  - `address` (string): Original input address
  - `result` (object): Individual geocoding result (same format as `geocode` tool)
- `summary` (object): Batch statistics
  - `total` (integer): Total addresses processed
  - `successful` (integer): Successfully geocoded
  - `failed` (integer): Failed attempts
  - `cache_hits` (integer): Results retrieved from cache (PRO)
  - `cache_misses` (integer): Results from API (PRO)

**Usage Examples:**

**Example 1: Batch geocode customer addresses**

```json
{
  "addresses": [
    "123 Main St, Boston, MA",
    "456 Oak Ave, Seattle, WA",
    "789 Pine Rd, Austin, TX"
  ]
}
```

**Example 2: Geocode with cache enabled (PRO)**

```json
{
  "addresses": [
    "Paris, France",
    "London, UK",
    "Berlin, Germany"
  ],
  "use_cache": true
}
```

Result: Frequently requested addresses are returned instantly from cache

**Real-World Scenario: Import Customer Database**

You're importing 5000 customer addresses into your CRM:

1. **Split into batches** of 10 addresses each (500 batches)
2. **Enable caching** to avoid redundant geocoding
3. **Process with rate limiting** to respect provider limits
4. **Track failures** for manual review

PRO features:
- Unlimited batch size (process all 5000 at once)
- Automatic caching reduces API calls by 40-60%
- Webhook notifications when batch completes
- Dashboard to monitor progress

**Best Practices:**

- **FREE tier:** Keep batches to 10 addresses maximum
- **PRO tier:** Use unlimited batches but monitor API quotas
- Enable caching for repeated addresses (e.g., "New York, NY")
- Check `summary.failed` count and review errors
- Store `index` to match results back to original data
- Use retry logic for transient network failures

**Rate Limit Considerations:**

- FREE: 10 addresses/request, limited by Nominatim 1 req/sec
- PRO: Unlimited addresses/request with intelligent rate limiting
- Automatic throttling prevents provider blocking
- Cache reduces actual API calls significantly

---

### poi_search

Search for Points of Interest (POI) by category, name, or location.

**Availability:** PRO

**Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `query` | string | Yes | - | Search query (e.g., "coffee shop", "hospital") |
| `lat` | float | No | - | Center latitude for proximity search |
| `lon` | float | No | - | Center longitude for proximity search |
| `radius_meters` | float | No | `1000` | Search radius in meters (when lat/lon provided) |
| `category` | string | No | - | POI category filter (e.g., "restaurant", "hotel", "pharmacy") |
| `limit` | integer | No | `10` | Maximum number of results (1-100) |
| `provider` | string | No | `"nominatim"` | Geocoding provider to use |

**Supported Categories:**

- **Food & Drink:** restaurant, cafe, bar, fast_food, pub
- **Accommodation:** hotel, motel, hostel, guest_house
- **Healthcare:** hospital, pharmacy, clinic, dentist, doctor
- **Education:** school, university, college, library
- **Transportation:** bus_station, train_station, airport, parking
- **Shopping:** supermarket, convenience, mall, department_store
- **Services:** bank, atm, post_office, police, fire_station
- **Entertainment:** cinema, theater, museum, gallery, park

**Returns:**

```json
{
  "success": true,
  "data": {
    "results": [
      {
        "name": "Starbucks Coffee",
        "lat": 40.7589,
        "lon": -73.9851,
        "display_name": "Starbucks, 1633 Broadway, Manhattan, New York, NY 10019",
        "category": "cafe",
        "type": "amenity",
        "distance_meters": 234.5,
        "address": {
          "house_number": "1633",
          "road": "Broadway",
          "neighbourhood": "Times Square",
          "city": "New York",
          "state": "NY",
          "postcode": "10019",
          "country": "United States"
        }
      },
      {
        "name": "Blue Bottle Coffee",
        "lat": 40.7603,
        "lon": -73.9864,
        "display_name": "Blue Bottle Coffee, 1 Rockefeller Plaza, Manhattan, New York, NY 10020",
        "category": "cafe",
        "type": "amenity",
        "distance_meters": 412.8,
        "address": {
          "house_number": "1",
          "road": "Rockefeller Plaza",
          "city": "New York",
          "state": "NY",
          "postcode": "10020",
          "country": "United States"
        }
      }
    ],
    "summary": {
      "total_results": 2,
      "query": "coffee shop",
      "center": {
        "lat": 40.7589,
        "lon": -73.9851
      },
      "radius_meters": 1000
    }
  },
  "metadata": {
    "source": "nominatim",
    "execution_time_ms": 421
  },
  "error": null
}
```

**Usage Examples:**

**Example 1: Find nearby restaurants**

```json
{
  "query": "restaurant",
  "lat": 40.7589,
  "lon": -73.9851,
  "radius_meters": 500,
  "limit": 20
}
```

**Example 2: Search pharmacies by category**

```json
{
  "query": "pharmacy",
  "lat": 48.8566,
  "lon": 2.3522,
  "category": "pharmacy",
  "radius_meters": 2000
}
```

**Example 3: Find hotels without location (city-wide)**

```json
{
  "query": "hotel near Eiffel Tower, Paris"
}
```

**Real-World Scenario: Travel App POI Discovery**

A user is exploring Times Square and wants to find nearby coffee shops:

1. **Get user location:** (40.7589, -73.9851)
2. **Search POIs:** "coffee shop" within 500m
3. **Display results:** Sorted by distance
4. **Show on map:** Plot results with markers
5. **Add details:** Name, address, distance

PRO features enable:
- Real-time search as user moves
- Category filtering for refined results
- Rich metadata (ratings, hours, photos)
- Integration with maps and directions

**Best Practices:**

- Use `lat`/`lon` for proximity-based search
- Set appropriate `radius_meters` (500-5000m typical)
- Filter by `category` for specific POI types
- Sort results by `distance_meters` for relevance
- Cache popular searches (e.g., "coffee near Times Square")
- Validate POI data before displaying to users

**Rate Limit Considerations:**

- PRO: Higher rate limits for POI search
- Use caching for frequently requested locations
- Implement debouncing for real-time search
- Consider self-hosting for high-volume applications

---

### geocode_autocomplete

Provide address autocomplete suggestions as users type.

**Availability:** PRO

**Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `query` | string | Yes | - | Partial address or place name (minimum 3 characters) |
| `lat` | float | No | - | Latitude for proximity bias |
| `lon` | float | No | - | Longitude for proximity bias |
| `limit` | integer | No | `5` | Maximum suggestions to return (1-10) |
| `country` | string | No | - | Two-letter country code filter (e.g., "US", "FR", "GB") |
| `provider` | string | No | `"pelias"` | Provider (Pelias recommended for autocomplete) |

**Returns:**

```json
{
  "success": true,
  "data": {
    "suggestions": [
      {
        "text": "Paris, Île-de-France, France",
        "magicKey": "pelias:address:fr:paris",
        "lat": 48.8566,
        "lon": 2.3522,
        "type": "city",
        "relevance": 0.98
      },
      {
        "text": "Paris, Texas, United States",
        "magicKey": "pelias:address:us:paris_tx",
        "lat": 33.6609,
        "lon": -95.5555,
        "type": "city",
        "relevance": 0.75
      },
      {
        "text": "Paris Street, Boston, MA, United States",
        "magicKey": "pelias:street:us:boston_paris_st",
        "lat": 42.3601,
        "lon": -71.0589,
        "type": "street",
        "relevance": 0.62
      }
    ],
    "query": "paris",
    "count": 3
  },
  "metadata": {
    "source": "pelias",
    "execution_time_ms": 87
  },
  "error": null
}
```

**Response Fields:**

- `suggestions` (array): Autocomplete suggestions
  - `text` (string): Display text for suggestion
  - `magicKey` (string): Unique identifier for geocoding this suggestion
  - `lat` (float): Latitude of location
  - `lon` (float): Longitude of location
  - `type` (string): Location type (city, street, address, etc.)
  - `relevance` (float): Relevance score (0-1)

**Usage Examples:**

**Example 1: Basic autocomplete**

```json
{
  "query": "123 main"
}
```

Returns suggestions:
- "123 Main Street, Boston, MA"
- "123 Main Avenue, Seattle, WA"
- "123 Main Road, Austin, TX"

**Example 2: Autocomplete with proximity bias**

```json
{
  "query": "star",
  "lat": 40.7589,
  "lon": -73.9851,
  "limit": 5
}
```

Returns suggestions near Times Square:
- "Starbucks, 1633 Broadway, New York"
- "Star Hotel, 42nd Street, New York"
- "Starlite Diner, West 51st Street, New York"

**Example 3: Country-specific autocomplete**

```json
{
  "query": "london",
  "country": "GB",
  "limit": 3
}
```

Returns only UK locations:
- "London, England, United Kingdom"
- "London Road, Liverpool, United Kingdom"
- "Londonderry, Northern Ireland, United Kingdom"

**Real-World Scenario: Address Input Form**

User typing in shipping address field:

```
User types: "1600 penn"
→ API call: {"query": "1600 penn", "country": "US"}
→ Suggestions appear:
  ✓ "1600 Pennsylvania Avenue NW, Washington, DC"
  ✓ "1600 Pennington Road, Trenton, NJ"
  ✓ "1600 Penn Street, Philadelphia, PA"
User selects first option
→ Form auto-fills with complete address
```

**Best Practices:**

- **Minimum 3 characters:** Don't query until user types at least 3 chars
- **Debouncing:** Wait 300-500ms after user stops typing
- **Proximity bias:** Use user location for better suggestions
- **Country filter:** Improve relevance for country-specific forms
- **Cache results:** Store recent queries for instant response
- **Limit suggestions:** 5-7 suggestions provide good UX
- **Show type:** Display location type icon (📍 address, 🏙️ city, 🛣️ street)

**Integration Example (JavaScript):**

```javascript
let debounceTimer;
function handleAddressInput(value) {
  clearTimeout(debounceTimer);

  if (value.length < 3) return;

  debounceTimer = setTimeout(async () => {
    const suggestions = await geocodeAutocomplete({
      query: value,
      lat: userLat,
      lon: userLon,
      country: "US",
      limit: 5
    });
    displaySuggestions(suggestions);
  }, 300);
}
```

**Rate Limit Considerations:**

- Autocomplete generates many requests (each keystroke)
- Use debouncing to reduce API calls by 70-90%
- Cache results for common prefixes
- Consider client-side filtering for very long result sets
- PRO tier provides higher rate limits for interactive use

---

### address_validation

Validate and standardize addresses to ensure data quality.

**Availability:** PRO

**Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `address` | string | Yes | - | Address to validate and standardize |
| `country` | string | No | - | Two-letter country code (e.g., "US", "FR") |
| `strict` | boolean | No | `false` | Strict validation (requires exact match) |

**Returns:**

```json
{
  "success": true,
  "data": {
    "is_valid": true,
    "standardized_address": "1600 Pennsylvania Avenue NW, Washington, DC 20500, United States",
    "components": {
      "house_number": "1600",
      "street": "Pennsylvania Avenue",
      "street_suffix": "NW",
      "city": "Washington",
      "state": "DC",
      "postal_code": "20500",
      "country": "United States",
      "country_code": "US"
    },
    "coordinates": {
      "lat": 38.8977,
      "lon": -77.0365
    },
    "quality": {
      "score": 0.98,
      "level": "rooftop",
      "match_type": "exact"
    },
    "corrections": [
      {
        "field": "street_suffix",
        "original": "nw",
        "corrected": "NW",
        "reason": "standardized_capitalization"
      }
    ]
  },
  "metadata": {
    "source": "pelias",
    "execution_time_ms": 156
  },
  "error": null
}
```

**Quality Levels:**

- **rooftop** (0.95-1.0): Exact building/parcel match
- **range_interpolated** (0.80-0.94): Interpolated from address range
- **street** (0.60-0.79): Street-level match
- **city** (0.40-0.59): City-level match
- **region** (0.20-0.39): State/province level
- **country** (0.0-0.19): Country-level only

**Usage Examples:**

**Example 1: Validate and standardize address**

```json
{
  "address": "1600 penn ave washington dc"
}
```

Returns standardized: "1600 Pennsylvania Avenue NW, Washington, DC 20500"

**Example 2: Strict validation**

```json
{
  "address": "123 Fake Street, Nowhere, ZZ",
  "strict": true
}
```

Returns: `is_valid: false` with error details

**Example 3: Country-specific validation**

```json
{
  "address": "10 Downing Street, London",
  "country": "GB"
}
```

Returns standardized UK address format

**Real-World Scenario: E-commerce Order Validation**

Customer enters shipping address during checkout:

```json
{
  "address": "123 main st apt 4b new york ny 10001"
}
```

Validation response:
```json
{
  "is_valid": true,
  "standardized_address": "123 Main Street, Apartment 4B, New York, NY 10001",
  "quality": {
    "score": 0.95,
    "level": "rooftop"
  },
  "corrections": [
    {"field": "street", "original": "main st", "corrected": "Main Street"},
    {"field": "unit", "original": "apt 4b", "corrected": "Apartment 4B"}
  ]
}
```

Your system:
1. Shows corrected address to customer
2. Asks for confirmation
3. Stores standardized format in database
4. Reduces delivery errors by 40%

**Best Practices:**

- **Validate before storage:** Always validate addresses before saving to database
- **Show corrections:** Display standardized address to user for confirmation
- **Quality threshold:** Set minimum quality score (0.8 recommended)
- **Strict mode for critical data:** Use strict validation for shipping addresses
- **Batch validation:** Validate existing database addresses using batch operations
- **Update UI in real-time:** Validate on blur or form submission
- **Handle ambiguity:** Prompt user to choose when multiple matches found

**Common Corrections:**

- Street abbreviations (St → Street, Ave → Avenue)
- Capitalization (main street → Main Street)
- ZIP+4 codes (10001 → 10001-0001)
- Unit formatting (apt 3 → Apartment 3)
- Directional prefixes (N, S, E, W, NE, NW, SE, SW)

**Rate Limit Considerations:**

- Validate on form submission, not every keystroke
- Cache validation results for same addresses
- Use batch validation for database cleanup
- PRO tier provides higher limits for validation operations

---

### demographics

Get demographic and census data for a location.

**Availability:** PRO

**Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `lat` | float | Yes | - | Latitude of location |
| `lon` | float | Yes | - | Longitude of location |
| `radius_meters` | float | No | `1000` | Radius for demographic aggregation |
| `data_fields` | array[string] | No | All fields | Specific demographic fields to retrieve |

**Available Data Fields:**

- **Population:** total_population, population_density, growth_rate
- **Demographics:** median_age, male_population, female_population
- **Households:** total_households, household_size, family_households
- **Income:** median_income, per_capita_income, poverty_rate
- **Housing:** total_housing_units, owner_occupied, renter_occupied, median_home_value
- **Education:** high_school_grad, bachelor_degree, graduate_degree
- **Employment:** unemployment_rate, labor_force, employed_population
- **Race/Ethnicity:** white, black, asian, hispanic, other

**Returns:**

```json
{
  "success": true,
  "data": {
    "location": {
      "lat": 40.7589,
      "lon": -73.9851,
      "address": "Times Square, Manhattan, New York, NY"
    },
    "demographics": {
      "population": {
        "total_population": 28523,
        "population_density": 42315.7,
        "growth_rate_5yr": 2.3,
        "male_population": 13897,
        "female_population": 14626
      },
      "age": {
        "median_age": 34.2,
        "under_18": 3421,
        "18_to_64": 21456,
        "over_65": 3646
      },
      "households": {
        "total_households": 12456,
        "household_size": 2.29,
        "family_households": 5234
      },
      "income": {
        "median_income": 87340,
        "per_capita_income": 52180,
        "poverty_rate": 12.4
      },
      "housing": {
        "total_housing_units": 13245,
        "owner_occupied": 3421,
        "renter_occupied": 9035,
        "median_home_value": 1245000
      },
      "education": {
        "high_school_grad": 89.2,
        "bachelor_degree": 48.3,
        "graduate_degree": 22.1
      },
      "employment": {
        "unemployment_rate": 4.2,
        "labor_force": 15234,
        "employed_population": 14594
      }
    },
    "radius_meters": 1000,
    "census_year": 2020,
    "data_source": "US Census Bureau"
  },
  "metadata": {
    "execution_time_ms": 234
  },
  "error": null
}
```

**Usage Examples:**

**Example 1: Get all demographics for a location**

```json
{
  "lat": 40.7589,
  "lon": -73.9851,
  "radius_meters": 1000
}
```

**Example 2: Get specific demographic fields**

```json
{
  "lat": 37.7749,
  "lon": -122.4194,
  "data_fields": ["median_income", "median_home_value", "population_density"]
}
```

**Example 3: Larger area demographics**

```json
{
  "lat": 34.0522,
  "lon": -118.2437,
  "radius_meters": 5000
}
```

**Real-World Scenario: Real Estate Investment Analysis**

You're evaluating a property investment opportunity:

```json
{
  "lat": 40.7589,
  "lon": -73.9851,
  "radius_meters": 2000
}
```

Analysis results:
- **Median income:** $87,340 (good purchasing power)
- **Population density:** 42,315/sq km (urban area)
- **Growth rate:** +2.3% (growing market)
- **Renter occupied:** 72% (strong rental demand)
- **Median home value:** $1.245M (high-value market)
- **Education level:** 48% bachelor's degree (professional population)

**Conclusion:** Strong market for high-end rentals targeting young professionals.

**Use Cases:**

1. **Real Estate:**
   - Market analysis for property investment
   - Target demographic for rental properties
   - Pricing strategy based on income levels

2. **Retail/Business:**
   - Site selection for new stores
   - Understand customer demographics
   - Marketing strategy by area

3. **Urban Planning:**
   - Infrastructure needs assessment
   - School and hospital placement
   - Public transportation planning

4. **Marketing:**
   - Target audience analysis
   - Ad campaign geographic targeting
   - Product market fit by region

**Best Practices:**

- **Choose appropriate radius:** 1000m for neighborhood, 5000m for district
- **Request only needed fields:** Faster response, lower cost
- **Cache results:** Demographics change slowly (update quarterly)
- **Combine with geocoding:** Address → Coordinates → Demographics
- **Consider temporal changes:** Use most recent census data
- **Handle missing data:** Not all fields available for all locations

**Data Sources:**

- **United States:** US Census Bureau, American Community Survey (ACS)
- **European Union:** Eurostat
- **United Kingdom:** UK Census
- **Canada:** Statistics Canada
- **Australia:** Australian Bureau of Statistics

**Rate Limit Considerations:**

- Demographics data is computationally expensive
- PRO tier provides reasonable rate limits
- Cache results aggressively (data changes infrequently)
- Consider bulk downloads for large areas

---

## Providers

The GIS MCP Server supports multiple geocoding providers, each with different strengths and capabilities.

### Nominatim (OpenStreetMap)

**Overview:**
- Free, open-source geocoding service
- Based on OpenStreetMap data
- Global coverage with varying quality
- No API key required

**Strengths:**
- ✅ Free and open-source
- ✅ No API key needed
- ✅ Good coverage in Europe
- ✅ Active community updates
- ✅ Supports reverse geocoding
- ✅ Detailed address components

**Limitations:**
- ⚠️ Rate limited (1 request/second)
- ⚠️ Variable accuracy in some regions
- ⚠️ Limited POI data
- ⚠️ No autocomplete optimization
- ⚠️ Slower for batch operations

**Best For:**
- Development and testing
- Low-volume applications
- European addresses
- Self-hosted deployments

**Configuration:**

```bash
NOMINATIM_URL=https://nominatim.openstreetmap.org
NOMINATIM_USER_AGENT=my-app/1.0.0
NOMINATIM_TIMEOUT=10
```

**Rate Limits:**
- Public API: 1 request/second (enforced automatically)
- Self-hosted: No limits (configure your own instance)

### Pelias

**Overview:**
- Modern, fast geocoding engine
- Optimized for autocomplete and POI search
- Multiple data sources (OSM, OpenAddresses, Geonames)
- Requires self-hosting or commercial service

**Strengths:**
- ✅ Excellent autocomplete performance
- ✅ Rich POI database
- ✅ Fast response times
- ✅ Multi-language support
- ✅ Customizable data sources
- ✅ Better structured results

**Limitations:**
- ⚠️ Requires self-hosting or paid service
- ⚠️ More complex setup
- ⚠️ Higher infrastructure costs
- ⚠️ Less detailed address components than Nominatim

**Best For:**
- Production applications
- Interactive autocomplete
- POI search functionality
- High-volume geocoding
- Custom data requirements

**Configuration:**

```bash
PELIAS_URL=https://api.geocode.earth
PELIAS_API_KEY=your-api-key-here
PELIAS_TIMEOUT=5
```

**Rate Limits:**
- Depends on hosting provider or self-hosted configuration
- Commercial services: Varies by plan
- Self-hosted: Configure as needed

### Provider Comparison

| Feature | Nominatim | Pelias |
|---------|-----------|--------|
| **Cost** | Free | Paid/Self-hosted |
| **API Key** | Not required | Required |
| **Rate Limit** | 1 req/sec | Configurable |
| **Autocomplete** | Basic | Excellent |
| **POI Search** | Limited | Rich |
| **Global Coverage** | Good | Good |
| **Address Detail** | Excellent | Good |
| **Response Time** | Moderate | Fast |
| **Best For** | Development | Production |

### Choosing a Provider

**Use Nominatim when:**
- Building prototypes or MVPs
- Low geocoding volume (< 1000/day)
- Budget constraints
- European focus
- No autocomplete needed

**Use Pelias when:**
- Production application
- High geocoding volume
- Autocomplete required
- POI search functionality
- Need fast response times
- Have infrastructure budget

---

## Caching

**Availability:** PRO Feature

The GIS MCP Server includes intelligent geocoding cache to improve performance and reduce API costs.

### How Caching Works

1. **Request received:** User requests geocoding for an address
2. **Cache lookup:** System checks if address was geocoded recently
3. **Cache hit:** Returns cached result instantly (< 10ms)
4. **Cache miss:** Calls geocoding provider API
5. **Store result:** Saves result to cache for future requests

### Cache Storage

**Cloud Storage (PRO):**
- Stored in distributed cache (Redis/Memcached)
- Shared across all your API instances
- Persistent across restarts
- Automatic expiration

**Local Storage (FREE):**
- In-memory cache (limited to single instance)
- Lost on restart
- Limited capacity

### Cache Configuration

```bash
# Enable geocoding cache (PRO only)
GIS_CACHE_ENABLED=true

# Cache TTL in seconds (default: 30 days)
GIS_CACHE_TTL=2592000

# Cache size limit (number of entries)
GIS_CACHE_MAX_SIZE=100000

# Cache storage backend
GIS_CACHE_BACKEND=redis  # Options: redis, memcached, dynamodb

# Redis connection (if using Redis)
GIS_CACHE_REDIS_URL=redis://localhost:6379/0
```

### Cache Key Strategy

Addresses are normalized before caching:

```
Original: "123 Main St, Boston, MA"
Normalized: "123 main street boston ma"
Cache Key: geocode:nominatim:sha256(normalized)
```

Normalization includes:
- Lowercase conversion
- Whitespace normalization
- Abbreviation expansion (St → Street)
- Special character removal

### Cache Statistics

Track cache performance in your PRO dashboard:

```json
{
  "cache_stats": {
    "total_requests": 125000,
    "cache_hits": 87500,
    "cache_misses": 37500,
    "hit_rate": 0.70,
    "avg_response_time_cached_ms": 8,
    "avg_response_time_api_ms": 421,
    "cost_savings_usd": 156.25
  }
}
```

### Cache Benefits

**Performance:**
- 50x faster response times (8ms vs 400ms)
- Reduced latency for users
- Better user experience

**Cost Savings:**
- 70%+ reduction in API calls
- Lower infrastructure costs
- Reduced provider fees

**Reliability:**
- Continue serving results during provider outages
- No rate limit concerns for cached results
- Improved availability

### Cache Management

**Cache Invalidation:**

```bash
# Clear entire cache
gis-mcp cache clear

# Clear specific address
gis-mcp cache delete "123 Main Street, Boston, MA"

# Clear by provider
gis-mcp cache clear --provider nominatim
```

**Cache Warming:**

```bash
# Pre-populate cache with common addresses
gis-mcp cache warm --file addresses.csv
```

### Best Practices

1. **Enable for production:** Always use cache in production (PRO)
2. **Monitor hit rate:** Aim for 60%+ cache hit rate
3. **TTL configuration:** 30 days for stable addresses, 7 days for changing data
4. **Cache warming:** Pre-populate with your most common queries
5. **Invalidation strategy:** Clear cache when address data changes
6. **Size monitoring:** Ensure cache doesn't grow unbounded

---

## Error Handling

All geocoding tools return errors in a consistent format.

### Error Response Structure

```json
{
  "success": false,
  "data": null,
  "metadata": {
    "source": "nominatim"
  },
  "error": {
    "code": "NO_RESULTS_FOUND",
    "message": "No results found for address: 123 Fake Street, Nowhere, ZZ",
    "details": {
      "address": "123 Fake Street, Nowhere, ZZ",
      "provider": "nominatim"
    }
  }
}
```

### Common Error Codes

| Error Code | Description | Resolution |
|------------|-------------|------------|
| `INVALID_ADDRESS` | Address is empty or malformed | Provide a valid address string |
| `NO_RESULTS_FOUND` | No geocoding results found | Check address spelling, add more detail |
| `INVALID_COORDINATES` | Coordinates out of valid range | Lat: -90 to 90, Lon: -180 to 180 |
| `INVALID_PROVIDER` | Unknown geocoding provider | Use "nominatim" or "pelias" |
| `PROVIDER_NOT_CONFIGURED` | Pelias requested but not configured | Set PELIAS_URL environment variable |
| `RATE_LIMIT_EXCEEDED` | Too many requests | Reduce request frequency or upgrade to PRO |
| `NETWORK_ERROR` | Cannot reach geocoding service | Check internet connection, provider status |
| `TIMEOUT` | Request took too long | Retry or increase timeout setting |
| `BATCH_SIZE_EXCEEDED` | Too many addresses in batch | FREE: max 10, PRO: unlimited |
| `AUTHENTICATION_FAILED` | Invalid API key | Check Pelias API key configuration |
| `QUOTA_EXCEEDED` | Monthly quota limit reached | Upgrade plan or reduce usage |

### Error Handling Examples

**Example 1: Handle no results gracefully**

```python
result = await geocode("Some Invalid Address XYZ")
if not result["success"]:
    if result["error"]["code"] == "NO_RESULTS_FOUND":
        # Prompt user to correct address
        show_error("Address not found. Please check spelling.")
    else:
        # Generic error
        show_error("Geocoding failed. Please try again.")
```

**Example 2: Retry on network errors**

```python
async def geocode_with_retry(address, max_retries=3):
    for attempt in range(max_retries):
        result = await geocode(address)
        if result["success"]:
            return result
        if result["error"]["code"] == "NETWORK_ERROR":
            await asyncio.sleep(2 ** attempt)  # Exponential backoff
            continue
        break
    return result
```

**Example 3: Fallback to alternative provider**

```python
result = await geocode(address, provider="pelias")
if not result["success"] and result["error"]["code"] == "PROVIDER_NOT_CONFIGURED":
    # Fallback to Nominatim
    result = await geocode(address, provider="nominatim")
```

### Best Practices

1. **Always check success:** Never assume geocoding succeeded
2. **Handle specific errors:** Different error codes need different handling
3. **Provide user feedback:** Show meaningful messages, not error codes
4. **Implement retry logic:** Network errors are often transient
5. **Log errors:** Track errors for monitoring and debugging
6. **Fallback strategies:** Have alternative providers or cached data
7. **Rate limit handling:** Implement backoff for rate limit errors
8. **Timeout configuration:** Set appropriate timeouts for your use case

---

## Best Practices

### Address Quality

**Input Validation:**
- Minimum 3 characters for search queries
- Include city, state, country for better accuracy
- Avoid special characters and emojis
- Use proper address formatting

**Examples:**

✅ Good: "123 Main Street, Boston, MA 02108"
❌ Bad: "123 main"

✅ Good: "Eiffel Tower, Paris, France"
❌ Bad: "eiffel"

### Performance Optimization

**Use Caching (PRO):**
```json
{
  "addresses": ["New York, NY", "Los Angeles, CA"],
  "use_cache": true
}
```

**Batch Processing:**
- Group multiple addresses into single requests
- Use `batch_geocode` instead of individual `geocode` calls
- Process during off-peak hours when possible

**Debouncing:**
```javascript
// Wait 300ms after user stops typing before geocoding
const debouncedGeocode = debounce(geocode, 300);
```

### Error Handling

**Confidence Scores:**
```python
result = await geocode("123 Main St")
if result["metadata"]["confidence"] < 0.7:
    # Low confidence - ask user to verify
    prompt_user_verification(result["data"]["display_name"])
```

**Multiple Results:**
```python
# Use batch_geocode to try multiple variations
variations = [
    "123 Main St, Boston, MA",
    "123 Main Street, Boston, Massachusetts",
    "123 Main, Boston"
]
results = await batch_geocode(variations)
best_result = max(results, key=lambda r: r["metadata"]["confidence"])
```

### Rate Limit Management

**FREE Tier:**
- Max 1 request/second for Nominatim
- Implement client-side throttling
- Cache common addresses

**PRO Tier:**
- Higher limits but still monitor usage
- Use webhooks for batch operations
- Enable caching for 70%+ reduction in API calls

### Security

**API Key Protection:**
```bash
# Never commit API keys to version control
echo "PELIAS_API_KEY=your-key-here" >> .env
echo ".env" >> .gitignore
```

**Input Sanitization:**
```python
def sanitize_address(address: str) -> str:
    # Remove potentially dangerous characters
    address = re.sub(r'[<>{}[\]\\]', '', address)
    # Limit length
    return address[:200]
```

### Data Privacy

**GDPR Compliance:**
- Only store geocoding results if necessary
- Anonymize location data when possible
- Provide user opt-out mechanisms
- Clear data on user request

**Minimization:**
```python
# Don't store full address if coordinates are sufficient
geocode_result = await geocode(user_address)
# Store only coordinates, not address
store_user_location(geocode_result["data"]["lat"], geocode_result["data"]["lon"])
```

---

## Common Use Cases

### Real Estate

**Property Search by Address:**
```python
# Geocode property address
property = await geocode("123 Oak Street, Portland, OR 97201")

# Get demographic data
demographics = await get_demographics(
    property["data"]["lat"],
    property["data"]["lon"],
    radius_meters=1000
)

# Find nearby POIs
schools = await poi_search(
    "school",
    lat=property["data"]["lat"],
    lon=property["data"]["lon"],
    radius_meters=2000
)

# Present to buyer
display_property_info(property, demographics, schools)
```

**Market Analysis:**
```python
# Batch geocode all properties in portfolio
addresses = load_portfolio_addresses()
results = await batch_geocode(addresses)

# Enrich with demographics
for result in results:
    demo = await get_demographics(
        result["data"]["lat"],
        result["data"]["lon"]
    )
    result["demographics"] = demo

# Analyze trends
analyze_market_trends(results)
```

### Logistics & Delivery

**Route Planning:**
```python
# Geocode delivery addresses
orders = [
    "123 Main St, Boston, MA",
    "456 Oak Ave, Boston, MA",
    "789 Pine Rd, Boston, MA"
]
locations = await batch_geocode(orders)

# Calculate optimal route
route = optimize_delivery_route(locations)

# Estimate delivery times
for stop in route:
    eta = calculate_eta(previous_stop, stop)
    notify_customer(stop["address"], eta)
```

**Service Area Mapping:**
```python
# Define warehouse location
warehouse = await geocode("100 Warehouse Dr, Seattle, WA")

# Calculate 30-minute delivery radius
service_area = await calculate_isochrone(
    lat=warehouse["data"]["lat"],
    lon=warehouse["data"]["lon"],
    time_minutes=30,
    profile="driving"
)

# Check if customer is within service area
customer = await geocode(customer_address)
is_deliverable = point_in_polygon(customer, service_area)
```

### Marketing & Analytics

**Geo-targeted Campaigns:**
```python
# Find high-value neighborhoods
target_coords = [
    (40.7589, -73.9851),  # Times Square
    (34.0522, -118.2437),  # Downtown LA
    (41.8781, -87.6298)    # Chicago Loop
]

for lat, lon in target_coords:
    # Get demographics
    demo = await get_demographics(lat, lon, radius_meters=2000)

    # Check if median income > $80k
    if demo["demographics"]["income"]["median_income"] > 80000:
        add_to_campaign_target(lat, lon)
```

**Store Location Analysis:**
```python
# Analyze potential store location
location = await geocode("500 Main St, Austin, TX")

# Get demographics
demo = await get_demographics(
    location["data"]["lat"],
    location["data"]["lon"],
    radius_meters=3000
)

# Find competing stores
competitors = await poi_search(
    "coffee shop",
    lat=location["data"]["lat"],
    lon=location["data"]["lon"],
    radius_meters=1000
)

# Make recommendation
if demo["population"]["total"] > 20000 and len(competitors) < 5:
    recommend_location(location, "Good opportunity")
```

### Urban Planning

**Accessibility Analysis:**
```python
# Find underserved areas
city_center = await geocode("City Hall, Portland, OR")

# Calculate hospital coverage
hospitals = await poi_search(
    "hospital",
    lat=city_center["data"]["lat"],
    lon=city_center["data"]["lon"],
    radius_meters=10000
)

# Generate 15-minute isochrones for each hospital
coverage_areas = []
for hospital in hospitals:
    isochrone = await calculate_isochrone(
        lat=hospital["lat"],
        lon=hospital["lon"],
        time_minutes=15,
        profile="driving"
    )
    coverage_areas.append(isochrone)

# Identify gaps in coverage
gaps = find_coverage_gaps(coverage_areas, city_boundary)
```

**Demographic Analysis:**
```python
# Compare different neighborhoods
neighborhoods = [
    "Downtown Seattle",
    "Capitol Hill, Seattle",
    "Ballard, Seattle"
]

for neighborhood in neighborhoods:
    location = await geocode(neighborhood)
    demo = await get_demographics(
        location["data"]["lat"],
        location["data"]["lon"],
        radius_meters=2000
    )

    # Store for comparison
    compare_neighborhoods(neighborhood, demo)
```

---

## Rate Limits and Performance

### Nominatim Rate Limits

**Public API:**
- **Limit:** 1 request per second
- **Enforcement:** Automatic (server-side)
- **Burst:** No burst allowance
- **Daily limit:** No hard limit (but respect 1/sec)

**Best Practices:**
- Use `batch_geocode` to process multiple addresses with automatic rate limiting
- Cache results for frequently used addresses
- Self-host for higher volume needs

**Self-Hosting:**
- **Limit:** Configure as needed
- **Performance:** 50-100 requests/second on modern hardware
- **Cost:** Server costs + maintenance
- **Setup:** See [Nominatim Installation Guide](https://nominatim.org/release-docs/latest/admin/Installation/)

### Pelias Rate Limits

**Commercial Services:**
- Varies by provider (Geocode Earth, Mapbox, etc.)
- Typically 100-1000 requests/second
- Monthly quota limits
- Overage charges apply

**Self-Hosted:**
- **Limit:** Hardware-dependent
- **Performance:** 200-500 requests/second on good hardware
- **Cost:** Higher infrastructure requirements than Nominatim
- **Setup:** See [Pelias Documentation](https://github.com/pelias/pelias)

### GIS MCP Server Rate Limits

**FREE Tier:**
- Nominatim: 1 request/second (enforced)
- Batch geocoding: Max 10 addresses per request
- No caching
- No priority support

**PRO Tier:**
- Higher rate limits (configured per account)
- Unlimited batch geocoding
- Intelligent caching (70%+ reduction in API calls)
- Priority API access
- Webhook support for async operations

### Performance Tips

**Batch Operations:**
```python
# ❌ Slow: 10 seconds for 10 addresses (1/sec rate limit)
for address in addresses:
    result = await geocode(address)
    process(result)

# ✅ Fast: 10 seconds for 10 addresses (single request)
results = await batch_geocode(addresses)
for result in results:
    process(result)
```

**Caching (PRO):**
```python
# First request: 400ms (API call)
result1 = await geocode("Paris, France", use_cache=True)

# Second request: 8ms (cached)
result2 = await geocode("Paris, France", use_cache=True)

# 50x faster!
```

**Parallel Processing:**
```python
import asyncio

# Process multiple batches in parallel (respecting rate limits)
batch_1 = geocode_batch(addresses[0:10])
batch_2 = geocode_batch(addresses[10:20])
batch_3 = geocode_batch(addresses[20:30])

results = await asyncio.gather(batch_1, batch_2, batch_3)
```

---

**Last Updated:** December 4, 2025
**Version:** 1.0.0
**PRO Features:** [Upgrade to PRO](https://gis-mcp.com/pro) for unlimited geocoding, caching, and advanced features.
