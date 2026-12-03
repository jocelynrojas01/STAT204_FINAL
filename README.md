# Urban Garden Soil Ecology

### Multi-scale Drivers of Soil Arthropod Communities and Soil Health in Urban Gardens

STAT 204 - Fall 2026 \| Carmen Marshall and Jocelyn Rojas

------------------------------------------------------------------------

## 🪏 Project Overview

Urban community gardens are important agroecological spaces that contribute to local food production, urban biodiversity, and carbon storage through soil stewardship. However, relatively little is understood about how variation in garden characteristics and surrounding landscapes influences below-ground biodiversity and soil health.

This project investigates how **local- and landscape-level variation shapes soil arthropod communities and soil properties** across 15 urban community gardens in the San Francisco Bay Area and Central Coast regions of California.

Soil arthropods, including millipedes, beetles, and ants, contribute to important below-ground processes such as organic matter decomposition, nutrient cycling, and soil structure formation. Understanding the ecological factors that influence these communities can provide insight into the relationships between urban agricultural management, biodiversity, and soil health.

We integrate four data sets to examine how variation in surrounding land cover, garden characteristics, micro-habitats (e.g. garden beds and pathways), and soil properties influences soil arthropod abundance, richness, and functional diversity.\

------------------------------------------------------------------------

## 🐜 Research Questions

Our research examines how local garden characteristics and broader landscape contexts influence below-ground biodiversity and soil health indicators.

**RQ1. Landscape-level influences**

How do different land cover classes surrounding urban gardens influence observed soil arthropod abundance?

**RQ2. Garden-level influences**

How do garden characteristics and micro-habitats influence soil arthropod abundance and richness?

**RQ3. Soil ecological relationships**

How is soil arthropod abundance and richness associated with soil properties?

------------------------------------------------------------------------

## 📊 Data Set Overview

This project integrates four data sets capturing ecological variation within and across 15 urban community gardens.

| Raw Data Sets | Description | Key Variables |
|------------------------|------------------------|------------------------|
| `macro_aps.csv` | Soil arthropod taxonomy | Taxonomic groups: class, order, family |
| `soil_health.csv` | Physical and chemical soil health properties | Inorganic N, bulk density, CBH enzyme |
| `garden_landscape.csv` | Land cover composition within a 250-m buffer surrounding each garden | Open, urban, natural, agricultural land cover |
| `garden_local.csv` | Local garden characteristics and vegetation complexity | Plant diversity, ground cover, canopy cover, vegetation structure |

### Variable Explanations

#### 1. Local Garden Characteristics

**Data set:** `garden_local`

This data set describes the physical characteristics, vegetation composition, and sampling information for each urban garden.

| Variable | Description |
|:-----------------------------------|:-----------------------------------|
| `month` | Category of sample dates in 2026. March: 3/19–3/24; June: 6/25–7/15; August: 8/4–8/8. |
| `site` | Name or shorthand used for each garden site. |
| `county` | County where the garden is located (Santa Clara, Santa Cruz, or Monterey). |
| `size` | Size of the garden in acres. |
| `year` | Year that the garden was founded. |
| `age` | Age of the garden in years; equivalent to the number of years the garden has been cultivated. |
| `canopy` | Average percentage of canopy cover (overhead vegetation), measured at five points in the 20 × 20 m plot using a concave spherical crown densiometer. |
| `bare` | Average percentage of bare ground cover sampled within eight 1 × 1 m plots in the 20 × 20 m plot. |
| `grass` | Average percentage of grass cover sampled within eight 1 × 1 m plots in the 20 × 20 m plot. |
| `herbaceous` | Average percentage of herbaceous cover sampled within eight 1 × 1 m plots in the 20 × 20 m plot. |
| `rocks` | Average percentage of rock cover sampled within eight 1 × 1 m plots in the 20 × 20 m plot. |
| `litter` | Average percentage of leaf litter cover sampled within eight 1 × 1 m plots in the 20 × 20 m plot. |
| `mulch` | Average percentage of mulch or wood chip cover sampled within eight 1 × 1 m plots in the 20 × 20 m plot. |
| `straw` | Average percentage of straw cover sampled within eight 1 × 1 m plots in the 20 × 20 m plot. |
| `veght` | Average height (cm) of herbaceous vegetation sampled within eight 1 × 1 m plots in the 20 × 20 m plot. |
| `herbspp` | Number of plant species recorded within eight 1 × 1 m plots across each sampling month. Monthly values represent cumulative species richness across plots; overall values are averages across sampled months. |
| `numflowers` | Average number of flowers in one of the eight 1 × 1 m plots sampled within the 20 × 20 m plot. |
| `herbsppflower` | Number of flowering plant species recorded within eight 1 × 1 m plots across each sampling month. Monthly values represent cumulative species richness across plots; overall values are averages across sampled months. |
| `allsppflower` | Exhaustive list of all flowering plant species (herbaceous plants, trees, and shrubs) within the 20 × 20 m plot. Sampled in March and August only. |
| `numtreeshrub` | Total number of tree and shrub individuals present in the 20 × 20 m plot. Sampled in June 2026 only. |
| `numtreeshrubflower` | Total number of tree and shrub individuals in flower in the 20 × 20 m plot. Sampled in June 2026 only. |
| `numtreeshrubspp` | Total number of tree and shrub species present in the 20 × 20 m plot. Sampled in June 2026 only. |
| `numtreeshrubsppflower` | Total number of tree and shrub species in flower in the 20 × 20 m plot. Sampled in June 2026 only. |

#### 2. Surrounding Landscape Characteristics

**Data set:** `garden_landscape`

This data set describes the composition of surrounding land cover within multiple spatial buffers around each garden. Landscape variables are derived from the National Land Cover Database (NLCD).

#### Landscape variable and land cover classifications

| Variable | Description | NLCD categories |
|:-----------------------|:-----------------------|:-----------------------|
| `Open250m` | Open habitat, including lawns, parks, and golf courses. | 21 |
| `Urban250m` | Urban habitat, including low-, medium-, and high-intensity development. | 22, 23, 24 |
| `Natural250m` | Natural habitat, including deciduous, evergreen, and mixed forests, shrub/scrub, and grassland/herbaceous areas. | 41, 42, 43, 52, 71 |
| `Ag250m` | Agricultural habitat, including cultivated crops and pasture/hay. | 81, 82 |

#### 3. Soil Health Characteristics

**Data set:** `soil_health`

This data set contains soil sample identifiers, sampling locations, and soil health measurements collected from garden beds and pathways.

#### Sample information

| Variable | Description |
|:-----------------------------------|:-----------------------------------|
| `sample_id` | Unique sample identifier. Format consists of a two-letter code representing the garden site, sampling round, micro-habitat type (cultivated bed or fallow pathway), and replicate. |
| `microhabitat` | Soil sampling location: garden beds and garden pathways experiencing varying levels of management and disturbance. |
| `replicate` | Soil samples collected in triplicate, with three samples per micro-habitat per garden. |

#### Soil health indicators

| Variable | Description |
|:-----------------------------------|:-----------------------------------|
| `nh4_ug_g` | Micrograms of ammonium (NH4) nitrogen per gram of dry soil. |
| `no3_ug_g` | Micrograms of nitrate (NO3) nitrogen per gram of dry soil. |
| `cbh_mmol_g_h` | Millimoles of product per gram of dry soil per hour. Measures the potential catalytic activity of the extracellular enzyme cellobiohydrolase (CBH) in a soil sample. |
| `bulk_density` | Measure of soil compactness. |

#### 4. Soil Arthropod Community Characteristics

**Dataset:** `macro_aps`

This dataset describes soil arthropod community composition, taxonomic classification, and ecological-morphological characteristics.

| Variable | Description |
|:-----------------------------------|:-----------------------------------|
| `region` | Region where the garden is located in relation to Santa Cruz County (North, Central, or South). |
| `size_category` | Arthropod size classification: macro (\> 2 mm) and meso (\< 2 mm), determined using a sieve. |
| `class` | Taxonomic classification at the class level (lowest taxonomic specificity). |
| `order` | Taxonomic classification at the order level (intermediate taxonomic specificity). |
| `family` | Taxonomic classification at the family level (highest taxonomic specificity used in this project). |
| `juvenile` | Indicates whether an individual was classified as a juvenile (yes/no). |
| `emi-score` | Ecological-morphological index score. |

Our final clean data set used for all analyses: `soil.csv`

## 🫜 Experimental Design

### Sampling Structure

-   **15 urban community gardens** across three counties in California (Santa Cruz, Santa Clara, and Monterey Counties)
-   Multiple micro-habitats sampled within individual gardens. (3 replicates per micro-habitat per garden)
-   Micro-habitats include garden beds and pathways.
-   Landscape characteristics quantified within a 250-m radius of each garden using data from the National Land Cover Data Base

## 💻 Repository Structure

``` text
STAT204_Final/
│
├── README.md
│
├── data/
│   ├── raw/
│   └── processed/
│
├── scripts/
│   ├── 01_data_cleaning.R
│   ├── 02a_eda_carmen.R
│   ├── 02b_eda_jocelyn.R
│
├── figures/
│
└── STAT204_FINAL.Rproj
```

## 🛠️ Tools & Packages

Analyses are conducted in R using packages for data manipulation, visualization, and statistical modeling.

-   [R](https://www.r-project.org/)
-   [tidyverse](https://www.tidyverse.org/)
-   [ggplot2](https://ggplot2.tidyverse.org/)
-   [lme4](https://cran.r-project.org/package=lme4)
-   [glmmTMB](https://cran.r-project.org/package=glmmTMB)
-   [DHARMa](https://cran.r-project.org/package=DHARMa)
