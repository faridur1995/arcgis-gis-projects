# Coastal Erosion & Sea Level Rise Modeling

![Coastal Erosion & Sea Level Rise Modeling](../images/07-coastal-erosion-sea-level-rise-modeling-1.jpg)

Illustrative portfolio demonstration: maps and video are illustrative visualizations, not a completed analysis with specific results, and not real ArcGIS Pro screen recordings.

1. 1. Project Introduction

This project demonstrates how ArcGIS is used to study coastal change, map shoreline movement, and model areas that may be affected by sea level rise. It presents a repeatable workflow for detecting coastal change from satellite imagery and modelling inundation from elevation data.

## 2. Project Objectives

The objectives are to map historical shoreline positions from satellite imagery, to measure coastal change over time, to identify areas of erosion and accretion, and to model potential inundation from sea level rise. A further objective is to document the workflow so it can be repeated when new imagery or elevation data become available.

## 3. Problem Statement

The shoreline shown on an old map may no longer match the shoreline on the ground. Erosion can remove land, damage infrastructure, and threaten settlements, while sea level rise adds a longer-term risk for low-lying coastal land. Without a spatial method to track change and model exposure, planning must rely on anecdote or on a single snapshot in time.

## 4. Importance of the Project

Coastal planning requires evidence about where change is happening and where exposure is greatest. This study supports land-use planning, infrastructure design, disaster preparedness, and environmental management. It helps identify where protective measures, setbacks, or adaptation plans may be needed, and where further monitoring should be focused.

## 5. Key Benefits and Practical Applications

This project provides a framework for monitoring coastal change, identifying vulnerable low-lying areas, and communicating risk through maps. It can support coastal zone management, the siting of infrastructure, the protection of settlements and farmland, and the planning of adaptation measures. A clear vulnerability map is also easier for the public to understand than a table of measurements.

## 6. Required Data Sources

The project uses generic public data types commonly available for coastal areas. These include Sentinel-2 satellite imagery for shoreline and land-cover mapping, a digital elevation model such as SRTM DEM, historical shoreline data where available, tide and sea level information, land-use data, and administrative boundaries. Settlement and infrastructure locations show what is located in exposed areas.

## 7. Software and Tools Used

The primary software is ArcGIS Pro, with Spatial Analyst for raster analysis, elevation modelling, and inundation mapping, and 3D Analyst for terrain visualisation. ArcGIS Online is used for sharing results as web maps. Image Analyst tools support the interpretation of satellite imagery, while ModelBuilder documents the workflow and ArcPy automates routine tasks.

## 8. Detailed Working Process

The process begins with defining the coastal study area and the time periods to be compared. Satellite imagery is collected, checked for cloud cover and quality, and prepared in a consistent coordinate system. Shorelines are then extracted for each time period, elevation data are prepared, and inundation scenarios are modelled before results are presented as maps.

## 9. Step-by-Step GIS Methodology

First, the study area boundary and coastline extent are defined. Second, Sentinel-2 imagery is prepared and enhanced for coastal interpretation. Third, shorelines are digitised for each selected time period. Fourth, change detection compares shoreline positions and measures movement. Fifth, inundation modelling identifies land below selected elevation thresholds, and results are overlaid with land-use and settlement layers.

## 10. Spatial Analysis Techniques

The project uses change detection to compare shoreline positions over time, raster analysis to model elevation and inundation, and overlay analysis to combine coastal change with land use and settlement data. Buffer and proximity analysis identify infrastructure near the shoreline, and classification distinguishes water, land, and intertidal areas in satellite imagery.

## 11. Final Outputs and Results

The final outputs include shoreline maps for each time period, a coastal change map showing erosion and accretion, inundation maps for selected sea level rise scenarios, and a coastal vulnerability map. A map set and a web map in ArcGIS Online present the results for planners and the public, without presenting a single modelled scenario as a prediction of a specific future event.

## 12. Real-World Applications

This method applies to coastal zone management, land-use planning in coastal districts, infrastructure siting, disaster risk reduction, and climate adaptation planning. A planning authority can use it to identify where development should be set back from an eroding shoreline, and an environmental agency can use it to prioritise monitoring. The workflow can be adapted for estuaries, river deltas, and island coastlines.

## 13. Conclusion

This project demonstrates how ArcGIS combines satellite imagery, elevation data, and spatial analysis to make coastal change visible and understandable. By mapping shoreline movement and modelling inundation in a transparent, repeatable workflow, it provides a practical basis for coastal planning and adaptation, for any coastal study area where suitable imagery and elevation data are available.

Project Prepared and Presented by Faridur Rahman

## Visuals

![Coastal Erosion & Sea Level Rise Modeling, visual 2](../images/07-coastal-erosion-sea-level-rise-modeling-2.jpg)

![Coastal Erosion & Sea Level Rise Modeling, visual 3](../images/07-coastal-erosion-sea-level-rise-modeling-3.jpg)

![Coastal Erosion & Sea Level Rise Modeling, visual 4](../images/07-coastal-erosion-sea-level-rise-modeling-4.jpg)

![Coastal Erosion & Sea Level Rise Modeling, visual 5](../images/07-coastal-erosion-sea-level-rise-modeling-5.jpg)

---

Project page: [Coastal Erosion & Sea Level Rise Modeling](https://sites.google.com/view/faridur-rahman-gis/gis-projects/coastal-erosion-sea-level-rise-modeling)

[Back to all projects](../README.md)

Prepared by Faridur Rahman
