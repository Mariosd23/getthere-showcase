# GetThere — Public Case Study

**Focus:** Geospatial data engineering and multimodal journey planning  
**Live product:** [getthere.kimi.pro](https://getthere.kimi.pro)  
**Source code:** Private

## Overview

An Athens/Attica public-transport platform combining live OASA information, official GTFS data, maps, favourites, notifications and in-app multimodal itineraries.

## My work

- Integrated live arrivals, routes, stops and vehicle positions with resilient API failover.
- Transformed official transit data into a static routing graph for bus, trolley, metro, tram and walking journeys.
- Built React/Leaflet mapping and deterministic graph-search itinerary presentation.
- Packaged the product as an installable PWA and Android TWA.

## Verified at audit time

- **8,421 stops**
- **674 route patterns**
- **78,297 transit/walking connections**
- **469 live OASA line records** returned during verification
- Typecheck, production build and live API checks passed

These are engineering and dataset measurements; no adoption or uptime claim is made.

## Public materials

The `screenshots/` directory contains approved Play Store graphics and public product screenshots.

Source code, signing material and build configuration remain private. No installable APK/AAB artefact was present in the repository or GitHub releases when this showcase was prepared.
