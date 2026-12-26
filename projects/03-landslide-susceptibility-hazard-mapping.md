# Landslide Susceptibility & Hazard Mapping

![Landslide Susceptibility & Hazard Mapping](../images/03-landslide-susceptibility-hazard-mapping-1.jpg)

Illustrative portfolio demonstration: maps and video are illustrative visualizations, not a completed analysis with specific results, and not real ArcGIS Pro screen recordings.

1. 1. Project Introduction

This project demonstrates how ArcGIS is used to map landslide susceptibility and hazard in hilly and mountainous terrain. By combining slope, elevation, geology, soil, rainfall, and land use data, it shows where slopes are most likely to fail. It turns diverse spatial data into a clear susceptibility map for planners and engineers.

## 2. Project Objectives

The objectives are to identify factors that contribute to landslides, map susceptibility across a study area, classify hazard levels, and produce maps that support land use and infrastructure decisions. It also demonstrates a repeatable ArcGIS Pro workflow for different hilly areas.

## 3. Problem Statement

Landslides threaten lives, homes, roads, and livelihoods in hilly areas, especially after heavy rainfall. Without mapped susceptibility, settlements and infrastructure may be built on unstable slopes, and risk may only become clear after a failure. This project uses GIS to show where susceptibility is highest, so risk is considered before development.

## 4. Importance of the Project

Landslide susceptibility mapping is important because it helps prevent loss of life and damage by guiding development away from the most unstable slopes. It supports safer road alignment, housing location, and zoning, and helps authorities prioritise slope stabilisation and monitoring.

## 5. Key Benefits and Practical Applications

The benefits are early identification of high-susceptibility slopes, better site selection, and stronger disaster preparedness. Applications include zoning, road planning, housing safety, slope management, and community awareness, and support geological research and emergency planning in hilly regions.

## 6. Required Data Sources

The project uses a digital elevation model, such as SRTM DEM, rainfall records, soil and geological survey data, and land use and land cover data from Landsat or Sentinel-2. Supporting data include road networks from OpenStreetMap, administrative boundaries, historical landslide records where available, and drainage data. Field knowledge can help check the interpretation.

## 7. Software and Tools Used

The work is carried out in ArcGIS Pro, using Spatial Analyst, 3D Analyst, and raster analysis tools. Slope, aspect, and curvature are derived from the DEM, and Weighted Overlay combines the contributing factors. ArcGIS Online can share susceptibility maps as web maps. ModelBuilder and ArcPy can support a repeatable workflow for factor preparation, overlay, and map production.

## 8. Detailed Working Process

The process begins by defining the study area and preparing elevation, rainfall, soil, geology, and land use data to a common extent and resolution. Each factor is classified and ranked by its contribution to slope instability. The factors are combined by weighted overlay into a susceptibility map, checked against known landslide locations, and final maps are prepared.

## 9. Step-by-Step GIS Methodology

First, prepare the DEM and derive slope, aspect, and curvature. Second, prepare rainfall, soil, geology, and land use layers. Third, reclassify each factor into susceptibility ranks. Fourth, assign weights to each factor based on its relative importance. Fifth, run Weighted Overlay in Spatial Analyst to produce a susceptibility surface. Sixth, classify the result into low, moderate, high, and very high susceptibility. Finally, design professional maps with legend, scale, and north arrow.

## 10. Spatial Analysis Techniques

The main techniques are slope and terrain analysis, raster reclassification, and Weighted Overlay. Buffer analysis assesses distance from roads, streams, and faults, while overlay combines factors into one susceptibility index. Together they show where steep slope, weak soil, and heavy rainfall create the highest risk.

## 11. Final Outputs and Results

Final outputs are a landslide susceptibility map, factor maps for slope, rainfall, soil, geology, and land use, and summary tables of area by susceptibility class. A professional map layout is prepared for reports and planning use. Together they show landslide hazard in map form. No specific location result is claimed unless that analysis has been completed separately.

## 12. Real-World Applications

This method is used in land use planning, road engineering, housing safety, and disaster risk reduction in hilly areas. It supports zoning, route selection, slope stabilisation priorities, and evacuation planning. It is also used in research on geohazards, climate and rainfall impacts, and sustainable development in hill settlements, where slope stability is a central planning concern.

## 13. Conclusion

Landslide susceptibility and hazard mapping show how ArcGIS turns terrain, rainfall, and geological data into practical risk maps. The workflow is systematic, repeatable, and grounded in standard GIS and geohazard practice. It gives planners and engineers spatial evidence to reduce landslide risk, protect communities, and plan development on slopes that is safer and more sustainable.

Project Prepared and Presented by Faridur Rahman

## Visuals

![Landslide Susceptibility & Hazard Mapping, visual 2](../images/03-landslide-susceptibility-hazard-mapping-2.jpg)

![Landslide Susceptibility & Hazard Mapping, visual 3](../images/03-landslide-susceptibility-hazard-mapping-3.jpg)

![Landslide Susceptibility & Hazard Mapping, visual 4](../images/03-landslide-susceptibility-hazard-mapping-4.jpg)

![Landslide Susceptibility & Hazard Mapping, visual 5](../images/03-landslide-susceptibility-hazard-mapping-5.jpg)

---

Project page: [Landslide Susceptibility & Hazard Mapping](https://sites.google.com/view/faridur-rahman-gis/gis-projects/landslide-susceptibility-hazard-mapping)

[Back to all projects](../README.md)

Prepared by Faridur Rahman
