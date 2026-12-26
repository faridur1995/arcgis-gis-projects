# Healthcare & Public Service Accessibility Analysis

![Healthcare & Public Service Accessibility Analysis](../images/09-healthcare-public-service-accessibility-analysis-1.jpg)

Illustrative portfolio demonstration: maps and video are illustrative visualizations, not a completed analysis with specific results, and not real ArcGIS Pro screen recordings.

1. 1. Project Introduction

This project demonstrates how ArcGIS analyses access to healthcare and other public services, and identifies where people are well served and where service gaps exist. Access is not only about distance on a map. It depends on the road network, travel time, facility locations, and where people live.

## 2. Project Objectives

The objectives are to map the location of healthcare and public service facilities, to build a road network model for travel-time analysis, to define service areas around facilities, and to assess which settlements fall inside and outside those service areas. A further objective is to test where a new facility would improve access most.

## 3. Problem Statement

A hospital may exist, yet be difficult to reach for people who live beyond a reasonable travel time, or who depend on a road that is slow or indirect. A school may be well located for one neighbourhood, yet out of reach for another. Without network-based analysis, planning must rely on straight-line distance, which can overstate access and hide real gaps. This project measures access along the road network instead.

## 4. Importance of the Project

Access to healthcare and public services affects health, education, and daily life. A clear accessibility analysis supports fairer planning, because it shows where investment is most needed, rather than where it is most visible. It helps authorities prioritise new facilities, improve transport links, and plan outreach services.

## 5. Key Benefits and Practical Applications

This project provides a practical framework for service planning and gap analysis. It can support the siting of hospitals, clinics, schools, and community facilities, the planning of ambulance and emergency coverage, and the assessment of school catchment areas. A service area map also makes access visible to communities and decision-makers.

## 6. Required Data Sources

The project uses generic public data types commonly available for a study area. These include an OpenStreetMap road network, facility locations for hospitals, clinics, and schools, administrative boundaries, land-use data, and population and census data. Settlement locations show where people live, and no personal health data are required.

## 7. Software and Tools Used

The primary software is ArcGIS Pro, with the Network Analyst extension for service area, closest facility, and location-allocation analysis. ArcGIS Online is used for sharing results as web maps and presenting service areas in an accessible format. ModelBuilder documents the workflow, and ArcPy automates routine geoprocessing tasks.

## 8. Detailed Working Process

The process begins with defining the study area and the public services to be assessed. Facility locations are collected, checked, and cleaned, with duplicate or misplaced points corrected. Road data are prepared and a network dataset is built, with travel time as the cost attribute. Service areas are then generated, overlaid with settlement data, and candidate sites are tested.

## 9. Step-by-Step GIS Methodology

First, the study area, facility locations, and settlement data are prepared in a consistent coordinate system. Second, the road network is cleaned and checked for connectivity. Third, a network dataset is created, with road class used to assign travel speed. Fourth, service areas are generated around hospitals, clinics, and schools using Network Analyst. Fifth, service areas are overlaid with settlement layers to identify covered and uncovered areas, and candidate sites are tested.

## 10. Spatial Analysis Techniques

The project uses network analysis as its core technique, including service area, closest facility, and location-allocation analysis. These measure travel time along the road network rather than straight-line distance, giving a more realistic measure of access. Overlay analysis combines service areas with population and settlement data. Classification and symbology present travel-time bands and coverage classes clearly, so gaps are easy to see.

## 11. Final Outputs and Results

The final outputs include a facility location map, service area maps for hospitals, clinics, and schools, a coverage and gap map, and candidate sites for a new facility. A map set and a web map in ArcGIS Online present the results for planners and the public.

## 12. Real-World Applications

This method applies to health service planning, school planning, emergency service coverage, and the location of community facilities. A health authority can use it to identify where a new clinic would reduce travel time most. An education planner can use it to review school catchments, and an emergency planner can use it to check ambulance coverage.

## 13. Conclusion

This project demonstrates how ArcGIS turns facility locations and road data into a clear picture of who can reach a service and who cannot. By using Network Analyst to measure travel time and testing new facility locations, it provides a transparent basis for service planning, for any study area where facility, road, and population data are available.

Project Prepared and Presented by Faridur Rahman

## Visuals

![Healthcare & Public Service Accessibility Analysis, visual 2](../images/09-healthcare-public-service-accessibility-analysis-2.jpg)

![Healthcare & Public Service Accessibility Analysis, visual 3](../images/09-healthcare-public-service-accessibility-analysis-3.jpg)

![Healthcare & Public Service Accessibility Analysis, visual 4](../images/09-healthcare-public-service-accessibility-analysis-4.jpg)

![Healthcare & Public Service Accessibility Analysis, visual 5](../images/09-healthcare-public-service-accessibility-analysis-5.jpg)

---

Project page: [Healthcare & Public Service Accessibility Analysis](https://sites.google.com/view/faridur-rahman-gis/gis-projects/healthcare-public-service-accessibility-analysis)

[Back to all projects](../README.md)

Prepared by Faridur Rahman
