# Football Analytics – Case Studies

A collection of football analytics projects exploring tactical structures, passing behaviour, spatial distribution and physical performance through event and tracking data.

The objective is to combine football understanding with quantitative analysis and data visualization to support performance analysis and scouting.

## 1. Bayer Leverkusen – Passing Networks & Midfield Analysis

**Match:** Bayer Leverkusen 5–0 Werder Bremen  
**Date:** 14 April 2024  
**Data source:** StatsBomb Open Data

An analysis of Bayer Leverkusen's first-half passing structure during their Bundesliga title-clinching match.

### Passing Network

![Leverkusen Passing Network](ModernEnganche_Leverkusen_Final.png)

### Xhaka vs Andrich

![Xhaka vs Andrich](ModernEnganche_Xhaka_vs_Andrich.png)

**Key findings:**

- Granit Xhaka was more involved in midfield circulation.
- Robert Andrich recorded slightly greater positive passing progression.
- Passing networks illustrate collective connectivity and individual involvement in possession.

[View Jupyter Notebook](leverkusen_2024.ipynb)

---

## 2. Toni Kroos – EURO 2024

**Competition:** UEFA EURO 2024  
**Sample:** Germany's five matches  
**Data source:** StatsBomb Open Data

An individual analysis of Toni Kroos' progressive passing, spatial distribution and connections with teammates.

### Progressive Passing Map

![Progressive Passing](ModernEnganche_Kroos_Euro2024_v2.png)

### Progressive Passes by Origin Zone

![Origin Zones](ModernEnganche_Kroos_3Zones_v2.png)

### Passing Connections in the Final Third

![Passing Connections](ModernEnganche_Kroos_4Connections.png)

### Final-Third Entries and Progressive Passes

![Passing Comparison](ModernEnganche_Kroos_Comparison_v2.png)

**Key findings:**

- 129 completed progressive passes.
- 85.3% originated before the final third.
- Florian Wirtz and Jamal Musiala were the leading progressive passing recipients among the four players compared.
- Joshua Kimmich and Maximilian Mittelstädt provided wide passing outlets.

[View Jupyter Notebook](toni_kroos.ipynb)

---

## 3. Bayern München – Physical Performance Analysis

**Match:** Bayern München vs 1. FC Köln  
**Date:** 27 May 2023  
**Data source:** IDSSE / DFL Sportec Open Data

A tracking-data analysis exploring individual physical demands and differences between player profiles.

### Match Workload

![Physical Performance Dashboard](ModernEnganche_Bayern_Koln_J03WMX_Physical_Dashboard.png)

### Winger Comparison

![Winger Comparison](ModernEnganche_Bayern_Koln_J03WMX_Winger_Comparison.png)

**Key findings:**

- Joshua Kimmich covered the greatest total distance (12.48 km) among the selected players.
- Leroy Sané recorded 1,353.2 metres of high-speed running.
- Sané also recorded 627.8 metres of sprinting distance and a maximum speed of 36.30 km/h.
- Physical demands differ across players, playing time and tactical responsibilities.

[View Jupyter Notebook](bayern_tracking.ipynb)

---

## Technical Skills & Methodology

- Python and Jupyter Notebook
- Data processing and transformation
- Exploratory data analysis
- Football event data analysis
- Tracking data analysis
- Passing network visualization
- Spatial and positional analysis
- Descriptive statistics
- Physical performance profiling
- Football-specific data visualization

## Practical Applications

- Tactical and performance analysis
- Data-informed scouting
- Individual player profiling
- Understanding positional demands
- Supporting video analysis and coaching decisions

## Data Sources & Limitations

- [StatsBomb Open Data](https://github.com/statsbomb/open-data)
- IDSSE / DFL Sportec Open Data

Progressive passing thresholds are expressed in StatsBomb coordinate units rather than physical metres.

Passing networks represent average pass origins and selected passing connections, not continuous player positioning.

Physical performance metrics describe observed match demands rather than physiological fitness. High-speed running includes sprinting in the Bayern München analysis.

The analyses are descriptive and should be interpreted alongside tactical context and video observation.

Data ownership remains with the respective providers. Access and reuse are subject to their applicable terms.

## Author

**Serban Chirica**

Football Scouting | Football Analytics | Performance Analysis

[X – @ModernEnganche](https://x.com/ModernEnganche)
