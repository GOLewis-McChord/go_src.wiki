## Overview
The first stage of route planning is to build the **shape**. A shape is the geographic coordinates and visual representation of a route. A segment is the detail of which stops are along the shape and at which times the vehicle arrives and departs the stop. A shape and segment form a one-to-one relationship and share the same ID. While it is possible to plan the segment first it is recommended to visually present the shape first and then plan the segment.

## Google My Maps
While it is perfectly feasible to use ESRI for planning the shapes one can also use Google My Maps:
https://drive.google.com/open?id=1IMxmuXXFq8Q6zvaArYp1BIU25GY&usp=sharing

Add a new line for the new shape (see corresponding video tutorial for a visual demonstration). Then copy the attribute information below into the shape description:

```
Shape_ID 40
Route_ID 1
```

Shape_ID is a unique integer for the shape and must match the corresponding segment. Route_ID is a non-unique integer of the route that the shape represents.

## ESRI
For ESRI it is the same process except the description is inside the database table for the shapefile. But it must be exported to KML and added to Google My Maps in order to be properly processed for the GTFS and website later.

## Note on Route Naming Conventions
There is not a defined prescriptive format for naming routes. In general it is preferred that the route number matches the main geography of stops in which it is located (Route 1 is mostly in the 100s, Route 3 is split between the 200s and 300s, Route 4 is almost exclusively in the 400s). Typically weekend or evening service is denoted by the main route name times 10 (Route 1 to Route 10, Route 2 to Route 20). But it is up to the planner to determine the most appropriate name for the route. Final note: the original plan set Route 5 for DuPont, Route 6 for the Hillside and Jackson areas, and Route 8 for American Lake; it would be better to name Hillside and Jackson a number beginning with 1 such as 11 or 12 and for American Lake to receive a number beginning with 4 such as 41 or 42.

## Note on Loops
Loops require a special piece of extra detail. Google exports looped lines in a way that cannot be algorithmically reassembled in our software. To fix this as to not cause errors with the GTFS we must split up the loop line segment. To do this create a shape that starts at the beginning of the route and contains the entire loop except the last few points (up to you where to split it). Then create another line that finishes the last few points. Give them the same Shape_ID and Route_ID.

## Next Step
[[Step 2 Add Stops to Django | Step 2 - Add Stops to Django]]