# OpenStreetMap export

**Description**

This service will be a set of different software modules, both server and client-side:
* likewise the “Comment and save green route” depicted above, also for this service there should be a neutral/intermediate service layer (e.g. WFS-T) to manage the interactions between users and data
* one or more clients, based on web browser or mobile applications, to allow registered user to interact with spatial features related to bike (CRUD: Create, Read, Update, Delete)
* toolkit for mapping and transforming data according to OSM data model, and publish them into OSM and …
* … viceversa, import new OSM data related to “bikes” into the GeoSmartCity data repository

The final goal of this service is to share in a bi-directional way the updates about bike-related spatial objects .



**Work done**

Research and development drafted.

**Work remaining**

Development and deployment

**Current issues**

Check with Girona about WFS-T capabilities on top of OSM-derived data, stored into PostGIS for attribute editing, like in the example of [Building "on site" data quality check](https://github.com/GeoSmartCity-CIP/gsc/wiki/GSC-Building-on-site-check).


## Details

The export process consists of the following phases:

1. Create a .osm file from the data on postgis
2. Publish the .osm file produced using a semi-automatic procedure including the merge with the current data on the OpenStreetMap database