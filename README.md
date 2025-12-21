# wildfire-analysis-us
Analysis of nearly 2 million wildfire incidents in the U.S. (1992-2015), exploring causes, seasonal patterns, and regional variations. The project combines spatial, temporal, demographic, and environmental data to identify key drivers of wildfires, assess drought impact, and build data visualization tools.

## Objectives

The overall goal of this project is to generate data-driven insights to support
decision-making related to wildfire risk, prevention, and impact assessment.

- Identify temporal and seasonal patterns in wildfire occurrence.
- Analyze how wildfire frequency and severity have changed over time.
- Identify geographic patterns and regional characteristics across U.S. states and regions.
- Distinguish between human-caused and natural wildfire ignitions.
- Examine relationships between wildfire activity and population distribution and growth.
- Assess the relationship between drought conditions and wildfire occurrence.

## Data

This project integrates multiple publicly available datasets to analyze wildfire activity
in the United States from temporal, spatial, demographic, and environmental perspectives.
Raw data files are stored in the `data/` directory; large source files must be downloaded separately.

### Wildfire Data

The primary dataset contains nearly 2 million wildfire incidents from 1992 to 2015,
including spatial information, discovery dates, fire causes, and other incident-level attributes.

- Publicly available via Kaggle: [U.S. Wildfires Dataset](https://www.kaggle.com/datasets/rtatman/188-million-us-wildfires)
- Original source: Short, K. C. (2017). *Spatial wildfire occurrence data for the United States, 1992–2015*, 4th Edition, U.S. Forest Service Research Data Archive.

### Population Data

Population estimates are included to explore socio-demographic factors affecting wildfire activity:

- U.S. data (1970–2020) from [StatsAmerica](https://www.statsamerica.org/downloads/default.aspx)
- Puerto Rico (1950–2016) from [United Nations, 2015 Revision](https://web.archive.org/web/20161219154750/https://esa.un.org/unpd/wpp/Download/Standard/Population/)

### Drought Data

Environmental conditions are represented using drought information from the U.S. Drought Monitor:

- Weekly drought assessments across the U.S., starting in 2000
- Produced collaboratively by USDA, NOAA, and the National Drought Mitigation Center
- More info: [U.S. Drought Monitor](https://droughtmonitor.unl.edu/)

### Accessibility and Licensing

All datasets are freely accessible to the public.  
Wildfire, population, and drought data originate from government agencies or public domain resources.  
This repository does not claim ownership of the underlying data.

## Project Structure

wildfire-analysis-us/
├── Data/          # Raw population and drought dataset
├── Notebooks/     # Jupyter notebooks for data preparation and data visualization
├── Report         # Figures of Power BI Dashboard and written report of project
└── README.md

## Methodology

The analysis followed a structured, end-to-end workflow to generate actionable insights from wildfire, population, and drought data.

1. **Objective Definition**  
   The problem was defined and analytical goals relevant for decision-making were established.

2. **Data Collection and Extraction**  
   Datasets were collected in CSV format from publicly available sources (wildfire, population, drought).

3. **Data Cleaning**  
   Missing values were handled, duplicates removed, and formats standardized.

4. **Exploratory Data Analysis (EDA)**  
   Initial analyses and visualizations were performed to identify patterns, trends, and anomalies.

5. **Feature Engineering and Data Preparation**  
   Data were transformed, normalized, and new variables derived. Supplementary datasets were integrated.

6. **Statistical Analysis and Modeling**  
   Larger-scale analyses were conducted to examine temporal, spatial, and socio-environmental relationships.

7. **Visualization and Dashboarding**  
   Results were incorporated into a Power BI dashboard for interactive exploration and stakeholder presentation.  
   *(The Power BI file is maintained externally and not included in this repository.)*

8. **Interpretation and Communication**  
   Findings were summarized and communicated to decision-makers, including presentations to relevant committees.

## Tools & Libraries

- Python: pandas, numpy, matplotlib, seaborn
- Power BI: interactive dashboards
- Git & GitHub: version control and project management

## Key Findings

- **Temporal and Seasonal Patterns:** Wildfire occurrence shows clear seasonal patterns. Debris burning dominates in spring and autumn, while lightning-triggered fires peak in summer, with a noticeable spike around the 4th of July. Severe wildfire events tend to occur approximately every two to three years.
- **Frequency and Severity Trends:** Overall wildfire frequency has slightly increased over time, whereas fire severity has risen significantly, indicating that larger or more destructive fires have become more common.
- **Geographic Patterns:** California and Alaska are the most affected states. Alaska contributes especially to large burned areas, while California experiences frequent but comparatively smaller fires.
- **Causes of Wildfires:** Most fires are human-caused, with main drivers being arson and uncontrolled debris or vegetation burning. The most destructive fires are often triggered by natural causes such as lightning.
- **Population Relationships:** Population density shows generally weak correlations with wildfire activity. Lightning is the primary cause in rural areas, whereas human activity dominates in urban regions. Fires in cities tend to be easier to contain.
- **Drought Relationships:** Spearman rank correlations across eight climate zones reveal that certain zones exhibit specific wildfire behavior patterns in relation to drought conditions.


## Setup

Python 3.10+

## Project Status

This project represents a completed exploratory and analytical workflow.
Further extensions may include additional climate variables or predictive modeling.

## Author

Matthias Kroll, Leonie Gehrmann, Maren Handwerk

## Licenses

### Code

This project’s source code is licensed under the MIT License.
See the LICENSE file for details.

### Data

The datasets used in this project originate from publicly available U.S. government sources.
Data usage is subject to the original licenses and terms of the respective providers.
This repository does not claim ownership of the underlying data.
