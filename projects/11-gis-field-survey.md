# GIS Field Survey

An offline map data collection app that records GPS points, photos and field notes, and exports everything to GeoJSON.

**Status: Prototype**

## Problem it solves

Field workers who survey land, infrastructure or the environment often work where there is no internet, and paper notes get lost or need retyping later. Photos become separated from the places they show, and results are hard to share in a standard format. GIS Field Survey lets one person collect accurate, organised map data offline and export it cleanly for maps and reports.

## Target users

Surveyors, researchers, engineers and field teams who collect location data, and students learning GIS and fieldwork.

## Key features

- Offline maps that work without an internet connection
- GPS point, line and area capture with accuracy shown for each record
- Photos linked to the exact point where they were taken
- Custom survey forms for each project
- GPS position, time and accuracy stored with every record
- Offline storage with sync when the connection returns
- Export to GeoJSON, CSV and KML formats
- Search, filter and edit of collected records

## Main screens

- Map: the survey area with points, lines and recorded features
- Add point: capture a location by map tap or GPS, with form and photos
- Projects: list of survey projects and their forms
- Records: all collected points with search and filters
- Point detail: full form answers, photos and GPS details
- Export: choose a format and share the data file
- Settings: offline maps, units and team sharing

## Tech stack

Frontend: Flutter for Android and iOS. Backend: Firebase Authentication and Cloud Functions. Database: local SQLite for offline use, with Cloud Firestore for sync. Hosting: Firebase Hosting. AI/APIs: MapLibre and Leaflet-compatible maps, GeoJSON format, device GPS.

## How it works

1. Create a project and design the survey form for it.
2. Download the offline map of the survey area before leaving.
3. In the field, add points by tapping the map or using GPS.
4. Fill in the form and attach photos for each point, all offline.
5. Review and edit the records at the end of the day.
6. Export the results as GeoJSON and share them with the team.

## Data model overview

Users, Projects, SurveyForms, Points, Photos, Records, Exports, Teams.

## Roadmap

MVP: offline map, GPS point capture, photos, custom forms and GeoJSON export. v1: line and area capture, team sync, CSV and KML export. v2: map layers, data validation, bulk editing and desktop GIS integration.

My role: Product design, development and AI-assisted build by Faridur Rahman

---

Project page: [GIS Field Survey](https://sites.google.com/view/faridur-rahman-gis/gis-field-survey)

[Back to all projects](../README.md)

Prepared by Faridur Rahman
