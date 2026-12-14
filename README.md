# U.S. Gun Violence Analysis (2014–2023)

## Project Overview

This project analyzes approximately 390,000 documented gun violence incidents across the United States from 2014 to 2023. The objective is to identify temporal trends, examine incident severity, and explore statistical relationships using exploratory data analysis, statistical inference, and data visualization.

## Key Findings

- Documented gun violence incidents increased substantially in 2020 and peaked in 2021 before declining through 2023.
- The average number of victims per incident remained relatively consistent throughout the study period.
- Higher incident counts were observed during the summer months and on weekends.
- A permutation test identified a statistically significant difference in average injuries between incidents classified as school-related and other incidents (p = 0.002).

## Methods and Techniques

- Exploratory data analysis (EDA)
- Missing data identification and cleaning
- Geographic data integration and spatial joins
- Data transformation and string manipulation
- Group-wise summary statistics
- Temporal and seasonal trend analysis
- Monte Carlo permutation testing with 5,000 simulations
- Statistical data visualization

## Technologies Used

- R
- Quarto
- tidyverse
- ggplot2
- dplyr
- stringr
- lubridate
- sf
- tigris
- naniar
- flextable

## Data Source

The dataset was obtained from the [Gun Violence Archive](https://www.gunviolencearchive.org/) and contains documented incidents between January 1, 2014, and December 31, 2023.

Limitations include missing information, potential reporting bias, and keyword-based incident classification.

## Full Analysis Report

[View the Full Analysis Report](https://tyhafke.github.io/gun-violence-analysis/sta418-gun-violence-analysis.html.html)

## Authors

- Ty Hafke
- Liam Duncan

Completed as part of STA 418 – Statistical Computing and Graphics with R at Grand Valley State University.
