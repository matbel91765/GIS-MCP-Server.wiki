# Statistics Tools

This document provides comprehensive documentation for the spatial statistics tools in the GIS MCP Server. All spatial statistics tools are **PRO features** that require the optional PySAL dependencies.

## Table of Contents

- [Installation](#installation)
- [Overview](#overview)
- [Tool Reference](#tool-reference)
  - [moran_i](#moran_i)
  - [local_moran](#local_moran)
  - [getis_ord](#getis_ord)
  - [spatial_weights](#spatial_weights)
- [Theoretical Foundations](#theoretical-foundations)
  - [Spatial Autocorrelation Theory](#spatial-autocorrelation-theory)
  - [LISA Analysis](#lisa-analysis)
  - [Hot Spot Analysis](#hot-spot-analysis)
  - [Spatial Weights](#spatial-weights-theory)
- [Real-World Applications](#real-world-applications)
- [Visualization Recommendations](#visualization-recommendations)
- [Statistical Interpretation Guide](#statistical-interpretation-guide)
- [Best Practices](#best-practices)

---

## Installation

To use spatial statistics tools, install the statistics dependencies:

```bash
pip install gis-mcp-server[statistics]
```

This installs:
- **PySAL** (Python Spatial Analysis Library) - Core spatial statistics
- **GeoPandas** - Geospatial data manipulation
- **NumPy** - Numerical computing

---

## Overview

Spatial statistics tools help you understand **spatial patterns** in your data:

- **Is there clustering?** Do high values tend to cluster together?
- **Where are the clusters?** Identify specific hot spots and cold spots
- **Are patterns significant?** Statistical tests to validate findings
- **What's the spatial structure?** Understand neighbor relationships

These tools are essential for:
- Crime pattern analysis
- Disease surveillance
- Real estate market analysis
- Environmental monitoring
- Economic development planning

---

## Tool Reference

### moran_i

Calculate Global Moran's I statistic to measure overall spatial autocorrelation across your entire dataset.

**PRO Feature** - Requires `pip install gis-mcp-server[statistics]`

**Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `features` | object | Yes | - | GeoJSON FeatureCollection with polygons or points |
| `value_field` | string | Yes | - | Property name containing numeric values to analyze |
| `weight_type` | string | No | `"queen"` | Spatial weights type: `"queen"`, `"rook"`, or `"knn"` |
| `permutations` | int | No | `999` | Number of permutations for significance testing |

**Returns:**

```json
{
  "success": true,
  "data": {
    "morans_i": 0.685432,
    "expected_i": -0.010204,
    "variance": 0.003456,
    "z_score": 11.8345,
    "p_value": 0.0001,
    "significant_at_005": true,
    "interpretation": "Significant positive spatial autocorrelation (clustering)"
  },
  "metadata": {
    "value_field": "crime_rate",
    "weight_type": "queen",
    "permutations": 999,
    "n_features": 98
  }
}
```

**Response Fields:**

- `morans_i` (float): Moran's I statistic (-1 to +1)
  - **+1**: Perfect clustering of similar values
  - **0**: Random spatial pattern
  - **-1**: Perfect dispersion (checkerboard pattern)
- `expected_i` (float): Expected value under spatial randomness (typically near 0)
- `variance` (float): Variance of the statistic
- `z_score` (float): Standardized z-score for significance testing
- `p_value` (float): Probability that pattern is random (p < 0.05 = significant)
- `significant_at_005` (boolean): Whether significant at 95% confidence level
- `interpretation` (string): Human-readable interpretation

**Example Usage:**

```json
{
  "features": {
    "type": "FeatureCollection",
    "features": [
      {
        "type": "Feature",
        "geometry": {
          "type": "Polygon",
          "coordinates": [[[-122.4, 37.8], [-122.3, 37.8], ...]]
        },
        "properties": {
          "neighborhood": "Downtown",
          "crime_rate": 45.2,
          "population": 12000
        }
      }
    ]
  },
  "value_field": "crime_rate",
  "weight_type": "queen",
  "permutations": 999
}
```

**Interpretation Guide:**

| Moran's I Range | Pattern | Interpretation |
|-----------------|---------|----------------|
| 0.7 to 1.0 | Strong clustering | Very similar values are strongly clustered together |
| 0.3 to 0.7 | Moderate clustering | Some tendency for similar values to cluster |
| -0.3 to 0.3 | Random | No clear spatial pattern |
| -0.7 to -0.3 | Moderate dispersion | Some tendency for dissimilar values to be near each other |
| -1.0 to -0.7 | Strong dispersion | Strong checkerboard pattern |

**Use Cases:**

- Determine if disease rates show spatial clustering
- Test if income levels cluster in neighborhoods
- Identify if environmental pollution has spatial patterns
- Validate spatial assumptions before modeling

---

### local_moran

Calculate Local Moran's I (LISA - Local Indicators of Spatial Association) to identify specific locations of clusters and outliers.

**PRO Feature** - Requires `pip install gis-mcp-server[statistics]`

**Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `features` | object | Yes | - | GeoJSON FeatureCollection |
| `value_field` | string | Yes | - | Property name for numeric values |
| `weight_type` | string | No | `"queen"` | Spatial weights: `"queen"`, `"rook"`, or `"knn"` |
| `permutations` | int | No | `999` | Number of permutations for testing |

**Returns:**

```json
{
  "success": true,
  "data": {
    "local_statistics": [
      {
        "feature_index": 0,
        "local_i": 2.345678,
        "z_score": 3.2145,
        "p_value": 0.0013,
        "quadrant": 1,
        "cluster_type": "High-High",
        "significant": true
      },
      {
        "feature_index": 1,
        "local_i": -0.234567,
        "z_score": -0.5432,
        "p_value": 0.5871,
        "quadrant": 3,
        "cluster_type": "Not significant",
        "significant": false
      }
    ],
    "cluster_summary": {
      "High-High (hot spots)": 12,
      "Low-Low (cold spots)": 8,
      "High-Low (outliers)": 3,
      "Low-High (outliers)": 2,
      "Not significant": 73
    },
    "total_significant": 25
  },
  "metadata": {
    "value_field": "crime_rate",
    "weight_type": "queen",
    "permutations": 999,
    "n_features": 98
  }
}
```

**Response Fields:**

For each feature:
- `feature_index` (int): Index in the original FeatureCollection
- `local_i` (float): Local Moran's I value for this feature
- `z_score` (float): Standardized score for significance
- `p_value` (float): Statistical significance (p < 0.05 = significant)
- `quadrant` (int): Quadrant classification (1-4)
  - **1**: High-High (hot spot)
  - **2**: Low-High (outlier)
  - **3**: Low-Low (cold spot)
  - **4**: High-Low (outlier)
- `cluster_type` (string): Human-readable cluster classification
- `significant` (boolean): Statistical significance at 95% confidence

Summary statistics:
- `cluster_summary`: Count of each cluster type
- `total_significant`: Total number of statistically significant features

**Cluster Types Explained:**

| Type | Value | Neighbors | Meaning | Example |
|------|-------|-----------|---------|---------|
| **High-High** | High | High | Hot spot - cluster of high values | Affluent neighborhood surrounded by affluent areas |
| **Low-Low** | Low | Low | Cold spot - cluster of low values | Low-crime area surrounded by low-crime areas |
| **High-Low** | High | Low | Spatial outlier | High-crime area surrounded by low-crime areas |
| **Low-High** | Low | High | Spatial outlier | Low-crime area surrounded by high-crime areas |

**Example Usage:**

```json
{
  "features": {
    "type": "FeatureCollection",
    "features": [...]
  },
  "value_field": "median_income",
  "weight_type": "queen",
  "permutations": 999
}
```

**Visualization Tips:**

Map cluster types with distinct colors:
- **Red/Hot colors**: High-High clusters (hot spots)
- **Blue/Cold colors**: Low-Low clusters (cold spots)
- **Orange**: High-Low outliers
- **Light blue**: Low-High outliers
- **Gray**: Not significant

**Use Cases:**

- Identify specific neighborhoods with high crime clustering
- Find disease outbreak hot spots in public health
- Locate clusters of poverty or wealth
- Detect environmental contamination zones
- Target interventions to specific areas

---

### getis_ord

Calculate Getis-Ord Gi* statistic for hot spot analysis. This is an alternative to LISA that focuses specifically on identifying statistically significant spatial clusters of high and low values.

**PRO Feature** - Requires `pip install gis-mcp-server[statistics]`

**Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `features` | object | Yes | - | GeoJSON FeatureCollection |
| `value_field` | string | Yes | - | Property name for numeric values |
| `weight_type` | string | No | `"distance"` | Weights type: `"distance"` or `"queen"` |
| `threshold` | float | No | Auto-calculated | Distance threshold for distance-based weights (in meters) |
| `permutations` | int | No | `999` | Number of permutations for significance testing |

**Returns:**

```json
{
  "success": true,
  "data": {
    "local_statistics": [
      {
        "feature_index": 0,
        "gi_star": 3.456789,
        "z_score": 4.2145,
        "p_value": 0.0001,
        "spot_type": "Hot spot",
        "confidence": "99%"
      },
      {
        "feature_index": 1,
        "gi_star": -2.345678,
        "z_score": -3.1234,
        "p_value": 0.0018,
        "spot_type": "Cold spot",
        "confidence": "99%"
      },
      {
        "feature_index": 2,
        "gi_star": 0.123456,
        "z_score": 0.4567,
        "p_value": 0.6478,
        "spot_type": "Not significant",
        "confidence": "Not significant"
      }
    ],
    "summary": {
      "hot_spots": 15,
      "cold_spots": 9,
      "not_significant": 74
    }
  },
  "metadata": {
    "value_field": "crime_rate",
    "weight_type": "distance",
    "threshold": 5000.0,
    "permutations": 999,
    "n_features": 98
  }
}
```

**Response Fields:**

For each feature:
- `feature_index` (int): Index in the original FeatureCollection
- `gi_star` (float): Getis-Ord Gi* statistic
- `z_score` (float): Standardized z-score
  - **Positive z-scores**: Feature is surrounded by high values (hot spot)
  - **Negative z-scores**: Feature is surrounded by low values (cold spot)
- `p_value` (float): Statistical significance
- `spot_type` (string): Classification as "Hot spot", "Cold spot", or "Not significant"
- `confidence` (string): Confidence level
  - **"99%"**: p < 0.01 (very high confidence)
  - **"95%"**: p < 0.05 (high confidence)
  - **"90%"**: p < 0.10 (moderate confidence)
  - **"Not significant"**: p >= 0.10

Summary:
- `hot_spots`: Count of statistically significant hot spots
- `cold_spots`: Count of statistically significant cold spots
- `not_significant`: Features showing no significant clustering

**Z-Score Interpretation:**

| Z-Score Range | Confidence | Interpretation |
|---------------|------------|----------------|
| > 2.58 | 99% | Very strong hot spot |
| 1.96 to 2.58 | 95% | Strong hot spot |
| 1.65 to 1.96 | 90% | Moderate hot spot |
| -1.65 to 1.65 | Not significant | Random pattern |
| -1.96 to -1.65 | 90% | Moderate cold spot |
| -2.58 to -1.96 | 95% | Strong cold spot |
| < -2.58 | 99% | Very strong cold spot |

**Example Usage:**

```json
{
  "features": {
    "type": "FeatureCollection",
    "features": [...]
  },
  "value_field": "disease_cases",
  "weight_type": "distance",
  "threshold": 5000,
  "permutations": 999
}
```

**Getis-Ord vs. Local Moran's I:**

| Aspect | Getis-Ord Gi* | Local Moran's I (LISA) |
|--------|---------------|------------------------|
| **Focus** | Hot and cold spots only | Clusters AND outliers |
| **Includes center** | Yes (Gi* includes focal feature) | No (only neighbors) |
| **Outlier detection** | No | Yes (High-Low, Low-High) |
| **Best for** | Finding concentrated areas | Understanding full spatial pattern |
| **Default weights** | Distance-based | Contiguity-based |

**Use Cases:**

- Identify crime hot spots for police patrol allocation
- Find disease outbreak epicenters
- Locate zones of high pollution concentration
- Detect areas of concentrated economic activity
- Prioritize emergency service locations

**Visualization Tips:**

Use a diverging color scheme:
- **Dark red**: 99% confidence hot spots (z > 2.58)
- **Red**: 95% confidence hot spots (z: 1.96-2.58)
- **Light red**: 90% confidence hot spots (z: 1.65-1.96)
- **White/Gray**: Not significant
- **Light blue**: 90% confidence cold spots (z: -1.96 to -1.65)
- **Blue**: 95% confidence cold spots (z: -2.58 to -1.96)
- **Dark blue**: 99% confidence cold spots (z < -2.58)

---

### spatial_weights

Create a spatial weights matrix that defines neighbor relationships between features. Spatial weights are fundamental to all spatial statistics calculations.

**PRO Feature** - Requires `pip install gis-mcp-server[statistics]`

**Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `features` | object | Yes | - | GeoJSON FeatureCollection |
| `weight_type` | string | No | `"queen"` | Type of weights: `"queen"`, `"rook"`, `"knn"`, or `"distance"` |
| `k` | int | No | `5` | Number of neighbors for KNN weights |
| `threshold` | float | No | Auto-calculated | Distance threshold for distance-band weights (meters) |

**Returns:**

```json
{
  "success": true,
  "data": {
    "weight_type": "queen",
    "description": "Queen contiguity (shared edge or vertex)",
    "n_features": 98,
    "n_nonzero": 534,
    "min_neighbors": 2,
    "max_neighbors": 8,
    "mean_neighbors": 5.45,
    "islands": 0
  },
  "metadata": {
    "weight_type": "queen"
  }
}
```

**Response Fields:**

- `weight_type` (string): Type of spatial weights used
- `description` (string): Human-readable description
- `n_features` (int): Number of features in the dataset
- `n_nonzero` (int): Total number of neighbor relationships
- `min_neighbors` (int): Minimum neighbor count for any feature
- `max_neighbors` (int): Maximum neighbor count for any feature
- `mean_neighbors` (float): Average number of neighbors per feature
- `islands` (int): Features with zero neighbors (isolated features)
- `k` (int): Number of neighbors (only for KNN)
- `threshold` (float): Distance threshold (only for distance-based)

**Weight Types Explained:**

### 1. Queen Contiguity

Features are neighbors if they share an edge OR a vertex (corner).

```
┌─────┬─────┐
│  A  │  B  │  A and B are neighbors (shared edge)
├─────┼─────┤
│  C  │  D  │  A and D are neighbors (shared vertex)
└─────┴─────┘
```

**Best for:** Polygon data (census tracts, countries, administrative zones)

**Example:**
```json
{
  "features": {...},
  "weight_type": "queen"
}
```

### 2. Rook Contiguity

Features are neighbors only if they share an edge (not just a corner).

```
┌─────┬─────┐
│  A  │  B  │  A and B are neighbors (shared edge)
├─────┼─────┤
│  C  │  D  │  A and D are NOT neighbors (only touch at corner)
└─────┴─────┘
```

**Best for:** Grid data where diagonal connections don't matter

**Example:**
```json
{
  "features": {...},
  "weight_type": "rook"
}
```

### 3. K-Nearest Neighbors (KNN)

Each feature has exactly K nearest neighbors based on distance between centroids.

**Advantages:**
- Every feature has the same number of neighbors
- Works with point data
- No islands (isolated features)

**Best for:** Point data, ensuring consistent neighbor counts

**Example:**
```json
{
  "features": {...},
  "weight_type": "knn",
  "k": 5
}
```

### 4. Distance Band

Features are neighbors if their centroids are within a specified distance threshold.

**Advantages:**
- Based on actual geographic proximity
- Works with any geometry type
- Reflects real-world distance relationships

**Disadvantages:**
- Can create islands if threshold too small
- Variable neighbor counts

**Best for:** Distance-based phenomena (disease spread, pollution dispersion)

**Example:**
```json
{
  "features": {...},
  "weight_type": "distance",
  "threshold": 5000
}
```

**Choosing the Right Weight Type:**

| Data Type | Recommended Weight | Reason |
|-----------|-------------------|--------|
| Census tracts, districts | Queen contiguity | Standard for areal units |
| Grid cells, raster | Rook contiguity | Natural for grid structure |
| Point locations (stores, houses) | KNN or distance | Point data has no edges to share |
| Disease spread, pollution | Distance band | Reflects actual geographic proximity |
| Irregular polygons with gaps | KNN | Avoids islands |

**Example Usage:**

```json
{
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
          "tract_id": "001",
          "population": 5000
        }
      }
    ]
  },
  "weight_type": "queen"
}
```

**Understanding Islands:**

Features with zero neighbors (islands) can occur when:
- Distance threshold is too small
- Features are geographically isolated
- Polygon topology has gaps

**Solution:** Use KNN weights or increase distance threshold.

---

## Theoretical Foundations

### Spatial Autocorrelation Theory

**Definition:** Spatial autocorrelation measures the degree to which nearby or adjacent features have similar values.

**Tobler's First Law of Geography:**
> "Everything is related to everything else, but near things are more related than distant things."

**Why Spatial Autocorrelation Matters:**

1. **Violates Statistical Independence:** Traditional statistics assume observations are independent. Spatial data often violates this assumption because nearby locations influence each other.

2. **Reveals Processes:** Spatial patterns reflect underlying processes:
   - Crime clustering may indicate gang territories or socioeconomic factors
   - Disease clustering suggests contagion or environmental exposure
   - Income clustering shows segregation or housing patterns

3. **Improves Modeling:** Understanding spatial structure helps build better predictive models and avoid biased estimates.

**Positive vs. Negative Autocorrelation:**

**Positive Autocorrelation (Clustering):**
- Similar values cluster together
- High values near high values, low near low
- Common in nature and human systems
- Examples: Income levels, vegetation density

```
High-High-High-High-High
Low-Low-Low-Low-Low
```

**Negative Autocorrelation (Dispersion):**
- Dissimilar values near each other
- Checkerboard pattern
- Rare in nature, more common in planned systems
- Examples: Competitive businesses, planned diversity

```
High-Low-High-Low-High
Low-High-Low-High-Low
```

**Measuring Spatial Autocorrelation:**

**Global Moran's I Formula:**

```
I = (n/S₀) × [Σᵢ Σⱼ wᵢⱼ(xᵢ - x̄)(xⱼ - x̄)] / [Σᵢ(xᵢ - x̄)²]
```

Where:
- n = number of features
- wᵢⱼ = spatial weight between features i and j
- xᵢ = value at feature i
- x̄ = mean value
- S₀ = sum of all weights

**Interpretation:**

| Moran's I | Interpretation | Example |
|-----------|----------------|---------|
| +1 | Perfect positive autocorrelation | All high values together, all low values together |
| +0.7 to +1 | Strong clustering | Wealth segregation in neighborhoods |
| +0.3 to +0.7 | Moderate clustering | Regional patterns in climate data |
| -0.3 to +0.3 | Random distribution | No spatial pattern |
| -0.7 to -0.3 | Moderate dispersion | Competition patterns |
| -1 | Perfect negative autocorrelation | Checkerboard pattern |

**Statistical Significance:**

The **p-value** tells us if the pattern is statistically significant or could occur by chance:

- **p < 0.01:** Very strong evidence of pattern (99% confidence)
- **p < 0.05:** Strong evidence of pattern (95% confidence)
- **p < 0.10:** Moderate evidence of pattern (90% confidence)
- **p >= 0.10:** Pattern could easily occur by random chance

**Example Interpretation:**

```
Moran's I = 0.68, z-score = 11.8, p-value = 0.0001
```

**Interpretation:** There is very strong positive spatial autocorrelation. High crime rates cluster together and low crime rates cluster together. This pattern is extremely unlikely to occur by random chance (p < 0.0001), providing 99%+ confidence in the clustering.

---

### LISA Analysis

**Local Indicators of Spatial Association (LISA)** identify WHERE clusters and outliers occur, decomposing global patterns into local patterns.

**Definition:**

While Global Moran's I tells you IF there's clustering overall, LISA tells you WHERE specific clusters are located.

**LISA Formula:**

```
Iᵢ = (xᵢ - x̄) × Σⱼ wᵢⱼ(xⱼ - x̄)
```

For each feature i:
- Compare its value to the mean
- Compare its neighbors' values to the mean
- Multiply these deviations

**The Four LISA Quadrants:**

LISA classifies each feature into one of four categories based on its value and its neighbors' values:

```
                Neighbors HIGH
                     │
        Low-High     │    High-High
        (Outlier)    │    (Hot Spot)
    ─────────────────┼─────────────────
        Low-Low      │    High-Low
       (Cold Spot)   │    (Outlier)
                     │
                Neighbors LOW
```

### 1. High-High (HH) - Hot Spots

**Definition:** High value surrounded by high values

**Characteristics:**
- Local Moran's I > 0
- Feature value > mean
- Neighbor values > mean
- Statistically significant positive association

**Examples:**
- Affluent neighborhood surrounded by affluent neighborhoods
- Disease outbreak epicenter with high surrounding rates
- Concentrated pollution zone with contaminated adjacent areas
- Dense urban core with high surrounding density

**Interpretation:** Core of a cluster. This is a true hot spot where high values reinforce each other.

### 2. Low-Low (LL) - Cold Spots

**Definition:** Low value surrounded by low values

**Characteristics:**
- Local Moran's I > 0
- Feature value < mean
- Neighbor values < mean
- Statistically significant positive association

**Examples:**
- Low-crime neighborhood in a safe region
- Rural area with low surrounding population
- Low-pollution zone in clean region
- Economically depressed area surrounded by poverty

**Interpretation:** Core of a cluster of low values. These areas share similar low characteristics with their neighbors.

### 3. High-Low (HL) - Spatial Outliers

**Definition:** High value surrounded by low values

**Characteristics:**
- Local Moran's I < 0
- Feature value > mean
- Neighbor values < mean
- Statistically significant negative association

**Examples:**
- Luxury development in otherwise poor neighborhood
- High crime area surrounded by low crime
- Contaminated site in otherwise clean region
- Skyscraper in low-rise neighborhood

**Interpretation:** Spatial anomaly. This feature doesn't fit the pattern of its surroundings. May indicate:
- Recent change or transition
- Unique local condition
- Data error
- Important intervention point

### 4. Low-High (LH) - Spatial Outliers

**Definition:** Low value surrounded by high values

**Characteristics:**
- Local Moran's I < 0
- Feature value < mean
- Neighbor values > mean
- Statistically significant negative association

**Examples:**
- Park (low population) in dense urban area
- Safe pocket in high-crime region
- Clean site surrounded by pollution
- Affordable housing in expensive neighborhood

**Interpretation:** Another type of spatial anomaly. May represent:
- Protected or special-use areas
- Successful local interventions
- Transition zones
- Resilient pockets

### Statistical Significance in LISA

Not all cluster classifications are meaningful. We test statistical significance using:

**Permutation Tests:**
1. Randomly shuffle values across locations many times (e.g., 999 permutations)
2. Calculate Local Moran's I for each permutation
3. Compare actual value to distribution of random values
4. Calculate p-value: proportion of random values more extreme than actual

**Significance Levels:**
- **p < 0.01:** 99% confidence - very strong evidence
- **p < 0.05:** 95% confidence - strong evidence (standard threshold)
- **p < 0.10:** 90% confidence - moderate evidence
- **p >= 0.10:** Not statistically significant

**Example Interpretation:**

```json
{
  "feature_index": 42,
  "local_i": 3.456,
  "z_score": 4.21,
  "p_value": 0.0001,
  "cluster_type": "High-High",
  "significant": true
}
```

**Translation:** Feature 42 is a statistically significant hot spot (High-High cluster) with 99%+ confidence. This high-value feature surrounded by high-value neighbors is extremely unlikely to occur by random chance.

---

### Hot Spot Analysis

**Getis-Ord Gi* statistic** provides an alternative approach to identifying spatial clusters, focusing specifically on hot spots and cold spots.

**Key Differences from LISA:**

| Aspect | Getis-Ord Gi* | Local Moran's I |
|--------|---------------|-----------------|
| **Includes focal feature** | Yes | No |
| **Identifies outliers** | No | Yes |
| **Output** | Z-score | Local I value |
| **Interpretation** | Simple (hot/cold) | Complex (4 quadrants) |
| **Best for** | Finding concentration | Full spatial pattern |

**Gi* Formula:**

```
Gi* = [Σⱼ wᵢⱼxⱼ - x̄ Σⱼ wᵢⱼ] / [s√((n Σⱼ wᵢⱼ² - (Σⱼ wᵢⱼ)²) / (n-1))]
```

**Simplified Interpretation:**

Gi* is a z-score that measures how different the local sum (including the focal feature and its neighbors) is from the expected local sum.

### Z-Score Interpretation

The Gi* statistic is expressed as a **z-score** (standard deviations from the mean):

**Hot Spots (Positive Z-Scores):**

| Z-Score | Confidence | Interpretation | Action |
|---------|------------|----------------|--------|
| > 2.58 | 99% | Very strong hot spot | High priority - immediate attention |
| 1.96 to 2.58 | 95% | Strong hot spot | Priority - significant cluster |
| 1.65 to 1.96 | 90% | Moderate hot spot | Watch - emerging pattern |

**Cold Spots (Negative Z-Scores):**

| Z-Score | Confidence | Interpretation | Action |
|---------|------------|----------------|--------|
| -1.65 to -1.96 | 90% | Moderate cold spot | Notable low concentration |
| -1.96 to -2.58 | 95% | Strong cold spot | Significant low cluster |
| < -2.58 | 99% | Very strong cold spot | Extreme low concentration |

**Not Significant:**

| Z-Score | Interpretation |
|---------|----------------|
| -1.65 to 1.65 | Random - no significant clustering |

### Understanding Confidence Levels

**99% Confidence (p < 0.01):**
- Only 1% chance the pattern is random
- Very strong evidence
- Safe to base important decisions on this

**95% Confidence (p < 0.05):**
- Only 5% chance the pattern is random
- Standard threshold in science
- Strong evidence for action

**90% Confidence (p < 0.10):**
- 10% chance the pattern is random
- Suggestive evidence
- May warrant further investigation

### When to Use Getis-Ord vs. LISA

**Use Getis-Ord Gi* when:**
- You need to find hot spots and cold spots only
- You want simple, intuitive results (hot/cold)
- You're communicating with non-technical audiences
- You're using distance-based weights
- Your focus is on concentrated areas of high/low values

**Use Local Moran's I (LISA) when:**
- You need to identify spatial outliers too
- You want complete spatial pattern analysis
- You need to understand local spatial structure
- You're using contiguity-based weights
- You want to identify transition zones

**Example Application - Crime Analysis:**

**Getis-Ord Result:**
```json
{
  "feature_index": 15,
  "z_score": 3.45,
  "p_value": 0.0006,
  "spot_type": "Hot spot",
  "confidence": "99%"
}
```

**Interpretation:** Neighborhood 15 is a statistically significant crime hot spot with 99% confidence. This area and its surroundings have substantially higher crime rates than expected. **Action:** Allocate additional police resources immediately.

**LISA Result:**
```json
{
  "feature_index": 15,
  "cluster_type": "High-High",
  "p_value": 0.0008,
  "significant": true
}
```

**Interpretation:** Neighborhood 15 is part of a high-high cluster - a core hot spot area where high crime is surrounded by high crime. **Action:** Implement regional intervention strategy across the cluster.

---

### Spatial Weights Theory

**Spatial weights matrices** are the foundation of spatial statistics, defining the neighborhood structure for analysis.

**Definition:**

A spatial weights matrix (W) defines which features are neighbors and how strongly they're connected.

**Matrix Structure:**

```
       Feature: 1    2    3    4
              ┌────────────────┐
Feature 1     │ 0    1    1    0 │
Feature 2     │ 1    0    0    1 │
Feature 3     │ 1    0    0    1 │
Feature 4     │ 0    1    1    0 │
              └────────────────┘
```

- **Row i, Column j = 1:** Features i and j are neighbors
- **Row i, Column j = 0:** Features i and j are not neighbors
- **Diagonal = 0:** A feature is not its own neighbor

### Weight Standardization

Most spatial statistics use **row-standardized weights** where each row sums to 1:

```
Raw weights:    [0, 1, 1, 0]  → sum = 2
Standardized:   [0, 0.5, 0.5, 0]  → sum = 1
```

**Why standardize?**
- Makes features with different numbers of neighbors comparable
- Weights represent proportional influence
- Required for proper statistical inference

### Contiguity-Based Weights

Neighbors are defined by shared boundaries (for polygons).

#### Queen Contiguity

**Rule:** Neighbors if they share edge OR vertex

**Advantages:**
- More neighbors than Rook
- Captures diagonal relationships
- Standard in spatial analysis

**Disadvantages:**
- Sensitive to small shared boundaries
- May include weak connections

**Best for:** General polygon analysis (census tracts, countries)

#### Rook Contiguity

**Rule:** Neighbors only if they share an edge

**Advantages:**
- Stricter definition
- Less sensitive to boundary irregularities
- Represents stronger connections

**Disadvantages:**
- Fewer neighbors
- Misses diagonal relationships

**Best for:** Grid data, strict adjacency requirements

### Distance-Based Weights

Neighbors are defined by geographic proximity.

#### Fixed Distance Band

**Rule:** Neighbors if centroids within distance threshold

**Formula:**
```
wᵢⱼ = 1 if d(i,j) ≤ threshold
wᵢⱼ = 0 if d(i,j) > threshold
```

**Advantages:**
- Based on actual geographic distance
- Works with any geometry
- Reflects distance-decay processes

**Disadvantages:**
- Variable neighbor counts
- Threshold selection critical
- Can create islands

**Best for:** Point data, distance-decay phenomena

**Threshold Selection:**

- **Too small:** Many islands (isolated features)
- **Too large:** Too many neighbors, weak relationships
- **Rule of thumb:** Ensure each feature has at least one neighbor

#### K-Nearest Neighbors (KNN)

**Rule:** Each feature's K closest neighbors

**Advantages:**
- Consistent neighbor count for all features
- No islands
- Automatic adaptation to density

**Disadvantages:**
- Asymmetric (A neighbor of B ≠ B neighbor of A)
- K selection somewhat arbitrary
- May connect distant features in sparse areas

**Best for:** Point data, ensuring connectivity

**K Selection:**
- **Small K (3-5):** Local relationships, sensitive to nearby patterns
- **Medium K (5-10):** Balanced approach
- **Large K (10+):** Regional relationships, smooths patterns

### Choosing Spatial Weights

| Data Type | Geometry | Phenomenon | Recommended Weight |
|-----------|----------|------------|-------------------|
| Census data | Polygons | Social patterns | Queen contiguity |
| Land use | Polygons (grid) | Land cover | Rook contiguity |
| Disease cases | Points | Contagious spread | Distance band (small threshold) |
| Store locations | Points | Competition | KNN (k=3-5) |
| Tree measurements | Points | Environmental | KNN or distance band |
| Pollution monitors | Points | Dispersion | Distance band (based on dispersion radius) |

### Weights Matrix Diagnostics

**Important Metrics:**

1. **Mean Neighbors:** Average connectivity
   - Too low: Weak spatial structure
   - Too high: Over-connected

2. **Islands:** Features with zero neighbors
   - Should be zero for most analyses
   - Indicates connectivity problems

3. **Minimum Neighbors:** Check for poorly connected features
   - Should be > 0
   - Low values may indicate outliers

**Example Diagnostics:**

```json
{
  "mean_neighbors": 5.45,
  "min_neighbors": 2,
  "max_neighbors": 8,
  "islands": 0
}
```

**Interpretation:** Well-connected network with no islands. Each feature has 2-8 neighbors (average 5.45), providing good spatial structure for analysis.

---

## Real-World Applications

### 1. Crime Pattern Analysis

**Objective:** Identify crime hot spots to optimize police patrol allocation.

**Workflow:**

1. **Data Preparation:**
   - Aggregate crime incidents to census tracts or neighborhoods
   - Calculate crime rate per 1,000 population

2. **Global Analysis:**
```json
{
  "tool": "moran_i",
  "features": {...},
  "value_field": "crime_rate",
  "weight_type": "queen"
}
```

**Result:** Moran's I = 0.72 (p < 0.001)

**Interpretation:** Strong positive spatial autocorrelation. Crime rates are significantly clustered across the city.

3. **Local Analysis:**
```json
{
  "tool": "local_moran",
  "features": {...},
  "value_field": "crime_rate"
}
```

**Actions Based on Results:**
- **High-High clusters:** Deploy additional patrol units
- **Low-Low clusters:** Maintain current strategies
- **High-Low outliers:** Investigate local causes, potential displacement
- **Low-High outliers:** Study successful interventions

4. **Hot Spot Identification:**
```json
{
  "tool": "getis_ord",
  "features": {...},
  "value_field": "crime_rate",
  "weight_type": "distance",
  "threshold": 1000
}
```

**Priority Allocation:**
- **99% confidence hot spots:** Immediate intervention
- **95% confidence hot spots:** Enhanced presence
- **90% confidence hot spots:** Monitor closely

### 2. Disease Cluster Detection

**Objective:** Identify disease outbreak locations for public health response.

**Example: COVID-19 Case Surveillance**

1. **Weekly Monitoring:**
```json
{
  "tool": "getis_ord",
  "features": {...},
  "value_field": "cases_per_100k",
  "weight_type": "distance",
  "threshold": 5000
}
```

**Response Protocol:**
- **Z-score > 2.58:** Potential outbreak - immediate investigation
- **Z-score 1.96-2.58:** Elevated risk - enhanced monitoring
- **Z-score < -2.58:** Protective factors - study for best practices

2. **Cluster Characterization:**
```json
{
  "tool": "local_moran",
  "features": {...},
  "value_field": "cases_per_100k"
}
```

**Interpretation:**
- **High-High:** Core outbreak areas - containment priority
- **High-Low:** Index cases - trace contacts
- **Low-High:** At-risk areas - preventive measures

**Outcome:** Targeted testing, contact tracing, and resource allocation based on spatial risk.

### 3. Real Estate Market Analysis

**Objective:** Understand housing price patterns to identify investment opportunities and market trends.

**Workflow:**

1. **Market Structure:**
```json
{
  "tool": "moran_i",
  "features": {...},
  "value_field": "median_price",
  "weight_type": "knn",
  "k": 8
}
```

**Result:** Moran's I = 0.83 (p < 0.001)

**Interpretation:** Very strong spatial autocorrelation. Home prices are highly clustered, reflecting neighborhood effects.

2. **Neighborhood Classification:**
```json
{
  "tool": "local_moran",
  "features": {...},
  "value_field": "median_price"
}
```

**Investment Strategies:**

| Cluster Type | Interpretation | Investment Strategy |
|--------------|----------------|-------------------|
| **High-High** | Established premium areas | Stable, mature market - low risk |
| **Low-Low** | Depressed areas | Potential value plays if improving |
| **High-Low** | Overpriced? | Risky - premium home in weak area |
| **Low-High** | Undervalued! | Investment opportunity - price growth likely |

3. **Price Pressure Analysis:**
```json
{
  "tool": "getis_ord",
  "features": {...},
  "value_field": "price_change_pct",
  "weight_type": "knn",
  "k": 5
}
```

**Hot Spots (positive z-scores):** Rapidly appreciating neighborhoods - emerging markets
**Cold Spots (negative z-scores):** Declining areas - avoid or wait for turnaround

### 4. Environmental Hazard Mapping

**Objective:** Map pollution dispersion and identify exposed populations.

**Example: Air Quality Analysis**

1. **Pollution Distribution:**
```json
{
  "tool": "moran_i",
  "features": {...},
  "value_field": "pm25_concentration",
  "weight_type": "distance",
  "threshold": 10000
}
```

2. **Hot Spot Identification:**
```json
{
  "tool": "getis_ord",
  "features": {...},
  "value_field": "pm25_concentration",
  "weight_type": "distance",
  "threshold": 5000
}
```

**Risk Assessment:**
- **99% confidence hot spots:** Extreme exposure - immediate intervention
- **95% confidence hot spots:** High exposure - enhanced monitoring
- **Cold spots:** Reference areas - background levels

3. **Vulnerable Populations:**

Overlay hot spots with demographic data to identify:
- Schools in pollution hot spots
- Elderly populations in high-exposure areas
- Low-income neighborhoods with environmental justice concerns

**Outcome:** Targeted interventions, pollution source control, and vulnerable population protection.

### 5. Economic Development Patterns

**Objective:** Understand spatial patterns of economic activity to guide development policy.

**Example: Business Growth Analysis**

1. **Economic Clustering:**
```json
{
  "tool": "moran_i",
  "features": {...},
  "value_field": "employment_growth_pct",
  "weight_type": "queen"
}
```

**Questions Answered:**
- Is economic growth spatially concentrated?
- Do high-growth areas cluster together?
- Is growth spreading to adjacent areas?

2. **Growth Poles Identification:**
```json
{
  "tool": "local_moran",
  "features": {...},
  "value_field": "employment_growth_pct"
}
```

**Policy Implications:**

| Pattern | Interpretation | Policy Response |
|---------|----------------|-----------------|
| **High-High** | Economic hot spots | Nurture clusters, infrastructure investment |
| **Low-Low** | Stagnant regions | Intervention needed, incentives |
| **High-Low** | Growth centers | Potential to spread growth to neighbors |
| **Low-High** | Lagging areas | Investigate barriers, targeted support |

3. **Innovation Districts:**
```json
{
  "tool": "getis_ord",
  "features": {...},
  "value_field": "startup_density",
  "weight_type": "knn",
  "k": 10
}
```

**Outcome:** Identify innovation clusters for:
- Technology park development
- Business incubator placement
- Workforce training programs
- Infrastructure priorities

---

## Visualization Recommendations

Effective visualization is critical for communicating spatial statistics results.

### Global Moran's I Visualization

**Moran Scatterplot:**

```
         High Value
             │
   III       │      I
 (Low-High)  │  (High-High)
             │
─────────────┼─────────────  Spatial Lag
             │
   IV        │     II
(Low-Low)    │  (High-Low)
             │
         Low Value
```

**Plot:**
- X-axis: Standardized feature values
- Y-axis: Standardized spatial lag (average of neighbors)
- Each point is a feature
- Slope of regression line = Moran's I

**Color by Quadrant:**
- Quadrant I (HH): Red
- Quadrant II (HL): Orange
- Quadrant III (LH): Light blue
- Quadrant IV (LL): Blue

### LISA Cluster Map

**Recommended Color Scheme:**

```
High-High (Hot Spots):     #d7191c (Bright Red)
High-Low (Outliers):       #fdae61 (Orange)
Not Significant:           #f7f7f7 (Light Gray)
Low-High (Outliers):       #abd9e9 (Light Blue)
Low-Low (Cold Spots):      #2c7bb6 (Dark Blue)
```

**Map Elements:**
1. **Fill:** Color by cluster type
2. **Stroke:** Thicker borders for significant features
3. **Legend:** Clear labels for each category
4. **Title:** Include variable name and significance level
5. **Scale bar and north arrow:** For geographic context

**Example Map Title:**
> "Crime Rate LISA Clusters (p < 0.05)"

### Getis-Ord Hot Spot Map

**Diverging Color Scheme:**

Use a red-to-blue diverging palette with distinct classes:

```
99% Hot Spot (z > 2.58):      #b2182b (Dark Red)
95% Hot Spot (z > 1.96):      #ef8a62 (Red)
90% Hot Spot (z > 1.65):      #fddbc7 (Light Red)
Not Significant:               #f7f7f7 (White/Gray)
90% Cold Spot (z < -1.65):    #d1e5f0 (Light Blue)
95% Cold Spot (z < -1.96):    #67a9cf (Blue)
99% Cold Spot (z < -2.58):    #2166ac (Dark Blue)
```

**Additional Visualizations:**

1. **Z-Score Map:** Continuous color ramp showing z-score values
2. **Significance Map:** Binary (significant/not significant)
3. **3D Extrusion:** Extrude hot spots vertically for impact
4. **Animation:** Show temporal evolution of hot spots

### Cartographic Best Practices

1. **Choose Appropriate Classification:**
   - Standard deviations for z-scores
   - Natural breaks for other continuous variables
   - Always show significance separately

2. **Clear Legends:**
   - Include confidence levels
   - Explain color meanings
   - Show n for each category

3. **Context Layers:**
   - Base map for geographic reference
   - Administrative boundaries
   - Labels for known places

4. **Multiple Views:**
   - Overview map showing all data
   - Detail insets for hot spot areas
   - Side-by-side comparison of methods

5. **Statistical Annotations:**
   - Global Moran's I on LISA maps
   - Number of significant features
   - Confidence levels in legend

### Interactive Visualizations

**Recommended Features:**

1. **Tooltips:** Show detailed statistics on hover
   ```
   Neighborhood: Downtown
   Crime Rate: 45.2 per 1,000
   Cluster Type: High-High
   Z-score: 3.45
   P-value: 0.0006
   Confidence: 99%
   ```

2. **Filters:** Allow users to filter by:
   - Significance level (p < 0.01, < 0.05, < 0.10)
   - Cluster type
   - Confidence level

3. **Linked Views:**
   - Map + Moran scatterplot
   - Map + time series chart
   - Map + histogram of values

4. **Export:** Allow export of:
   - High-resolution map images
   - Statistical summary tables
   - Significant features as GeoJSON

---

## Statistical Interpretation Guide

### Reading P-Values

**What is a p-value?**

The probability that the observed spatial pattern could occur by random chance.

**Interpretation:**

| P-Value | Meaning | Decision |
|---------|---------|----------|
| < 0.01 | Less than 1% chance pattern is random | Very strong evidence - safe to act |
| 0.01 - 0.05 | 1-5% chance pattern is random | Strong evidence - standard threshold |
| 0.05 - 0.10 | 5-10% chance pattern is random | Moderate evidence - use caution |
| > 0.10 | More than 10% chance pattern is random | Weak evidence - do not act |

**Example:**

```
Result: p-value = 0.0023
```

**Translation:** There's only a 0.23% chance (less than 1 in 400) that this clustering pattern would occur randomly. We can be very confident (99%+) that the pattern is real and meaningful.

### Understanding Z-Scores

**What is a z-score?**

The number of standard deviations away from the expected value.

**Rule of Thumb:**

```
│z│ > 2.58  →  99% confidence
│z│ > 1.96  →  95% confidence
│z│ > 1.65  →  90% confidence
│z│ < 1.65  →  Not significant
```

**Positive vs. Negative:**

- **Positive z-score:** Higher than expected (clustering of high values)
- **Negative z-score:** Lower than expected (clustering of low values)

**Example:**

```
Z-score = 3.45
```

**Translation:** This value is 3.45 standard deviations above what we'd expect by random chance. This is beyond the 99% confidence threshold (2.58), providing very strong evidence of a hot spot.

### Effect Size vs. Statistical Significance

**Important Distinction:**

- **Statistical Significance (p-value):** Is the pattern real or random?
- **Effect Size (Moran's I, z-score magnitude):** How strong is the pattern?

**Both Matter:**

| Significance | Effect Size | Interpretation | Action |
|--------------|-------------|----------------|--------|
| High (p < 0.01) | Large (│I│> 0.5) | Strong, real pattern | High confidence action |
| High (p < 0.01) | Small (│I│< 0.3) | Real but weak pattern | Further investigation |
| Low (p > 0.10) | Large (│I│> 0.5) | Could be random | Do not act |
| Low (p > 0.10) | Small (│I│< 0.3) | Weak, possibly random | Ignore |

**Example:**

```
Scenario A: Moran's I = 0.75, p = 0.0001
Scenario B: Moran's I = 0.15, p = 0.0001
```

**Interpretation:**
- **Both** are statistically significant (pattern is real)
- **Scenario A** shows much stronger clustering (more actionable)
- **Scenario B** shows weak clustering (may not be practically important)

### Common Interpretation Mistakes

**Mistake 1: Confusing p-value with effect size**

❌ Wrong: "p = 0.001, so the clustering is very strong"
✅ Correct: "p = 0.001 means we're very confident clustering exists. Moran's I = 0.75 tells us the clustering is strong."

**Mistake 2: Ignoring non-significant results**

❌ Wrong: "Nothing interesting here" (if p > 0.05)
✅ Correct: "No evidence of spatial clustering. Pattern appears random, which may itself be meaningful."

**Mistake 3: Acting on significance without magnitude**

❌ Wrong: "p < 0.001, so we should act immediately"
✅ Correct: "p < 0.001 and Moran's I = 0.72, showing strong, significant clustering worth acting on"

**Mistake 4: Treating 0.05 as a hard cutoff**

❌ Wrong: "p = 0.051, so there's definitely no pattern"
✅ Correct: "p = 0.051 is borderline. While not reaching standard significance, this suggestive evidence warrants further investigation."

### Writing Interpretation Statements

**Template for Global Moran's I:**

```
"The global Moran's I of [VALUE] (z = [Z-SCORE], p = [P-VALUE]) indicates
[STRENGTH] [POSITIVE/NEGATIVE] spatial autocorrelation. [INTERPRETATION OF
PATTERN]. This pattern is [SIGNIFICANCE LEVEL] statistically significant."
```

**Example:**

```
"The global Moran's I of 0.68 (z = 11.83, p < 0.0001) indicates strong
positive spatial autocorrelation. Crime rates cluster spatially, with
high-crime areas tending to be near other high-crime areas and low-crime
areas near other low-crime areas. This pattern is highly statistically
significant, occurring by chance less than 1 in 10,000 times."
```

**Template for LISA/Getis-Ord:**

```
"[N] features show statistically significant [CLUSTER TYPE] at the [CONFIDENCE]
confidence level (p < [THRESHOLD]). These areas [INTERPRETATION]. [ACTION
RECOMMENDATION]."
```

**Example:**

```
"15 census tracts show statistically significant High-High clustering at the
99% confidence level (p < 0.01). These areas represent crime hot spots where
both the tract and its neighbors have elevated crime rates. These hot spots
should be prioritized for intervention, with additional patrol resources and
community programs."
```

---

## Best Practices

### 1. Data Preparation

**Check Data Quality:**

✅ **Do:**
- Remove or impute missing values (NaN)
- Verify coordinate reference system (CRS)
- Ensure numeric values are properly formatted
- Check for extreme outliers (may need transformation)

❌ **Avoid:**
- Using raw counts instead of rates/densities
- Mixing different spatial units without normalization
- Ignoring missing data

**Normalize Values:**

For meaningful comparison:
- Use **rates** instead of counts (e.g., crimes per 1,000 population, not total crimes)
- Use **densities** for area-based phenomena (e.g., pollution per km², not total pollution)
- **Standardize** if combining multiple variables

**Example:**

❌ Wrong: Analyze total crime counts (large areas will always have more)
✅ Correct: Analyze crime rate per 1,000 population

### 2. Choosing Spatial Weights

**Match Weights to Your Question:**

| Research Question | Recommended Weight |
|-------------------|-------------------|
| "Do neighboring counties have similar incomes?" | Queen/Rook contiguity |
| "Does disease spread with distance?" | Distance band |
| "Are nearby businesses similar?" | KNN (k=3-5) |
| "Do schools cluster in space?" | Distance band or KNN |

**Sensitivity Analysis:**

Always test multiple weight types:

```json
// Test 1: Queen contiguity
{"weight_type": "queen"}

// Test 2: KNN
{"weight_type": "knn", "k": 5}

// Test 3: Distance
{"weight_type": "distance", "threshold": 5000}
```

**If results are consistent:** Pattern is robust
**If results vary:** Pattern is sensitive to spatial scale - investigate further

### 3. Statistical Testing

**Use Adequate Permutations:**

| Purpose | Recommended Permutations |
|---------|-------------------------|
| Quick exploration | 99 |
| Standard analysis | 999 |
| Publication | 9999 |

More permutations = more precise p-values

**Report Complete Statistics:**

Always report:
- Test statistic (Moran's I, Gi*, etc.)
- Z-score
- P-value
- Sample size
- Weight type used

**Example:**

❌ Incomplete: "The pattern is significant (p < 0.05)"
✅ Complete: "Global Moran's I = 0.68 (z = 11.83, p < 0.0001, n = 98 tracts, Queen weights)"

### 4. Multiple Testing Correction

**The Problem:**

If you test 100 features for significance at p < 0.05, you expect ~5 false positives by chance.

**Solutions:**

1. **Bonferroni Correction:** Divide significance level by number of tests
   ```
   Adjusted α = 0.05 / n_features
   ```
   - Very conservative
   - Reduces false positives but may miss real patterns

2. **False Discovery Rate (FDR):** Control proportion of false discoveries
   - Less conservative than Bonferroni
   - Better balance of false positives/negatives

3. **Focus on Strong Signals:**
   - Use stricter thresholds (p < 0.01 instead of p < 0.05)
   - Look for clusters of significant features
   - Combine with domain knowledge

**Recommendation:** For LISA and Getis-Ord, use p < 0.01 threshold or apply FDR correction.

### 5. Scale and Boundary Effects

**Modifiable Areal Unit Problem (MAUP):**

Results can change based on how you aggregate data:

```
County level: Moran's I = 0.45
Census tract level: Moran's I = 0.72
```

**Best Practice:** Test at multiple scales if possible

**Boundary Effects:**

Features near study area edges have incomplete neighborhoods.

**Solutions:**
- Include buffer zone around study area
- Use distance-based weights (less affected)
- Interpret edge features cautiously

### 6. Interpretation Context

**Always Consider:**

1. **Domain Knowledge:**
   - Does the pattern make sense?
   - What processes could create this pattern?
   - Are there alternative explanations?

2. **Temporal Context:**
   - Is this a stable pattern or recent change?
   - Has there been intervention or natural change?

3. **Other Variables:**
   - Could confounding variables explain the pattern?
   - Are there underlying spatial factors (e.g., geography, infrastructure)?

**Example:**

Finding: High-High crime cluster in downtown area

**Questions to Ask:**
- Is this because downtown has more people (exposure)?
- Is it because downtown has more bars/nightlife (opportunity)?
- Is it reporting bias (more police presence)?
- Is it temporal (different patterns day vs. night)?

### 7. Validation

**Validate Findings:**

1. **Split-Sample Validation:**
   - Divide data temporally (e.g., first half of year vs. second half)
   - Check if patterns persist

2. **Out-of-Sample Testing:**
   - If possible, test patterns in adjacent areas
   - Do hot spots extend beyond study area?

3. **Alternative Methods:**
   - Compare LISA and Getis-Ord results
   - Try different distance/neighbor thresholds
   - Use independent data sources

### 8. Reproducibility

**Document Everything:**

```json
{
  "tool": "moran_i",
  "data_source": "FBI UCR 2023",
  "date_accessed": "2024-01-15",
  "features": "Census tracts (n=98)",
  "value_field": "crime_rate_per_1000",
  "weight_type": "queen",
  "permutations": 999,
  "software": "GIS MCP Server v1.0",
  "crs": "EPSG:4326"
}
```

**Share:**
- Data (if possible)
- Code/workflow
- Complete parameters
- Intermediate results

### 9. Communication

**For Technical Audiences:**

- Report complete statistics
- Include methodology details
- Discuss limitations
- Provide sensitivity analyses

**For General Audiences:**

- Use visual maps
- Provide clear interpretations
- Avoid jargon
- Focus on practical implications

**Example:**

❌ Technical: "Moran's I of 0.68 (p < 0.0001) indicates significant positive spatial autocorrelation"

✅ General: "Crime rates show strong clustering patterns. High-crime neighborhoods tend to be located next to other high-crime neighborhoods. This pattern is extremely unlikely to occur by chance."

### 10. Common Pitfalls to Avoid

❌ **Don't:**
- Use total counts instead of rates
- Ignore non-significant results
- Cherry-pick significant results
- Use inappropriate spatial weights
- Forget to check for spatial outliers in data
- Overlook scale effects
- Report only p-values without effect sizes

✅ **Do:**
- Normalize data appropriately
- Report all analyses performed
- Use theory to guide interpretation
- Test multiple spatial weights
- Check data for errors and outliers
- Consider multiple scales
- Report both significance and magnitude

---

## Summary

Spatial statistics tools in GIS MCP Server provide powerful capabilities for understanding spatial patterns:

- **Global Moran's I:** Detect overall clustering
- **Local Moran's I (LISA):** Identify specific clusters and outliers
- **Getis-Ord Gi*:** Find hot spots and cold spots
- **Spatial Weights:** Define neighborhood structure

**Key Takeaways:**

1. Always check **both** statistical significance (p-value) and effect size (Moran's I, z-score)
2. Use appropriate **spatial weights** for your data and question
3. Validate patterns with **multiple methods** and scales
4. **Interpret** in context with domain knowledge
5. **Visualize** clearly for effective communication
6. **Document** thoroughly for reproducibility

These tools enable evidence-based decision making in crime prevention, public health, urban planning, environmental management, and many other domains.

---

*Last Updated: 2025-12-04*
*Requires: `pip install gis-mcp-server[statistics]`*
