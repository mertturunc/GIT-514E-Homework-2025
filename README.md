# GIT 514E - Geostatistics Homework 2025

## Project Overview

This repository contains a comprehensive geostatistical analysis comparing **Ordinary Kriging (OK)** and **Inverse Distance Weighting (IDW)** interpolation methods for spatial data analysis. The project is designed as a self-study assignment that includes:

- Deep literature review on geostatistical analysis
- Practical application creating prediction surfaces from point data
- Comparative analysis of geostatistical (OK) and deterministic (IDW) methods

## Study Area

**Location:** Hungary, Central Europe

**Data Source:** World Soil Information Service (WoSIS) - pH in KCl solution dataset (`hungary_phkc.csv`)

**Variable:** pH in KCl solution - A measure of the acidity or alkalinity in soils, defined as the negative logarithm (base 10) of the activity of hydronium ions (H+) in a KCl solution.

**Dataset Details:**
- Final dataset: 1,139 unique sampling locations
- Spatial extent: ~494 km (E-W) × ~311 km (N-S)
- Coordinate system: Hungarian EOV (EPSG:23700) for analysis, WGS84 (EPSG:4326) for visualization

## Repository Structure

```
GIT_514E_Homework_2025/
├── notebooks/
│   └── geostatistical_analysis.ipynb  # Main analysis notebook
├── data/                               # Data directory
│   ├── hungary_phkc.csv               # WoSIS pH in KCl solution data
│   └── hungary.geojson                # Hungary administrative boundary
├── figures/                            # Generated figures and plots
├── outputs/                            # Analysis outputs (CSV files, etc.)
├── paper/                              # LaTeX paper directory
│   ├── paper.tex                      # Main LaTeX paper (IEEE format)
│   └── figures/                       # Paper figures
├── pyproject.toml                      # Python dependencies
└── README.md                           # This file
```

## Setup Instructions

### 1. Install Dependencies

This project uses Python 3.10 to 3.12 (Python 3.13 is not yet supported due to dependency compatibility). Install dependencies using:

```bash
pip install -e .
```

Or install manually:

```bash
pip install numpy pandas geopandas matplotlib seaborn scipy pykrige shapely jupyter ipykernel
```

### 2. Run the Analysis

1. Start Jupyter Notebook:
   ```bash
   jupyter notebook
   ```

2. Open `notebooks/geostatistical_analysis.ipynb`

3. Run all cells sequentially to perform the complete analysis

## Analysis Workflow

The notebook follows this workflow:

1. **Data Loading and Preprocessing**
   - Load WoSIS dataset (hungary_phkc.csv)
   - Filter surface layer data (upper depth = 0 cm)
   - Convert to GeoDataFrame
   - Clip to Hungary administrative boundaries
   - Reproject to Hungarian coordinate system (HD72/EOV - EPSG:23700) for variogram analysis

2. **Exploratory Data Analysis (EDA)**
   - Study area map
   - Summary statistics
   - Distribution analysis (histograms, box plots)
   - Spatial pattern analysis

3. **Variogram Modeling**
   - Experimental semivariogram calculation
   - Fitting theoretical models (spherical, Gaussian)
   - Parameter estimation (nugget, sill, range)

4. **Interpolation Techniques**
   - **Ordinary Kriging (OK)**: Geostatistical method with variogram modeling
   - **Inverse Distance Weighting (IDW)**: Deterministic method with varying power parameters

5. **Validation**
   - Leave-one-out cross-validation
   - Performance metrics (RMSE, MAE, R²)
   - Validation plots (scatter plots, residual analysis)

6. **Results and Comparison**
   - Comparison summary table
   - Visualization of prediction surfaces
   - Discussion of findings

## Generated Outputs

The analysis generates several outputs:

### Figures (saved to `figures/`):
- `study-area.png` - Study area map with sampling points and Hungary borders
- `histogram.png` - Distribution of pH values in KCl solution
- `eda_scatter.png` - Spatial pattern analysis (pH vs longitude/latitude)
- `semivariogram.png` - Experimental and fitted variogram models (spherical and Gaussian)
- `prediction-surface.png` - OK prediction surface and variance (with input points)
- `prediction-surface-ok-raster-only.png` - OK prediction surface (raster only, no input points)
- `prediction-surface-idw.png` - IDW prediction surfaces with power 1, 2, 3 (with input points)
- `prediction-surface-idw-raster-only.png` - IDW prediction surfaces (raster only, no input points)
- `scatter-plot.png` - Observed vs predicted values for OK and IDW
- `residual-analysis.png` - Residual analysis plots for both methods

### Outputs (saved to `outputs/`):
- `comparison_metrics.csv` - Comparison table with validation metrics

## Key Features

- **Comprehensive Analysis**: Complete workflow from data loading to validation
- **Multiple Methods**: Comparison of OK and IDW with different parameters
- **Visualization**: High-quality plots for all analysis steps
- **Reproducible**: Well-documented code with clear explanations
- **Extensible**: Easy to modify for different datasets or study areas

## Dependencies

- **numpy** - Numerical computations
- **pandas** - Data manipulation
- **geopandas** - Spatial data handling
- **matplotlib** - Plotting
- **seaborn** - Statistical visualization
- **scipy** - Scientific computing (for variogram calculation and optimization)
- **pykrige** - Kriging interpolation
- **shapely** - Geometric operations
- **jupyter** - Notebook environment

**Note:** This project uses Python 3.10 to 3.12 (Python 3.13 is not yet supported due to dependency compatibility).

## Paper

The LaTeX paper (`paper/paper.tex`) follows IEEE Transactions format and includes:
- Literature review on geostatistical interpolation methods
- Study area and data sources (Hungary, WoSIS dataset)
- Methodology (OK and IDW implementation in Python)
- Results and discussion with actual analysis findings
- Conclusions

The paper includes all generated figures and references the GitHub repository: https://github.com/mertturunc/GIT-514E-Homework-2025

## License

This project is for educational purposes as part of GIT 514E - Geostatistics course.


