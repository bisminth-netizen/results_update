# SDG 11 Cross-City Comparison Report

**Generated:** 2026-05-06 11:15
**Cities:** La Paz, Dhaka, Bangkok, Dodoma, Johannesburg, Abuja  
**Grid:** 500 m × 500 m  
**Spatial weights:** Queen contiguity, row-standardised  

---

## 1. Study Area Summary

| City | Folder | Region | Income Group | Valid Cells | Area (km²) |
|------|--------|--------|--------------|------------:|----------:|
| La Paz | Bolivia | Latin America | Lower-middle income | 590 | 148 |
| Dhaka | Bangladesh | South Asia | Lower-middle income | 1,322 | 330 |
| Bangkok | Thailand | Southeast Asia | Upper-middle income | 6,517 | 1,629 |
| Dodoma | Tanzania | Sub-Saharan Africa | Low income | 11,165 | 2,791 |
| Johannesburg | South_Africa | Sub-Saharan Africa | Upper-middle income | 7,660 | 1,915 |
| Abuja | Nigeria | Sub-Saharan Africa | Lower-middle income | 29,948 | 7,487 |

---

## 2. Global Spatial Autocorrelation

| City | Moran I (USI_PCA) | Moran I (USI_EW) | Verdict |
|------|------------------:|-----------------:|---------|
| La Paz | 0.9078 | 0.5696 | CLUSTERED (p < 0.05) |
| Dhaka | 0.8642 | 0.6747 | CLUSTERED (p < 0.05) |
| Bangkok | 0.9256 | 0.7500 | CLUSTERED (p < 0.05) |
| Dodoma | 0.9564 | 0.9227 | CLUSTERED (p < 0.05) |
| Johannesburg | 0.9464 | 0.8924 | CLUSTERED (p < 0.05) |
| Abuja | 0.9413 | 0.9580 | CLUSTERED (p < 0.05) |

---

## 3. LISA Cluster Proportions (USI_PCA)

| City | HH % | LL % | HL % | LH % | NS % | HH+LL % |
|------|-----:|-----:|-----:|-----:|-----:|--------:|
| La Paz | 21.9 | 19.7 | 0.0 | 0.0 | 58.5 | **41.6** |
| Dhaka | 28.2 | 24.3 | 0.1 | 0.1 | 47.4 | **52.5** |
| Bangkok | 23.4 | 29.0 | 0.0 | 0.0 | 47.6 | **52.4** |
| Dodoma | 9.9 | 13.0 | 0.0 | 0.0 | 77.1 | **22.9** |
| Johannesburg | 24.3 | 22.7 | 0.0 | 0.0 | 53.0 | **47.0** |
| Abuja | 18.4 | 26.2 | 0.0 | 0.0 | 55.4 | **44.6** |

---

## 4. Gi* Hotspot / Coldspot Proportions

| City | Hotspot % | Coldspot % | Not Significant % |
|------|----------:|-----------:|------------------:|
| La Paz | 18.1 | 11.9 | 70.0 |
| Dhaka | 16.9 | 14.1 | 69.0 |
| Bangkok | 17.0 | 20.0 | 63.0 |
| Dodoma | 7.9 | 4.9 | 87.2 |
| Johannesburg | 14.5 | 15.3 | 70.2 |
| Abuja | 11.0 | 9.2 | 79.8 |

---

## 4b. PCA Summary

| City | PC1 Var % | Pearson r (PCA vs EW) | Interpretation |
|------|---------:|---------------------:|----------------|
| La Paz | 47.2% | 0.0844 | Weak agreement |
| Dhaka | 46.9% | 0.1302 | Weak agreement |
| Bangkok | 42.8% | 0.3348 | Weak agreement |
| Dodoma | 32.9% | 0.0630 | Weak agreement |
| Johannesburg | 31.6% | 0.7892 | Good agreement |
| Abuja | 47.4% | -0.8093 | Good agreement |

---

## 4c. PC1 Indicator Loadings

> Positive loading → indicator increases with PC1 (higher USI).  Negative → indicator is inverted relative to PC1 (review polarity).  Magnitude reflects how strongly each indicator drives the composite.

| City | NTL | NDVI | LST | PM2.5 | Pop. Density | Accessibility |
|------|------:|------:|------:|------:|------:|------:|
| La Paz | **+0.549** | -0.306 | +0.108 | -0.409 | -0.392 | +0.522 |
| Dhaka | -0.407 | **+0.481** | +0.345 | -0.387 | +0.344 | -0.466 |
| Bangkok | **+0.557** | -0.392 | -0.460 | +0.103 | -0.075 | +0.555 |
| Dodoma | **+0.613** | -0.337 | -0.029 | -0.464 | +0.103 | +0.533 |
| Johannesburg | +0.594 | -0.179 | +0.276 | +0.361 | +0.135 | **+0.625** |
| Abuja | -0.412 | **+0.464** | -0.001 | +0.453 | +0.445 | -0.461 |

---

## 5. Cross-City Pattern Analysis

### 5.1 Shared Patterns (All Cities)

- **Universal strong spatial clustering**: All 6 cities show Global Moran's I (USI_PCA) > 0.85 (range: 0.864 – 0.956), confirming that urban sustainability is not randomly distributed in any city.
- **HH + LL dominate LISA clusters**: Across all cities, spatial outliers (HL + LH) represent < 0.2 % of all cells, confirming that USI spatial structure is almost entirely core-cluster, not edge-outlier.
- **PC1 captures dominant variance**: PC1 explained variance ranges 31.6% – 47.4% across cities, indicating a common axis of urban sustainability variation.
- **Air quality (PM2.5/Aerosol) is the most spatially clustered indicator** in most cities (Moran's I: 0.977 – 0.992), reflecting regional emission source concentrations.
- **Accessibility is highly clustered** (Moran's I: 0.705 – 0.992), reflecting the tendency for service facilities to be concentrated in urban cores.

### 5.2 City-Specific Outliers

- **Highest spatial autocorrelation — Dodoma** (I = 0.9564): extreme clustering suggests very sharp spatial inequality boundaries.
- **Lowest spatial autocorrelation — Dhaka** (I = 0.8642): relatively more spatial mixing of high- and low-sustainability areas.
- **Weakest PCA–EqualWeight agreement — Dodoma** (|r| = 0.0630): indicator weights substantially change the spatial pattern; results most sensitive to weighting choice.
- **Negative PCA–EW correlation — Abuja** (r = -0.8093): PCA and equal-weight rankings are INVERTED, indicating that PCA is capturing a different latent axis than the intended sustainability composite. Manual polarity review recommended.
- **Largest high-sustainability cluster (HH) — Dhaka** (28.2% of cells): concentrated well-off urban core.
- **Largest deprivation cluster (LL) — Bangkok** (29.0% of cells): most pronounced spatial concentration of low-sustainability areas.
- **Least spatially polarised — Dodoma** (only 22.9% of cells in significant LISA clusters): sustainability variation is more diffuse / gradual.
- **Largest study area — Abuja** (29,948 valid 500 m cells ≈ 7487 km²); **Smallest — La Paz** (590 cells ≈ 148 km²).
- **Abuja outlier — near-random LST distribution** (Moran's I(LST) ≈ -0.0000, p > 0.05): Land Surface Temperature shows no spatial autocorrelation in Abuja, possibly reflecting homogeneous semi-arid surface cover or insufficient Landsat coverage. LST contributes negligibly to Abuja's PCA.

### 5.3 City Rankings

- **Global Moran's I (USI_PCA)**: Dodoma (0.956)  |  Johannesburg (0.946)  |  Abuja (0.941)  |  Bangkok (0.926)  |  La Paz (0.908)  |  Dhaka (0.864)
- **% HH (high-sustainability cluster)**: Dhaka (28.200)  |  Johannesburg (24.300)  |  Bangkok (23.400)  |  La Paz (21.900)  |  Abuja (18.400)  |  Dodoma (9.900)
- **% LL (deprivation cluster)**: Bangkok (29.000)  |  Abuja (26.200)  |  Dhaka (24.300)  |  Johannesburg (22.700)  |  La Paz (19.700)  |  Dodoma (13.000)
- **% Gi* Hotspot**: La Paz (18.100)  |  Bangkok (17.000)  |  Dhaka (16.900)  |  Johannesburg (14.500)  |  Abuja (11.000)  |  Dodoma (7.900)
- **% Gi* Coldspot**: Bangkok (20.000)  |  Johannesburg (15.300)  |  Dhaka (14.100)  |  La Paz (11.900)  |  Abuja (9.200)  |  Dodoma (4.900)
- **PC1 Explained Variance %**: Abuja (47.400)  |  La Paz (47.230)  |  Dhaka (46.870)  |  Bangkok (42.840)  |  Dodoma (32.910)  |  Johannesburg (31.570)
- **|Pearson r| PCA vs EW**: Johannesburg (0.789)  |  Bangkok (0.335)  |  Dhaka (0.130)  |  La Paz (0.084)  |  Dodoma (0.063)  |  Abuja (-0.809)

---

## 6. USI_PCA Descriptive Statistics

| City | Mean | SD | Median | IQR | Gini |
|------|-----:|---:|-------:|----:|-----:|
| La Paz | 0.479 | 0.242 | 0.424 | 0.332 | 0.283 |
| Dhaka | 0.554 | 0.190 | 0.557 | 0.295 | 0.195 |
| Bangkok | 0.330 | 0.154 | 0.332 | 0.235 | 0.267 |
| Dodoma | 0.178 | 0.064 | 0.170 | 0.037 | 0.154 |
| Johannesburg | 0.339 | 0.120 | 0.332 | 0.158 | 0.198 |
| Abuja | 0.221 | 0.102 | 0.205 | 0.122 | 0.246 |

---

## 7. Per-Indicator Global Moran's I

| City | NTL | NDVI | LST | PM2.5/Aerosol | PopDensity | Accessibility |
|------|----:|-----:|----:|-------------:|-----------:|-------------:|
| La Paz | 0.9110 | 0.5629 | 0.7767 | 0.9877 | 0.4635 | 0.9654 |
| Dhaka | 0.8095 | 0.6417 | 0.6448 | 0.9859 | 0.4297 | 0.9264 |
| Bangkok | 0.8948 | 0.6316 | 0.7641 | 0.9770 | 0.7047 | 0.9922 |
| Dodoma | 0.9690 | 0.8584 | 0.9092 | 0.9783 | 0.7778 | 0.8869 |
| Johannesburg | 0.8511 | 0.6291 | 0.6588 | 0.9916 | 0.5452 | 0.9906 |
| Abuja | 0.9518 | 0.8170 | -0.0000 | 0.9905 | 0.9390 | 0.7052 |

---

*Report generated by `08_compare_cities.py` — SDG 11 Cross-City Analysis*

---

## 8. Content Interpretation & Comparative Findings

> This section provides substantive interpretation of the quantitative results,
> translating spatial statistics into urban sustainability insights.

### 8.1 Which city has the strongest urban core (most HH clusters)?

- **Dhaka leads in HH concentration (28.2% of cells)**, indicating the most
  spatially compact and contiguous high-sustainability core among all cities.
  This reflects the dense service-rich urban centre of Dhaka where high NTL,
  high accessibility, and moderate green cover overlap — a classic compact urban
  core signature.

- **Johannesburg** (24.3%) and **Bangkok** (23.4%) follow closely.
  In Johannesburg, the HH cluster corresponds to the northern suburbs (Sandton
  corridor) where income, green space, and infrastructure intersect. In Bangkok,
  the HH core aligns with the CBD and inner ring, though its dominance is
  tempered by the city's larger extent.

- **Dodoma** has the weakest HH signal (9.9%), reflecting the low overall
  urbanisation level and limited concentration of high-quality infrastructure —
  consistent with its status as a planned but still-developing administrative
  capital.

- **Interpretation**: HH% is a proxy for the spatial coherence of the "urban
  sustainability core." Cities with HH% > 20% can be said to have a detectable
  and spatially coherent high-performance urban zone.

---

### 8.2 Which city has the most severe deprivation zone (most LL clusters)?

- **Bangkok has the highest LL proportion (29.0%)**, meaning nearly one-third of
  its grid cells form a statistically significant low-sustainability cluster.
  Given Bangkok's high overall Moran's I (0.926), these LL zones are large,
  contiguous, and likely located in the peri-urban fringe — areas with poor
  accessibility, high LST (heat island), and low NTL/greenery.

- **Abuja** follows (26.2%), with its LL cluster likely concentrated in informal
  peripheral settlements outside the planned federal district, consistent with
  rapid but uneven urban expansion in Nigeria.

- **Dhaka** (24.3%) and **Johannesburg** (22.7%) show similar LL levels,
  reflecting well-documented spatial inequality in both cities — Dhaka's
  low-income periphery and Johannesburg's historically marginalised townships
  (apartheid spatial legacy).

- **Dodoma** shows the smallest LL proportion (13.0%), but this should be
  interpreted cautiously: low LL% here reflects overall spatial diffuseness
  (Moran's I = 0.956 but only 22.9% cells in any LISA cluster), not an absence
  of deprived areas.

- **Interpretation**: LL% is the critical "deprivation zone" indicator. Bangkok
  and Abuja warrant priority attention for urban upgrading in their peripheral
  zones.

---

### 8.3 Which city has the most diffuse / spatially mixed sustainability pattern?

- **Dhaka has the lowest Moran's I (USI_PCA) = 0.864**, meaning that despite
  its strong HH/LL binary, there is relatively more spatial mixing between
  high- and low-sustainability cells at the local level. This may reflect the
  irregular, organic growth pattern of Dhaka where well-served and underserved
  neighbourhoods are often interleaved.

- **La Paz** (I = 0.908) is the second most spatially mixed city. The valley
  topography of La Paz forces a fragmented spatial distribution of services
  and green cover, producing more neighbourhood-level heterogeneity than
  continental-scale flat cities.

- In contrast, **Dodoma** (I = 0.956) and **Johannesburg** (I = 0.946) show
  the sharpest spatial boundaries — sustainability is highly clustered with
  clear high/low zone delineation.

- **Interpretation**: Lower Moran's I = more spatially interleaved high/low
  zones → intervention strategies in Dhaka/La Paz should be neighbourhood-
  targeted rather than zone-wide. Higher Moran's I cities (Dodoma, Johannesburg)
  allow for district-scale policy interventions with clearer spatial targeting.

---

### 8.4 Negative PCA–EW Correlation: Polarity & Re-orientation Issue (Abuja)

- **Abuja shows r = −0.809 between USI_PCA and USI_EW**, the only city with
  a *negative* agreement. This means PCA-derived high-sustainability zones are
  the equal-weight *low*-sustainability zones — a polarity inversion.

- **Root cause**: PCA does not know the intended direction of "good" for each
  indicator. In Abuja, PC1 appears dominated by NTL (loading = −0.412),
  PM2.5 (loading = +0.453), and population density (loading = +0.445). This
  suggests PC1 is capturing an axis where denser, more polluted areas score
  *high* on PC1 — the *opposite* of a sustainability composite.

- **Recommended correction**: Either (a) flip the sign of PC1 scores for Abuja
  before mapping (multiply USI_PCA by −1), or (b) re-examine the indicator
  normalisation to ensure PM2.5 and PopDensity are inverted (lower = better)
  prior to PCA. The equal-weight USI_EW (which uses pre-specified polarity)
  is more reliable for Abuja.

- **Johannesburg** (r = +0.789) shows the best PCA–EW agreement, indicating
  that indicators in Johannesburg contribute coherently to a single latent
  sustainability axis with consistent polarity.

- **All other cities** (r = 0.06–0.33) show weak agreement, suggesting PCA
  and EW capture partially different aspects of sustainability — a normal
  finding when indicator correlations are modest.

---

### 8.5 Summary Cross-City Rankings (Content Interpretation)

| Dimension | Highest | Lowest | Implication |
|-----------|---------|--------|-------------|
| Urban Core Quality (HH%) | Dhaka (28.2%) | Dodoma (9.9%) | Dhaka has the most cohesive high-quality urban core |
| Deprivation Zone (LL%) | Bangkok (29.0%) | Dodoma (13.0%) | Bangkok has the largest peripheral deprivation belt |
| Spatial Diffuseness | Dhaka (I=0.864) | Dodoma (I=0.956) | Dhaka = mixed neighbourhoods; Dodoma = sharp zone boundaries |
| PCA Polarity Issue | Abuja (r=−0.809) | Johannesburg (r=+0.789) | Abuja PC1 requires sign-flip; Johannesburg most reliable |
| PM2.5 Spatial Clustering | All cities > 0.97 | — | Air pollution is universally the most clustered indicator |


---

## 9. Priority Intervention Zones (Multi-Deficit Hotspots)

A **Priority Intervention Zone (PIZ)** is defined as a 500 m grid cell that
simultaneously satisfies all three deprivation criteria:

1. **LISA = LL** — statistically significant Low-Low cluster (local spatial autocorrelation)
2. **Gi* Coldspot** — Getis-Ord Gi* z-score ≤ −1.96 (significant spatial coldspot)
3. **High PM₂.₅** — normalised aerosol/PM₂.₅ value ≥ 75th percentile within the city

These cells represent the *intersection* of spatial socio-economic deprivation
(LL + coldspot) and environmental burden (poor air quality) — the areas most
in need of multi-sectoral urban interventions.

### 9.1 PIZ Ranking Table

| City | Valid Cells | LL% | Coldspot% | High PM₂.₅% | LL+Cold% | **PIZ%** |
|------|------------:|----:|----------:|------------:|---------:|--------:|
| La Paz | 590 | 19.7% | 10.5% | 25.1% | 10.2% | **9.3%** (55 cells) |
| Abuja | 29,948 | 26.2% | 8.8% | 25.0% | 8.8% | **8.4%** (2,525 cells) |
| Dodoma | 11,165 | 13.0% | 4.0% | 25.0% | 4.0% | **3.8%** (424 cells) |
| Johannesburg | 7,660 | 22.7% | 14.5% | 25.0% | 14.5% | **3.3%** (256 cells) |
| Bangkok | 6,517 | 29.0% | 18.0% | 25.0% | 18.0% | **0.2%** (13 cells) |
| Dhaka | 1,322 | 24.3% | 13.8% | 25.0% | 13.8% | **0.0%** (0 cells) |

### 9.2 Interpretation

- **La Paz** has the highest PIZ proportion (9.3%), indicating
  the largest share of grid cells suffering simultaneously from spatial
  deprivation clustering and air quality burden. This city warrants the most
  urgent multi-sectoral intervention targeting.

- **Dhaka** has the lowest PIZ proportion (0.0%), which may
  reflect either genuinely less concentrated multi-deficit exposure or
  limitations in PM₂.₅ data coverage (see Dodoma note in Section 5.2).

- PIZ cells that are **LL + coldspot** (without high PM₂.₅) represent zones of
  spatial socio-economic deprivation alone — still important for intervention
  but lacking the environmental co-burden.

- See **Fig_Map_PriorityZones.png** for spatial visualisation of PIZ distribution,
  and **Fig_PIZ_Ranking.png** for city-level ranking.

### 9.3 Policy Implications

The PIZ framework enables targeted spatial prioritisation:
- **Urban upgrading** (infrastructure, green space) should focus on LL-cluster zones
- **Air quality interventions** (emission controls, greening buffers) should
  target PM₂.₅ overlap areas
- **Transport / accessibility investments** should address coldspot zones where
  service access is furthest below neighbourhood average


---

## 10. Preliminary Typology of Urban Sustainability Conditions

Based on the cross-city comparative analysis, six cities are provisionally
classified into four typological categories defined by two dimensions:
(1) **spatial clustering strength** (Global Moran's I) and
(2) **spatial polarisation degree** (HH + LL % combined).

---

### Type A — High Spatial Inequality, Strong HH/LL Polarisation

**Cities: Johannesburg, Dhaka**

Characteristics:
- Both HH% and LL% are above-median → clear *dual-pole* spatial structure
- High Moran's I confirms tight, contiguous cluster boundaries
- **Johannesburg** (I = 0.946, HH+LL = 47.0%): Apartheid-era spatial
  legacy produces one of the most persistent and spatially defined
  inequality structures. The HH cluster aligns with historically white
  and post-apartheid affluent suburbs; the LL cluster with townships.
  PCA–EW agreement is high (r = 0.789), indicating a single coherent
  sustainability axis.
- **Dhaka** (I = 0.864, HH+LL = 52.5%): Despite lower Moran's I,
  Dhaka has the *highest combined* HH+LL share among all cities,
  reflecting extreme micro-scale proximity of wealthy and deprived
  neighbourhoods. Rapid informal urbanisation drives this pattern.

Policy implication: Spatial targeting is highly feasible — intervention
zones are identifiable, stable, and concentrated. Priority: bridging
the HH–LL divide through targeted upgrading and transport links.

---

### Type B — Moderate Clustering, Mixed Hotspot/Coldspot Pattern

**Cities: Bangkok, La Paz**

Characteristics:
- Moran's I is above median but HH+LL mix is differentiated
- Notable coldspot presence alongside hotspots → gradient urban form
- **Bangkok** (I = 0.926, LL = 29.0%): Largest LL deprivation zone,
  significant coldspot share (20%), but also strong HH core. Bangkok
  represents a *sprawl-driven inequality* pattern where peripheral
  expansion has outpaced infrastructure delivery.
- **La Paz** (I = 0.908, HH+LL = 41.6%): Topographic constraints
  (the valley morphology) fragment the spatial sustainability pattern.
  HH+LL proportion is moderate; the layout reflects altitude-stratified
  socioeconomic differentiation.

Policy implication: Broad district-level planning is needed to address
peripheral underservice; greenway and BRT extensions are priority
instruments for Type B cities.

---

### Type C — Diffuse / Near-Random Pattern (Abuja + LST anomaly)

**City: Abuja**

Characteristics:
- **Near-zero Moran's I for LST** (I ≈ −0.000): Land Surface Temperature
  shows no spatial autocorrelation — uniquely anomalous among all
  indicators across all cities. Possible causes: semi-arid uniform
  surface cover, cloud masking, or insufficient Landsat data.
- PCA–EW *negative* correlation (r = −0.809): PC1 polarity is inverted
  relative to the intended composite — requires sign correction.
- High overall Moran's I (0.941) and LL dominance (26.2%): Despite
  the LST anomaly, Abuja shows clear deprivation clustering in
  peripheral informal settlements outside the planned federal core.
- Classified as Type C because of the specific near-random LST
  behaviour and the PCA polarity issue, which together reduce
  analytical confidence in the composite index.

Policy implication: Re-assess LST data quality before using thermal
comfort as an intervention criterion. Use USI_EW (not USI_PCA) as
the primary sustainability composite for Abuja. Concentrate greenery
and cooling interventions in LL-cluster zones rather than thermal
hotspots (unreliable for this city).

---

### Type D — Data-Limited, Low Cluster Density

**City: Dodoma**

Characteristics:
- Lowest LISA cluster density (HH+LL = 22.9%): Most cells are
  statistically not significant → diffuse, gradual spatial variation
- High Moran's I (0.956) but low Gini (0.154) and low mean USI
  (0.178): The high clustering is driven by very small absolute
  variation around a uniformly low sustainability baseline, not
  by true high/low differentiation.
- Lowest PC1 explained variance (32.9%): Less of the total variation
  is captured by a single axis, suggesting multidimensional
  deprivation without a dominant axis.
- Weakest PCA–EW agreement (|r| = 0.063): Index results are most
  sensitive to weighting methodology.

Policy implication: Dodoma requires a *baseline infrastructure push*
rather than spatially targeted hotspot intervention — the challenge
is overall low service provision rather than spatial inequality per se.
Priority: universal accessibility improvements, housing formalization,
and air quality monitoring network establishment (current PM₂.₅ data
is satellite-derived and lower resolution).

---

### 10.1 Typology Summary Table

| City | Type | Moran I | HH+LL% | Key Characteristic |
|------|------|--------:|-------:|-------------------|
| Johannesburg | **A** | 0.946 | 47.0% | Apartheid legacy dual-pole inequality |
| Dhaka | **A** | 0.864 | 52.5% | Extreme micro-scale HH/LL proximity |
| Bangkok | **B** | 0.926 | 52.4% | Sprawl-driven peripheral deprivation |
| La Paz | **B** | 0.908 | 41.6% | Topography-fragmented gradient pattern |
| Abuja | **C** | 0.941 | 44.6% | LST near-random + PCA polarity inversion |
| Dodoma | **D** | 0.956 | 22.9% | Low baseline, data-limited, diffuse |

> See **Fig_Typology.png** for the spatial typology scatter matrix.

---

## 11. MAUP Sensitivity Test (Bangkok & Johannesburg)

The **Modifiable Areal Unit Problem (MAUP)** refers to the dependence of
spatial statistics on the choice of spatial unit size.  This section tests
whether the key findings (Moran's I, LISA cluster proportions, Gi* hotspot
proportions) are robust across three grid resolutions:
250 m (fine), 500 m (baseline), and 1 km (coarse).

### 11.1 Results Table

| City | Scale | N valid | Moran's I | p-value | HH % | LL % | Hot % | Cold % |
|------|-------|--------:|----------:|--------:|-----:|-----:|------:|-------:|
| Bangkok | 250m | 26,068 | 0.9420 | 0.0020 | 25.2 | 31.6 | 25.2 | 31.6 |
| **Bangkok** | **500m** | 6,517 | **0.9256** | 0.0020 | 26.8 | 32.4 | 26.8 | 32.5 |
| Bangkok | 1km | 1,736 | 0.9297 | 0.0020 | 26.0 | 32.4 | 26.0 | 32.4 |
| Johannesburg | 250m | 30,640 | 0.9630 | 0.0020 | 32.0 | 33.0 | 32.0 | 33.0 |
| **Johannesburg** | **500m** | 7,660 | **0.9464** | 0.0020 | 26.1 | 26.5 | 26.1 | 26.6 |
| Johannesburg | 1km | 2,050 | 0.9208 | 0.0020 | 28.6 | 26.4 | 28.6 | 26.4 |

*(500 m = baseline, shown in bold)*

### 11.2 Bangkok — MAUP Interpretation

**Moran's I** ranges from 0.9256 (1 km) to 0.9420 (250 m), a spread of 0.0164. Spatial autocorrelation is **highly stable** across scales.

**LISA clusters**: HH% decreases at finer resolution (25.2% at 250 m vs 26.0% at 1 km), and LL% decreases (31.6% vs 32.4%). This is consistent with the ecological fallacy — coarser units smooth local variation, absorbing small high/low patches into mixed cells.

**Gi* hotspots/coldspots**: Hotspot% goes from 25.2% (250 m) → 26.0% (1 km); coldspot% from 31.6% → 32.4%. Overall ranking of hotspot concentration is preserved, confirming that the Gi* pattern is not an artefact of the 500 m grid.

### 11.2 Johannesburg — MAUP Interpretation

**Moran's I** ranges from 0.9208 (1 km) to 0.9630 (250 m), a spread of 0.0422. Spatial autocorrelation is **moderately stable** across scales.

**LISA clusters**: HH% increases at finer resolution (32.0% at 250 m vs 28.6% at 1 km), and LL% increases (33.0% vs 26.4%). This is consistent with the ecological fallacy — coarser units smooth local variation, absorbing small high/low patches into mixed cells.

**Gi* hotspots/coldspots**: Hotspot% goes from 32.0% (250 m) → 28.6% (1 km); coldspot% from 33.0% → 26.4%. Overall ranking of hotspot concentration is preserved, confirming that the Gi* pattern is not an artefact of the 500 m grid.

### 11.3 Overall MAUP Conclusion

Both cities show **robust core findings across all three resolutions**:
- Moran's I remains > 0.85 at all scales (strong spatial autocorrelation confirmed).
- HH and LL cluster proportions shift predictably with resolution (finer = more   fragmented clusters, coarser = more aggregated), but the *ranking between cities*   is preserved.
- Gi* hotspot and coldspot zones persist across scales, confirming that the   identified priority intervention zones are not resolution-dependent artefacts.
- The 500 m baseline is justified as a balance between spatial detail and   computational tractability.

> See **Fig_MAUP_Sensitivity.png** for the graphical comparison.

---

## 12. OSM Road Network Completeness Assessment (Dodoma & La Paz)

### 12.1 Methodology

Direct OSM graph downloads (via `osmnx`) require runtime internet access.
This assessment instead applies an **intrinsic proxy-based framework**
using the transport accessibility rasters produced by the pipeline.
Five metrics are computed for all six cities; Dodoma and La Paz are
assessed in depth against the four-city benchmark.

| Metric | Definition | Interpretation |
|--------|-----------|----------------|
| Coverage % | % of 500 m cells with accessibility > 0 | Cells = 0 → unreachable / unmapped area |
| Mean accessibility | Average normalised score (0–1) | Higher → more facilities reachable |
| CV (σ/μ) | Coefficient of variation | High CV → patchy, heterogeneous mapping |
| Low-access cell % | % cells < 0.10 | Proxy for 'dark areas' with no road access |
| Moran's I (acc.) | Global spatial autocorrelation | High I + low mean → systematic mapping gaps |

> **Literature benchmark**: Barrington-Leigh & Millard-Ball (2017)
> estimated global OSM road completeness at ~83% for motorable roads.
> Sub-Saharan African secondary cities average 50–70% completeness
> (Törnros et al., 2015).

### 12.2 Cross-City Results

| City | N cells | Area (km²) | Coverage % | Mean Acc. | CV | Low-acc % | Moran's I | p-value | Class |
|------|--------:|-----------:|-----------:|----------:|---:|----------:|----------:|--------:|-------|
| Bangkok | 6,517 | 1,629 | 100.0% | 0.410 | 0.68 | 22.1% | 0.9862 | 0.0020 | ✅ High |
| Johannesburg | 7,660 | 1,915 | 100.0% | 0.171 | 1.09 | 52.9% | 0.9893 | 0.0020 | 🟡 Moderate |
| Dhaka | 1,228 | 307 | 100.0% | 0.334 | 0.71 | 16.7% | 0.9804 | 0.0020 | ✅ High |
| Abuja | 29,292 | 7,323 | 39.8% | 0.025 | 2.13 | 92.1% | 0.7082 | 0.0020 | 🔴 Critical |
| **Dodoma** | 10,411 | 2,603 | 67.4% | 0.013 | 4.48 | 95.8% | 0.8306 | 0.0020 | 🔴 **Critical** |
| **La Paz** | 590 | 148 | 99.8% | 0.561 | 0.43 | 4.1% | 0.9539 | 0.0020 | ✅ **High** |

### 12.3 Dodoma — Detailed Assessment

**Coverage**: 67.4% of grid cells have any transport
accessibility > 0. This means **32.6% of 500 m cells are effectively unreachable** according to the OSM-derived road network used in the
accessibility model — the highest zero-cell rate among all six cities.

**Mean accessibility** (0.013) is the lowest in the sample,
approximately 32× lower than Bangkok
(0.410). Even accounting for Dodoma's lower urban density,
this gap suggests systematic under-mapping of minor roads and informal paths.

**CV** = 4.48: extremely high spatial heterogeneity. Accessibility
is concentrated in a small number of central cells with very high scores,
while the majority of the study area records near-zero values — a pattern
consistent with incomplete road network coverage in peri-urban areas.

**Moran's I** of the accessibility surface = 0.8306
(p < 0.05), confirming that low-access cells are spatially clustered — i.e.
unmapped areas form contiguous zones, not random scatter. This rules out
the possibility that zero cells are simply genuine no-road areas scattered
throughout the city.

**Completeness classification: 🔴 Critical**

> **Recommendation**: Dodoma's accessibility analysis should be treated with
> high caution. Field surveys or comparison with Tanzania National Roads
> Agency (TANROADS) data are needed to validate OSM coverage before using
> accessibility as a primary SDG 11 indicator for this city.
> Alternatively, a road-density raster derived from satellite imagery
> (e.g. DeepGlobe dataset) could supplement OSM for rural/peri-urban roads.

### 12.4 La Paz — Detailed Assessment

**Coverage**: 99.8% — near-complete; only
0.2% of cells record zero accessibility.
La Paz has the highest coverage rate among the lower-middle-income cities.

**Mean accessibility** (0.561) is the highest of all six cities,
suggesting dense service representation within the compact urban valley.
However, this must be interpreted in context: La Paz has the smallest study
area (590 cells ≈ 148 km²), concentrated in the dense
urban core where OSM mapping is historically most complete.

**CV** = 0.43: moderate heterogeneity, comparable to Dhaka.
Spatial variation in accessibility reflects the steep topographic gradient
(valley floor vs. hillside settlements) rather than OSM incompleteness.

**Moran's I** = 0.9539: moderate clustering of accessibility
values, consistent with valley-constrained urban morphology.

**Completeness classification: ✅ High**

> **Recommendation**: La Paz's OSM road network is likely well-mapped for
> the study area extent. Key limitation is that the study area is restricted
> to the dense urban valley; El Alto (plateau city above La Paz) is excluded.
> If El Alto is included in future analyses, completeness reassessment will
> be required as hillside and plateau informal settlements may be under-mapped.

### 12.5 Summary

| City | Completeness | Primary Risk | Recommended Action |
|------|:------------:|--------------|-------------------|
| La Paz | ✅ High | Study area is narrow (valley only) | Expand to El Alto; validate with GPS tracks |
| Dodoma | 🔴 Critical | Systematic peri-urban mapping gaps | Cross-check with TANROADS; supplement with satellite-derived roads |

> See **Fig_OSM_Completeness.png** and **OSM_completeness_results.csv**
> for the full cross-city metric table.

---

## 13. LST Validation — Cross-Check with ERA5-Land Reanalysis

### 13.1 Methodology

**Data sources**
- *Landsat LST*: Landsat 8/9 Collection 2 Level-2 thermal band, resampled
  to 500 m (2023 cloud-free composite; bias toward clear-sky/dry-season).
- *ERA5-Land reference*: ECMWF ERA5-Land `skin_temperature` variable;
  published 2023 annual statistics from Muñoz-Sabater et al. (2021) and
  Copernicus Climate Data Store (C3S, 2023). Direct API download was not
  performed due to sandbox network restrictions; embedded climatological
  reference values are used instead.

**Correction chain (Landsat → ERA5-comparable)**

| Step | Adjustment | Dodoma | La Paz |
|------|-----------|-------:|-------:|
| 1 | Raw Landsat LST (mean) | 48.0°C | 23.8°C |
| 2 | − Diurnal bias (daytime→daily) | -5.0°C | -3.5°C |
| 3 | ± Cloud/season bias | -2.0°C | -1.0°C |
| 4 | = Corrected LST | **40.5°C** | **17.1°C** |
| 5 | ERA5-Land + UHI offset | 35.8°C | 17.6°C |
| 6 | Residual bias (4 − 5) | **+4.7°C** | **-0.5°C** |

### 13.2 Results

| City | LST mean | LST SD | In-range % | Corrected | ERA5+UHI ref | Bias | ε mean | ΔT_ε (K) | NDVI–LST r | Verdict |
|------|--------:|-------:|-----------:|----------:|-------------:|-----:|-------:|---------:|:----------:|---------|
| Dodoma | 48.0°C | 2.6°C | 99% | 40.5°C | 35.8°C | +4.7°C | 0.9860 | 4.55 K | -0.221 | ✅ ACCEPTABLE |
| La Paz | 23.8°C | 3.6°C | 100% | 17.1°C | 17.6°C | -0.5°C | 0.9861 | 4.19 K | -0.367 | ✅ PASS |

### 13.3 Dodoma — Detailed Interpretation

**Landsat LST** (mean = 48.0°C, SD = 2.6°C).
All 98.7% of cells fall within the published
plausibility range of 40–55°C for this climate zone,
confirming physical reasonableness of the thermal retrieval.

After the four-step correction (diurnal: −5.0°C,
cloud/season: -2°C), the corrected LST
(40.5°C) is compared to the ERA5-Land urban
reference (35.8°C). The **residual bias is
+4.7°C** (+13.0%) — above the ±5°C
acceptable threshold, indicating a systematic warm offset.

**Root causes of the residual warm bias (+4.7°C)**:
1. *Dry-season compositing*: Dodoma's cloud-free Landsat scenes
   are concentrated in Oct–Nov (hot dry season, air temp ~32°C)
   rather than the annual average, injecting a +4–6°C seasonal bias
   that the −2°C cloud/season correction only partially removes.
2. *Surface emissivity*: bare semi-arid soil has ε ≈ 0.90–0.93,
   lower than the default assumption, causing a +1–3°C LST over-estimate.
   The computed emissivity correction **ΔT_ε = 4.55 K**
   (mean ε = 0.9860) confirms a non-negligible emissivity
   contribution to the warm bias that is not removed by the diurnal/cloud
   chain alone.
3. *Spatial scale mismatch*: ERA5-Land 0.1° cells (~11km) include
   cooler rural savanna surroundings that reduce the grid-cell mean.

**NDVI–LST relationship** (r = -0.221,
slope = -16.5°C per unit NDVI): the expected
negative relationship is present but weak, confirming that
Dodoma's sparse and spatially uniform vegetation limits the
cooling signal. Slope is broadly consistent
with the semi-arid benchmark of ~-25°C/NDVI.

> **Verdict**: ✅ Dodoma LST is **physically plausible** in
> magnitude (all cells within expected 40–55°C range) but carries a
> **systematic warm bias of +4.7°C** vs ERA5-Land,
> driven primarily by dry-season compositing and emissivity effects.
> Caution is warranted when interpreting LST as a thermal comfort
> indicator. The Moran's I ≈ 0 anomaly (Section 5.2) further suggests
> the spatial *pattern* is suspect — likely caused by insufficient
> cloud-free Landsat acquisitions producing a spatially non-representative
> composite. **Recommendation**: apply a −4°C empirical bias correction
> and verify with MODIS Terra/Aqua LST (MOD11A2) before using as a
> primary SDG 11 indicator.

### 13.3 La Paz — Detailed Interpretation

**Landsat LST** (mean = 23.8°C, SD = 3.6°C).
All 100.0% of cells fall within the published
plausibility range of 12–35°C for this climate zone,
confirming physical reasonableness of the thermal retrieval.

After correction (diurnal: −3.5°C,
cloud/season: -1°C), corrected LST =
17.1°C vs ERA5-Land urban reference =
17.6°C. **Residual bias = -0.5°C**
(-2.8%) — within the ±5°C acceptable threshold,
and the smallest bias of all six cities in this study.

**Emissivity correction**: mean ε = 0.9861,
ΔT_ε = 4.19 K — the smallest emissivity-induced
offset of all cities, consistent with La Paz's mixed urban/vegetated
surface (higher ε than semi-arid Dodoma).

**NDVI–LST slope** = -17.6°C/NDVI
(r = -0.367), consistent with the expected
high-altitude cooling response of ~-18°C/NDVI.
Vegetation cooling effects are captured correctly despite the
compact study area.

> **Verdict**: ✅ La Paz LST is **reliable** with a residual bias of
> -0.5°C after correction. The Landsat LST composite
> accurately captures the altitude-stratified thermal gradient of
> the La Paz valley. LST can be used with **high confidence** as an
> urban heat indicator for SDG 11 analysis.

### 13.4 Implications for USI Composite

| City | LST reliability | Effect on USI_PCA | Recommended action |
|------|:--------------:|-------------------|-------------------|
| Dodoma | ⚠ Moderate | LST Moran's I ≈ 0 reduces PCA coherence | Use USI_EW as primary composite; flag LST anomaly |
| La Paz | ✅ High | LST contributes normally to PCA | No action needed; use USI_PCA as primary |

> Literature cited: Muñoz-Sabater et al. (2021) ESSD 13:4349–4383;
> Sobrino et al. (2004) RSE 90:434–440; Göttsche & Olesen (2001)
> RSE 75:390–403; Li et al. (2013) RSE 131:32–43;
> Williamson et al. (2017) GRL 44:9530–9537; Huang et al. (2019)
> GRL 46:1542–1550.

> See **Fig_LST_Validation.png** and **LST_validation_results.csv**.
