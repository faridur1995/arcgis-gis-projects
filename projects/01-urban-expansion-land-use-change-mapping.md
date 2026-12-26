# Urban Expansion & Land Use Change Mapping

![Urban Expansion & Land Use Change Mapping](../images/01-urban-expansion-land-use-change-mapping-1.jpg)

Illustrative portfolio demonstration: maps and video are illustrative visualizations, not a completed analysis with specific results, and not real ArcGIS Pro screen recordings.

## 1. Project Introduction

This project demonstrates how ArcGIS and remote sensing map urban expansion and land use and land cover change over time. By comparing satellite imagery from different years, it shows how built-up areas grow and how agricultural land, vegetation, and water bodies change. It turns satellite observations into clear evidence for urban and regional planning.

## 2. Project Objectives

The objectives are to classify land use and land cover from multi-year satellite imagery, detect and map change between years, measure the growth of built-up areas, identify land cover types being converted, and produce maps and summaries that support planning decisions. It also demonstrates a repeatable ArcGIS Pro workflow for different study areas and periods.

## 3. Problem Statement

Many cities grow rapidly without a clear record of where growth is happening or what land is being lost. Without mapped evidence, it is difficult to plan roads, services, housing, and green space, or to protect farmland and natural land. This project addresses that gap with satellite imagery and GIS analysis, producing an objective visual record of change.

## 4. Importance of the Project

Land use change mapping is important because land is limited, and every planning decision depends on knowing how land is used and how that use changes. The maps help planners and researchers see growth patterns, identify pressure on agricultural and natural land, and plan infrastructure before problems become severe. It also provides a baseline for future monitoring.

## 5. Key Benefits and Practical Applications

The benefits are a clear visual record of urban growth, a repeatable method for monitoring change, and evidence to support land use policy, infrastructure planning, and environmental protection. Applications include land use plans, identifying development areas, protecting agricultural land, monitoring green space loss, and research on urbanisation.

## 6. Required Data Sources

The project uses Landsat and Sentinel-2 satellite imagery for different years, selected from comparable seasons where possible. Supporting data include administrative boundaries, road networks from OpenStreetMap, and reference data for training and checking, such as high-resolution imagery and field knowledge. An SRTM DEM can support terrain interpretation.

## 7. Software and Tools Used

The work is carried out in ArcGIS Pro, using its imagery and classification tools, Spatial Analyst, and mapping and layout tools. ArcGIS Online can share final maps as web maps and story maps. ModelBuilder and ArcPy can support a repeatable workflow for classification, change detection, and map production, while ArcGIS Pro charts summarise area by class and year.

## 8. Detailed Working Process

The process begins by defining the study area and selecting satellite images for each target year. Images are checked for cloud cover and aligned to a common extent. They are then classified into land use and land cover classes, compared to detect change, and checked against reference imagery. Final maps, charts, and a technical summary are then prepared.

## 9. Step-by-Step GIS Methodology

First, define the study boundary and acquire and clip satellite imagery. Second, collect training samples for each class, such as built-up area, vegetation, agriculture, water, and bare land. Third, run supervised classification in ArcGIS Pro. Fourth, clean and check the classified maps. Fifth, carry out change detection between years. Sixth, calculate area summaries for each class. Finally, design professional map layouts with legend, scale, and north arrow.

## 10. Spatial Analysis Techniques

The main techniques are supervised image classification, NDVI analysis for vegetation, change detection between classified maps, and area calculation by class. Raster reclassification and overlay prepare clean outputs, and spatial comparison identifies where conversion has occurred, for example from agriculture to built-up land. Together they show how much change occurred, and where.

## 11. Final Outputs and Results

Final outputs are a classified land use and land cover map for each year, a land use change map showing areas of conversion, summary charts and tables of area by class, and a professional map layout ready for reports and presentations. Together they show the pattern of urban expansion in map form. No specific city result is claimed unless that analysis has been completed separately.

## 12. Real-World Applications

This method is used in urban planning, land management, environmental monitoring, and research. It supports master plans, assessment of sprawl, protection of farmland and wetlands, transport planning, and monitoring development against policy. It is also used in research on urban growth and sustainable cities.

## 13. Conclusion

Urban expansion and land use change mapping shows how satellite imagery and ArcGIS turn complex change into clear, usable maps. The workflow is systematic, repeatable, and grounded in standard remote sensing and GIS practice. It gives planners spatial evidence to guide growth, protect valuable land, and plan cities that are more organised, liveable, and sustainable.

Project Prepared and Presented by Faridur Rahman

## Visuals

![Urban Expansion & Land Use Change Mapping, visual 2](../images/01-urban-expansion-land-use-change-mapping-2.jpg)

![Urban Expansion & Land Use Change Mapping, visual 3](../images/01-urban-expansion-land-use-change-mapping-3.jpg)

![Urban Expansion & Land Use Change Mapping, visual 4](../images/01-urban-expansion-land-use-change-mapping-4.jpg)

![Urban Expansion & Land Use Change Mapping, visual 5](../images/01-urban-expansion-land-use-change-mapping-5.jpg)

---

Project page: [Urban Expansion & Land Use Change Mapping](https://sites.google.com/view/faridur-rahman-gis/gis-projects/urban-expansion-land-use-change-mapping)

[Back to all projects](../README.md)

Prepared by Faridur Rahman
