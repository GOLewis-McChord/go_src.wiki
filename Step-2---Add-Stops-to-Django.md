## Overview
Once the route's shape has been identified it is important to add stops along the shape that do not yet exist. In order to add a stop we need to first have setup its geography. Then we can add the stop with specific information about its location and availability. Later scripting will take care of building the stops.kml and publishing it to the web. This is all done in Django.

## Geography
If the geography (planning area) for the stop does not exist you can add it in the geographies menu. Give it a unique ID and a name. The convention is to follow the JBLM Master Plan or the name of a city for geographies outside of the base. Then set the minimum stop number and maximum stop number that stops within the geography may have. You may set and change these at any time based on need. All geographies have been encoded for on-base and the neighboring cities. It is unlikely that new ones will need to be added. 

## General Information
The first thing to note about a stop is that it has a location and a point component. The location is the general area of the stop such as Madigan Hospital. But the point is the actual physical location of a sign and in some cases a shelter. Every point has a location but a location may have many points although 2 (one for each side of the street) is the most common. The convention is to name the location a 3-digit number based on the minimum and maximum of the geography (see note below) and then increment points alphabetically (a, b, c, ...).

The stop ID will be 000a containing both the location and point information and must be unique. The location is the 000 component of the ID. Location type is almost always "Stop location..." unless it is a transit center or station. The name is the public name for the stop. A description is provided to optionally help explain to users how to find the stop. This is used for OneBusAway. Then finally select the geography from the options provided.

## Coordinate Information
Provide precise coordinate information for lat and long up to 6 decimal places. Remember that this will be output onto all maps and therefore getting as close to the actual location of the physical sign is importation to help riders.

## Operating Information
Provide the first date of operation, the current speed limit in the zone around the stop, and choose the best description about the stop's availability.

## Shelters and Signs
Follow the prompt to add information about any shelters or signage that is available at the stop.

## Note of Stop Naming Conventions
The parameters above require that a location number must be between or equal to the minimum and maximum values for the geography in which it is contained. Selecting the right number is up to the planner. Ideally try to keep stops in some logical ordering. When possible try to predict where a stop might be and leave gaps in between the existing stops to account for them. Although this is not necessary.

## Next Step
[[Step 3 Creating Segments | Step 3 - Creating Segments]]