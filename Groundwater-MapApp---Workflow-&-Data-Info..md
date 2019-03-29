# Groundwater MapApp - Workflow

1) Summarize quality and availability of data in national and international groundwater databases (e.g, USGS, EAWAG GAP, CGWN, UN-IGRAC, UN-GEMStat, CDC).
2) Wrangle and clean data to create a searchable PostGIS database 
3) Setup data model in the app development environment, Tethys, using python and SQL.
4) Prepare user interface for inputting desired data into model using html, css, and Tethys plugins (e.g., bootstrap).
5) Create map using Open Street javascript library and API calls.
6) Analyze trends in visualizations to identify trends in contaminant co-occurrence over time and depth. 
7) Overlay groundwater contaminant data with social data to identify trends in populations at risk across region of concern. 

# Data Source 
  - [Water Quality Portal (WQP)](https://www.waterqualitydata.us/portal/)
    - The WQP is a publicly available water quality database sponsored by the United States Geological Survey (USGS), the Environmental Protection Agency (EPA) and the National Water Quality Monitoring Council (NWQMC). The data is source from the USGS National Water Information System (NWIS), the EPA STOrage and RETrieval (STORET) Data Warehouse, and the USDA ARS Sustaining The Earth’s Watersheds - Agricultural Research Database System (STEWARDS) .
    - We downloaded site data as a .csv file using the following query: 
        - *State* = California
        - *Site Type* = Aggregate groundwater use, Subsurface, Well
        - *Characteristics* = Arsenic, Fluoride, Chromium, Nitrate, Selenium, Manganese, Uranium, Iron, pH, Total Dissolved Solids, Dissolved Oxygen, Specific Coductance, Oxidation Reduction Potential

 # Data Quality and Characteristics 
    - Total # of monitoring locations (i.e., wells) in CA :  _____
        -  Wells with sampling depth info. : _____  [x %]
        -  Wells with well depth info. : 100 % ??

    - Time-Related Characteristics 
        - Dataset time frame : 1916-2018 (102 years)
        - Frequency of data collection: (# of data entries/year)
        - Years with logged (non-null) data for majority of wells : _____
        
    - Geospatial Coverage 
        - # Counties with reported groundwater data: ____ [% of total counties]
        

![The spatial extent of As and NO<sub>3</sub><sup>-</sup> throughout the Central Valley aquifer system throughout the recent CA drought (2011-2017).][GPwork]

[GPwork]:https://www.hydroshare.org/resource/8c245acb6eaa4a319552f0be3106af95/data/contents/CA_drought_CentralValleyAq_As_NO3.png