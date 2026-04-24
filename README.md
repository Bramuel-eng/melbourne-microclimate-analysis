# Melbourne Microclimate Sensor Data Analysis

**Student:** Bramuel Bukhuni  
**Course:** SIT720 Machine Learning - Week 1 & 2  
**Institution:** Deakin University

## Project Overview

Data wrangling and exploratory analysis of Melbourne IoT microclimate sensor network data. The dataset contains environmental measurements from multiple sensor locations across Melbourne.

## Dataset

- **Source:** Melbourne IoT microclimate sensors
- **Samples:** 591,803 readings
- **Features:** 16 environmental variables
- **Locations:** SkyFarm/MCEC, Birrarung Marr Park, Royal Park, and others
- **Measurements:** Temperature, humidity, PM2.5, PM10, noise, wind speed, solar radiation

## Tasks Completed

### 1. Missing Value Analysis and Imputation
- Identified missing values across all features
- Applied statistical tests for data distribution (skewness)
- Used mean imputation for normally distributed data
- Used median imputation for skewed distributions

### 2. PM2.5 and PM10 Analysis
- Distribution analysis with histograms and density plots
- Statistical correlation analysis between PM2.5 and PM10
- Findings: Weak correlation between particulate matter measurements

### 3. Feature Engineering
- Split combined LatLong column into separate Latitude and Longitude features
- Improved data structure for geospatial analysis

### 4. Data Normalization
- Applied Min-Max scaling to numerical features
- Normalized values to 0-1 range for ML model compatibility

### 5. Noise Analysis
- Analyzed noise levels across different sensor locations
- Identified the noisiest sensor location
- Compared noise patterns between urban and park locations

### 6. Time Series Analysis
- Analyzed wind speed patterns throughout 2025
- Identified the windiest month
- Temporal trend visualization

## Key Findings

- Missing value patterns vary by sensor location
- PM2.5 and PM10 show weak correlation (not directly proportional)
- Urban sensors show higher noise levels than park locations
- Distinct seasonal wind patterns observed

## Technologies Used

- Python 3.8+
- pandas (data manipulation)
- NumPy (numerical operations)
- matplotlib, seaborn (visualization)
- scikit-learn (preprocessing, scaling)

## Skills Demonstrated

- Data cleaning and preprocessing
- Missing value imputation strategies
- Feature engineering
- Statistical analysis
- Time series analysis
- Data visualization
- Environmental data analysis

## Files

- `Microclimate_Data_Wranglin.ipynb` - Main analysis notebook
- `README.md` - This file

*Note: CSV dataset excluded from repository due to size (100MB+)*
