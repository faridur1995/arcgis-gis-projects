# Renewable Energy Site Suitability Analysis

![Renewable Energy Site Suitability Analysis](../images/08-renewable-energy-site-suitability-analysis-1.jpg)

Illustrative portfolio demonstration: maps and video are illustrative visualizations, not a completed analysis with specific results, and not real ArcGIS Pro screen recordings.

1. 1. Project Introduction

This project demonstrates how ArcGIS identifies suitable locations for solar and wind energy development. A good site is not chosen by a single factor. It depends on solar radiation or wind speed, slope and elevation, land use, distance from the grid and roads, and distance from settlements and protected areas.

## 2. Project Objectives

The objectives are to identify the physical and environmental factors that affect solar and wind site suitability, to prepare those factors as spatial layers, to combine them using a weighted overlay, and to produce a suitability map ranking land from least to most suitable. A further objective is to document the criteria and weights clearly.

## 3. Problem Statement

A location may have strong solar radiation, yet be too steep, too far from the grid, or located on land that should not be developed. A windy location may be close to a settlement or a protected area. Without a spatial method that considers many factors together, site selection can overlook constraints. This project brings those factors into one GIS model.

## 4. Importance of the Project

Site suitability analysis reduces risk and saves time in the early stages of energy planning. It helps planners focus detailed field work on the most promising areas, rather than on land that is unsuitable for physical, environmental, or access reasons. It also supports transparent decision-making, because the criteria and weights are documented.

## 5. Key Benefits and Practical Applications

This project provides a reusable framework for solar and wind site selection. It can support early-stage screening for solar farms and wind farms, the comparison of alternative sites, and the preparation of planning documents. A suitability map also makes the reasoning visible to communities and authorities.

## 6. Required Data Sources

The project uses generic public data types commonly available for a study area. These include a digital elevation model such as SRTM DEM for slope and elevation, Sentinel-2 imagery and land-use data, solar radiation and wind speed data from public sources, road and power grid locations, settlement locations, and protected area boundaries. Administrative boundaries define the study area.

## 7. Software and Tools Used

The primary software is ArcGIS Pro, with Spatial Analyst for raster analysis, reclassification, and weighted overlay, and 3D Analyst for terrain analysis and visualisation. ArcGIS Online is used for sharing suitability maps as web maps. ModelBuilder documents the workflow and makes it repeatable, and ArcPy automates routine geoprocessing tasks.

## 8. Detailed Working Process

The process begins with defining the study area and the type of renewable energy to be assessed. Relevant factors are then selected, based on physical, environmental, and access criteria. Each factor is prepared as a spatial layer, reclassified onto a common scale, weighted, and combined, and the result is reviewed before final map design.

## 9. Step-by-Step GIS Methodology

First, the study area boundary is prepared. Second, elevation data are used to derive slope and aspect. Third, solar radiation or wind speed data are prepared as raster layers. Fourth, land-use data are reclassified to identify suitable, restricted, or unsuitable land. Fifth, distance layers are created for roads, the grid, settlements, and protected areas. Sixth, weights are assigned and a weighted overlay is performed in Spatial Analyst.

## 10. Spatial Analysis Techniques

The project uses multi-criteria analysis as its core technique, with weighted overlay combining reclassified raster layers into a single suitability surface. Slope and aspect analysis are derived from the digital elevation model. Distance analysis measures proximity to roads, the grid, settlements, and protected areas. Reclassification places different factors on a common scale so they can be compared.

## 11. Final Outputs and Results

The final outputs include a suitability map ranking land from least to most suitable, factor maps for slope, solar or wind potential, and land use, and a criteria table documenting the factors and weights used. A map set and a web map in ArcGIS Online present the results for planners and stakeholders. The outputs support screening, not replacing detailed field assessment or environmental review.

## 12. Real-World Applications

This method applies to solar farm and wind farm screening, regional energy planning, land-use planning, and investment screening. An energy planner can use it to compare districts or to shortlist areas for further study. A developer can use it to understand constraints before commissioning detailed surveys. The workflow can be adapted for other site-selection questions.

## 13. Conclusion

This project demonstrates how ArcGIS brings many spatial factors together into one transparent decision-support map. By preparing each factor carefully and combining it through weighted overlay, it shows how suitable land can be identified in a systematic, reviewable way. Its value lies in clear criteria and documented weights.

Project Prepared and Presented by Faridur Rahman

## Visuals

![Renewable Energy Site Suitability Analysis, visual 2](../images/08-renewable-energy-site-suitability-analysis-2.jpg)

![Renewable Energy Site Suitability Analysis, visual 3](../images/08-renewable-energy-site-suitability-analysis-3.jpg)

![Renewable Energy Site Suitability Analysis, visual 4](../images/08-renewable-energy-site-suitability-analysis-4.jpg)

![Renewable Energy Site Suitability Analysis, visual 5](../images/08-renewable-energy-site-suitability-analysis-5.jpg)

---

Project page: [Renewable Energy Site Suitability Analysis](https://sites.google.com/view/faridur-rahman-gis/gis-projects/renewable-energy-site-suitability-analysis)

[Back to all projects](../README.md)

Prepared by Faridur Rahman
