# Wind Turbine YAW System Analysis

## Project Overview

This project provides a comprehensive analysis of the YAW system performance in wind turbines using real-world operational data from the Kelmarsh wind farm. The YAW system is critical for maximizing energy production by continuously aligning the turbine's rotor perpendicular to the wind direction while minimizing mechanical stress on the turbine components.

## Table of Contents

- [Background](#background)
- [Data Source](#data-source)
- [Installation & Setup](#installation--setup)
- [Methodology](#methodology)
- [Key Findings](#key-findings)
- [Code Structure](#code-structure)
- [Results & Visualizations](#results--visualizations)
- [Recommendations](#recommendations)
- [Future Work](#future-work)
- [References](#references)

## Background

### What is a YAW System?

The yaw system in a wind turbine is a mechanism that rotates the nacelle and rotor horizontally to face the wind direction. Its main purposes are:

1. **Maximize energy production** by aligning the rotor perpendicular to the wind
2. **Reduce structural stress** on the turbine components
3. **Protect the turbine** from damage in extreme conditions

### Key Components

- **Yaw drive motors**: Provide the torque to rotate the nacelle
- **Yaw bearing**: Large bearing that allows rotation of the nacelle
- **Yaw brake**: Holds the nacelle in position when not actively yawing
- **Wind vane and anemometer**: Measure wind direction and speed
- **Control system**: Processes sensor data and commands yaw movements

### Operation Principle

The yaw system continuously measures wind direction and adjusts the nacelle's position when misalignment (yaw error) exceeds a set threshold. This balance between responsiveness and component wear is crucial for optimal turbine performance and longevity.

## Data Source

**Dataset**: Kelmarsh Wind Farm Open Dataset
**Turbine**: Turbine 2 (Senvion MM92)
**Period**: January 1, 2022 - January 1, 2023
**Provider**: Cubico Sustainable Investments Ltd
**License**: CC-BY-4.0 Open Data License
**Reference**: [Zenodo - Kelmarsh Wind Farm Data](https://zenodo.org/records/8252025)

### Dataset Description

The Kelmarsh wind farm is located in the UK and consists of six Senvion MM92 turbines. The dataset includes:

- **SCADA data**: 10-minute interval operational data
- **Status data**: Turbine status codes and events
- **Key measurements**:
  - Wind speed (m/s)
  - Wind direction (°)
  - Nacelle position (°)
  - Power output (kW)
  - Yaw bearing angle (°)
  - Vane position (°)

### Data Statistics

- **Total records**: 52,488 observations
- **Temporal resolution**: 10-minute intervals
- **Coverage**: Full year 2022
- **Wind speed range**: 0 - 22.7 m/s
- **Average wind speed**: 6.34 m/s (±2.76 m/s)
- **Average power output**: 645.36 kW (±629.89 kW)

## Installation & Setup

### Prerequisites

```bash
Python 3.7+
Jupyter Notebook or JupyterLab
```

### Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scipy astropy gdown pillow
```

### Running the Analysis

1. Clone this repository:
```bash
git clone <repository-url>
cd YAW_System_Analysis
```

2. Open the Jupyter notebook:
```bash
jupyter notebook YAW_System_Analysis.ipynb
```

3. Run all cells sequentially (the notebook will download data automatically)

**Note**: The notebook uses Google Drive for data download. Ensure you have internet connectivity.

## Methodology

### 1. Yaw Error Calculation

**Yaw error** is the misalignment between wind direction and nacelle position:

```python
yaw_error = abs(Wind direction - Nacelle position)
```

For circular data (accounting for 0°/360° wraparound):
```python
yaw_error = abs(arctan2(sin(wind_dir - nacelle_pos),
                        cos(wind_dir - nacelle_pos)))
```

### 2. Power Loss Analysis

Examined the relationship between yaw error and power output across different wind speed bins:
- Created 5 wind speed bins: 0-4.54, 4.54-9.08, 9.08-13.62, 13.62-18.16, 18.16-22.70 m/s
- Calculated correlation coefficients for each bin
- Analyzed average power output for different yaw error ranges

### 3. Stability Analysis

Assessed system stability using:
- Standard deviation of wind direction and nacelle position
- Rolling window analysis (1-hour windows)
- Pearson correlation between wind direction and nacelle position
- Paired t-test for statistical significance

### 4. Wind Vane Validation

Verified wind vane accuracy using:
- Circular correlation coefficient between wind direction and vane position
- Mean absolute error (MAE) calculation
- Scatter plot analysis for systematic errors

### 5. Dynamic Response Analysis

Evaluated yaw system responsiveness:
- Calculated yaw rate (degrees/second) from nacelle position changes
- Analyzed correlation between wind speed and yaw rate
- Examined yaw rate distribution across wind speed bins

## Key Findings

### 1. Overall YAW System Performance: GOOD ✓

- **Correlation**: 0.8696 between wind direction and nacelle position (strong positive)
- **Statistical significance**: p-value = 0.9557 (no significant difference between mean wind direction and nacelle position)
- **Standard deviation**: Nearly identical for both metrics (89.30° vs 89.31°)

**Interpretation**: The yaw system tracks wind direction accurately with ~75.6% of nacelle position variance explained by wind direction changes.

### 2. Yaw Error vs Power Output: NEGATIVE CORRELATION

| Wind Speed Bin | Correlation | Interpretation |
|----------------|-------------|----------------|
| 0-4.54 m/s     | -0.172      | Moderate negative |
| 4.54-9.08 m/s  | -0.141      | Moderate negative |
| 9.08-13.62 m/s | -0.056      | Weak negative (needs investigation) |
| 13.62-18.16 m/s| -0.216      | Strong negative |
| 18.16-22.70 m/s| -0.125      | Moderate negative |

**Key Insight**: Strongest impact at high wind speeds (13.62-18.16 m/s) where yaw alignment is most critical for power generation.

### 3. Yaw Error by Wind Speed: PERFORMANCE VARIES

| Wind Speed Range | Average Yaw Error | Performance Rating |
|------------------|-------------------|-------------------|
| 0-5 m/s          | 15.46°           | Poor              |
| 5-10 m/s         | 5.19°            | Good              |
| 10-15 m/s        | 4.00°            | Excellent         |
| 15-20 m/s        | 4.22°            | Excellent         |
| 20+ m/s          | 4.93°            | Good              |

**Critical Finding**: Yaw error is 3-4x higher at low wind speeds, likely due to:
- More variable wind directions
- Less aggressive control algorithms at low power output
- Lower priority given to alignment when energy yield is minimal

### 4. Power Loss Due to Yaw Error

Average power output (kW) by yaw error range for medium wind speeds (4.54-9.08 m/s):

| Yaw Error Range | Average Power | Power Loss |
|-----------------|---------------|------------|
| 0-5°            | 732 kW        | Baseline   |
| 5-10°           | 614 kW        | -16%       |
| 10-15°          | 338 kW        | -54%       |
| 15-20°          | 254 kW        | -65%       |
| 20+°            | 191 kW        | -74%       |

**Economic Impact**: Significant power losses occur when yaw error exceeds 10°, especially in the prime operating range (5-10 m/s winds).

### 5. Wind Vane System: CRITICAL ISSUE ⚠

- **Circular correlation**: 0.0445 (extremely weak)
- **Mean absolute error**: 102.34° (unacceptable)
- **Visual analysis**: Shows systematic patterns suggesting sensor malfunction or miscalibration

**Conclusion**: The wind vane system is NOT functioning correctly. However, the turbine appears to be using alternative wind direction measurements (possibly from nacelle-mounted anemometer or SCADA data) since yaw performance is good overall.

### 6. Yaw Rate Analysis

- **Correlation with wind speed**: -0.0659 (very weak negative)
- **Pattern**: Higher yaw rates at lower wind speeds due to more variable wind directions
- **Maximum yaw rate**: ~0.4°/second (mechanical/control system limit)

**Interpretation**: The system shows appropriate behavior with more frequent adjustments during variable wind conditions and conservative movements at high wind speeds.

## Code Structure

### Notebook Organization

1. **Introduction & Setup** (Cells 0-2)
   - Background on YAW systems
   - Data source description
   - Library imports and data download

2. **Data Loading & Preprocessing** (Cell 3)
   - Load SCADA and status data
   - Feature selection
   - Data cleaning

3. **Analysis 1: Yaw Error Calculation** (Cells 4-7)
   - Calculate yaw error
   - Basic statistical summary

4. **Analysis 2: Yaw Error vs Power** (Cells 8-17)
   - Wind speed binning
   - Correlation analysis
   - Visualization of relationships
   - Power loss quantification

5. **Analysis 3: Stability Analysis** (Cells 18-26)
   - Standard deviation analysis
   - Rolling window calculations
   - Statistical testing (t-test)

6. **Analysis 4: Wind Vane Validation** (Cells 27-29)
   - Circular correlation
   - Angular difference calculation
   - Diagnostic visualization

7. **Analysis 5: Dynamic Response** (Cells 30-36)
   - Wind speed impact on yaw error
   - Yaw rate calculation
   - Response time analysis

### Key Functions

- `plot_yaw_error_vs_power(wind_speed_bin)`: Generates scatter plots with trend lines for specific wind speed ranges

## Results & Visualizations

The analysis produces several key visualizations:

1. **Yaw Error vs Power Output Scatter Plots**: 5 plots showing negative correlation across wind speed bins
2. **Wind Direction vs Vane Position**: Reveals systematic issues with vane sensor
3. **Yaw Error Distribution Box Plots**: Shows error distribution across wind speeds
4. **Yaw Rate vs Wind Speed Scatter**: Demonstrates system responsiveness

## Recommendations

### Immediate Actions

1. **Wind Vane System Investigation** (Priority: HIGH)
   - Perform physical inspection of wind vane sensor
   - Check calibration and mounting alignment
   - Review data acquisition system for sensor reading errors
   - Verify cable connections and signal integrity

2. **Low Wind Speed Optimization** (Priority: MEDIUM)
   - Review yaw control algorithm parameters for wind speeds < 5 m/s
   - Consider implementing more aggressive yaw control when yaw error > 10°
   - Evaluate cost-benefit of increased yaw activity vs component wear

3. **High Wind Speed Performance** (Priority: HIGH)
   - Investigate the weak correlation in 9.08-13.62 m/s bin
   - Analyze cases where yaw error > 15° at high wind speeds
   - Review emergency shutdown procedures and their triggers

### Medium-Term Improvements

1. **Implement Real-time Monitoring**
   - Set up alerts for yaw error > 10° at wind speeds > 5 m/s
   - Monitor yaw system component health (bearing temperature, motor current)
   - Track cumulative yaw activity for maintenance scheduling

2. **Control Algorithm Optimization**
   - Tune yaw deadband and activation thresholds
   - Implement adaptive control based on wind conditions
   - Consider predictive yawing using wind forecasts

3. **Data Quality Enhancement**
   - Investigate negative power values (possible grid consumption during startup)
   - Implement data validation checks in SCADA system
   - Add redundant sensors for critical measurements

## Future Work

### 1. Machine Learning for Anomaly Detection

**Objective**: Develop ML models to identify abnormal yaw system behavior

**Approaches**:
- **Autoencoders**: Learn normal operating patterns and flag deviations
- **Isolation Forests**: Identify outliers in multi-dimensional feature space
- **LSTM Networks**: Detect temporal anomalies in time-series data

**Features to consider**:
- Yaw error patterns over time
- Yaw rate frequency and magnitude
- Power output relative to wind conditions
- Correlation changes between sensors

### 2. Predictive Maintenance

**Objective**: Forecast maintenance needs before failures occur

**Methodology**:
- Survival analysis for component lifetime prediction
- Degradation modeling using historical maintenance records
- Integration of weather forecasts for proactive planning

**Data requirements**:
- Component age and replacement history
- Maintenance logs and failure reports
- Environmental factors (temperature, humidity, icing)

### 3. Advanced Data Analysis

**Time Series Analysis**:
- Seasonal decomposition to identify patterns
- Fourier analysis for periodic behavior
- Change point detection for sudden performance shifts

**Clustering Analysis**:
- K-means clustering of operational modes
- DBSCAN for identifying unusual operating conditions
- Hierarchical clustering for turbine comparison

**Wind Farm Level Analysis**:
- Wake effect impact on yaw system performance
- Comparative analysis across all 6 turbines
- Coordination strategies for optimal farm performance

### 4. Economic Analysis

**Cost-Benefit Studies**:
- Quantify energy losses due to yaw misalignment
- Calculate ROI for control system upgrades
- Optimize maintenance schedules based on economic impact

**Revenue Optimization**:
- Model revenue impact of improved yaw control
- Evaluate dynamic pricing strategies
- Assess value of improved forecasting

## References

1. **Kelmarsh Wind Farm Dataset**
   Plumley, C., et al. (2023). Kelmarsh Wind Farm Data. Zenodo.
   https://zenodo.org/records/8252025

2. **Circular Statistics**
   Astropy Documentation: Circular Correlation Coefficient
   https://docs.astropy.org/en/stable/stats/circ.html

3. **Wind Turbine Technology**
   Burton, T., et al. (2011). Wind Energy Handbook, 2nd Edition. Wiley.

4. **Yaw System Control**
   Kragh, K. A., & Hansen, M. H. (2014). Load alleviation of wind turbines by yaw misalignment. Wind Energy, 17(7), 971-982.

---

## License

This analysis is provided for educational and research purposes. The underlying data is licensed under CC-BY-4.0 by Cubico Sustainable Investments Ltd.

## Contributing

Contributions, issues, and feature requests are welcome. Please feel free to check the issues page or submit pull requests.

## Contact

For questions or collaboration opportunities, please open an issue in this repository.

---

**Last Updated**: 2025-11-08
**Analysis Period**: 2022-01-01 to 2023-01-01
**Turbine**: Kelmarsh Turbine 2 (Senvion MM92)
