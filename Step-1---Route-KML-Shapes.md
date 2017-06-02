## Overview
The first stage of route planning is to build the **shape**. A shape is the geographic coordinates and visual representation of a route whereas a segment is the detail of which stops are along the shape and at which times the vehicle arrives and departs the stop. Every shape needs one matching segment and every segment needs one matching shape. While it is possible to plan the segment first it is recommended to visually present the shape first and then plan the segment.

## Google My Maps
While it is perfectly feasible to use ESRI for planning the shapes one can also use Google My Maps:
https://drive.google.com/open?id=1IMxmuXXFq8Q6zvaArYp1BIU25GY&usp=sharing

Add a new line for the new shape. Then copy the attribute information below into the shape description:

```
FID 40
Shape_ID 40
Label_Name Route 1
Route_ID 1
Available 1 
```

Where FID and Shape_ID are set to the shape number which must match its corresponding segment; Route_ID and Label_Name match the route that the shape represents; and Available is a Boolean to toggle between available (1) and not available (0).

## ESRI
For ESRI it is the same process except the description is inside the database table for the shapefile. But it must be exported to KML and added to Google My Maps in order to be properly processed for the GTFS and website later.

## Next Step
[[Step 2 Add Stops to Django | Step 2 - Add Stops to Django]]