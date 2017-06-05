## Overview
The final step in the process for planning routes in Django is to complete a joint for a route or routes. A joint route provides a circuit over which the same driver will drive and riders may freely flow from one segment or next regardless of whether the segment is a different route by name. This is the most complicated portion of the planning even if it is one of the quickest to fill out.

## General Information
Provide a new joint unique ID and a name for the routes. Remember that a joint will almost always have multiple segments so do not true to match joint ID to segment ID. By convention routes will either be the single name of the route or X&Y if there are two. If there are more than two keep joining them by using & such as 1&2&3&4.

Provide a description about the routes and what kind of service is being offered such as weekday, evening, or early morning, or weekend.

Select the appropriate matching service that was set earlier. Then set the headway in **seconds**.

## Schedules
A schedule is defined by start time to end time. A joint may have many schedules that it stitches together but they must all have the same headway. If they change headways you must make a new joint for that schedule change.

Provide the schedule with a unique ID, a start time, and an end time. Then you can begin adding segments (as discussed below). But note the option called **offset**. This is an extremely important factor best illustrated through example. If the text is not clear please see the corresponding video tutorial for a visual reference and more detailed explanation. 

Consider a route that begins at 7:00 but instead of starting at the first stop in the segment the vehicle starts 5 minutes further along the route. The offset would then be 5 * 60 seconds which equals 300. This would then adjust all stop times accordingly. This is important when multiple schedules are stitched together with different segments such is the case for Routes 1&2.

## Segments
Add segments that fit the schedule in order and reflect that order in the first column starting with 0 and incrementing by 1. Then select the segment in the second column. The third column, `DIR TYPE`, indicates whether the trip is outbound, inbound, or a loop. Select the appropriate option.

## Next Step
[[Step 6 Exporting Maps to KML | Step 6 - Exporting Maps to KML]]