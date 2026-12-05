# Comparative Statistical Analysis of Urban Air Pollution in Chennai (2024–2025)

**A data-driven study of PM2.5 and PM10 concentrations across three urban monitoring stations using R programming.**

---

## 1. Project Overview

This research project investigates the spatial and temporal variations in particulate matter concentrations across three air-quality monitoring stations in Chennai, India: **Manali, Perungudi and Royapuram**.

Using air-quality observations from January 2024 to December 2025, the study applies statistical analysis and data visualisation techniques in R to examine pollutant distributions, monthly trends and relationships between PM2.5 and PM10.

## 2. Key Achievements

| Metric | Result |
|---|---:|
| Total air-quality records | **210,531** |
| Monitoring stations | **3** |
| Study duration | **2024–2025** |
| Statistical tests applied | **2** |
| Visualisations developed | **5** |
| Spearman correlation range | **0.749–0.812** |

### Statistical Findings

- **PM2.5:** Manali recorded the highest mean concentration at 32.1 µg/m³.
- **PM10:** Perungudi recorded the highest mean concentration at 78.7 µg/m³.
- **Kruskal–Wallis Test:** Identified statistically significant differences among station-wise distributions for PM2.5 (p = 3.09 × 10⁻⁹) and PM10 (p < 2.2 × 10⁻¹⁶).
- **Spearman Correlation:** Revealed strong positive associations between PM2.5 and PM10 across all three stations.

## 3. Technologies and Methodologies

**Programming Language**
- R

**Statistical Techniques**
- Descriptive Statistics
- Monthly Aggregation
- Kruskal–Wallis Test
- Spearman Rank Correlation

**Data Analysis**
- Data Cleaning and Preprocessing
- Station-wise Statistical Comparison
- Distribution Analysis
- Correlation Analysis
- Time-series Visualisation

## 4. Data Visualisations

The project includes five visualisations developed to examine particulate matter trends and distributions.

### Monthly PM2.5 Concentration

![Monthly PM2.5 Concentration](<Monthly PM2.5 Concentration Across Chennai.png>)

### Monthly PM10 Concentration

![Monthly PM10 Concentration](<Monthly PM10 Concentration Across Chennai.png>)

### PM2.5 Distribution Across Stations

![PM2.5 Distribution](<Daily PM2.5 Distribution Across Stations.png>)

### PM10 Distribution Across Stations

![PM10 Distribution](<Daily PM10 Distribution Across Stations.png>)

### Relationship Between PM2.5 and PM10

![PM2.5 and PM10 Correlation](<Relation between pm2.5 and pm10.png>)

## 5. Research Methodology

The analysis follows these stages:

1. **Data Collection:** Obtained Chennai air-quality observations from the OpenCity data portal.
2. **Data Preparation:** Combined observations by monitoring station and timestamp and handled missing measurements.
3. **Exploratory Analysis:** Calculated descriptive statistics and monthly pollutant averages.
4. **Statistical Testing:** Applied the Kruskal–Wallis test to compare station-wise distributions.
5. **Correlation Analysis:** Used Spearman rank correlation to examine associations between PM2.5 and PM10.
6. **Visualisation:** Generated monthly trend plots, distribution boxplots and correlation plots using R.

## 6. Data Sources

- [OpenCity – Chennai Hourly Air Quality Reports](https://data.opencity.in/dataset/chennai-hourly-air-quality-reports)
- Central Pollution Control Board (CPCB)
- Tamil Nadu Pollution Control Board (TNPCB)

## 7. Research Limitations

- Data availability varied across monitoring stations, particularly Manali.
- Extreme observations and repeated PM10 readings of 1000 µg/m³ at Perungudi require further validation.
- Temporal dependence in daily observations may affect conventional statistical test interpretations.
- The study is descriptive and statistical; it does not establish causal relationships between pollution levels and emission sources.

## 8. Research Paper

The accompanying research paper, **"Comparative Statistical Analysis of Urban Air Pollution in Chennai Using PM2.5 and PM10 Measurements: A Study of 2024–2025"**, is included in this repository.

## 9. Author

**Shivansh Misra**  
B.Tech – Electronics and Communication Engineering  
SRM Institute of Science and Technology, Chennai, India

---

*This project was undertaken as an academic research study using R programming and statistical analysis.*

