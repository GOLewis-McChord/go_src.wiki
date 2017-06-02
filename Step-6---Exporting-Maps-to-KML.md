## Overview
In order for the GTFS and the webpages to produce the proper results the KML outputs of the shapes must be added to the correct locations.

## Main Shapes
Export an entire map of all **current** shapes from Google My Maps to KML (make sure to select the KML instead of the KMZ option). Place this export in /data/route/kml/ as `shapes.kml`.

## Individual Routes
For display on the webpages, each route needs to be exported individually. To do this, store shapes in layers by routes in Google My Maps. Then on export only select the layer for each route. Save outputs as KML with routeX.kml such as `route1.kml` to /src/static/kml/. When you add, commit, and push this to the GitHub account the webpages will automatically pull the data in from the web for displaying on the maps.

## Note on Stops
Do not export any stop maps that have been created. In /src/static/kml/ there is a `stops.kml` file but it is generated from the information in Django and will much more accurately reflect the system. Feel free to maintain and keep a map of stops for internal purposes but do not replace the `stops.kml` file.

## Next Step
[[Step 7 Process and Validate | Step 7 - Process and Validate]]