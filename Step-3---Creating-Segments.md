## Overview
In the segments portion of the planning we plan how vehicles will move along our shape by timing when they are estimated to be at each stop.

## General Information
It is extremely important to match the segment ID to the Shape_ID of the corresponding shape. Otherwise the GTFS will either fail to validate or riders will be very confused using the OneBusAway application.

Then select the Route for which the segment belongs. If the route has not yet been added you may do so by clicking on the green plus next to the route.

Follow this with the direction which will read to "X" in the application and on the website. The description should then read From "Y" to "X".

Please remember that all measurements here are in **seconds**. For arrival and depart times it is imperative to use seconds.

## First Stop
For all stops select the appropriate stop (make sure to get not just the correct location but also point) from the drop down menu. For the first stop set the arrive AND depart to both 0 unless you want the vehicle to stall at the location in which case the depart may be later than arrival. For timed the times are considered exact for the first stop always.

## Intermediate Stops
Set an arrival time based on an early estimate of when the vehicle should arrive. Almost always the depart will be the same value. The only exception is if the vehicle is expected to wait at the stop then the depart may be later. If there is an exact depart time mark that the times are considered exact. Otherwise choose times are considered approximate which is the most often value for stops that are not the first stop of the segment.

## Final Stop
Set the expected arrival for the final stop just as you would for intermediate stops. However the departure must exactly equal the headway and the times are always considered approximate no matter what.

## Next Step
[[Step 4 Services and Holidays | Step 4 - Services and Holidays]]