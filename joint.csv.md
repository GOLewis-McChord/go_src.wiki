# Overview

The joint.csv file stored in go/data/routes/ describes each joint route with the routes which form the join, a description, and display text. A joint route can span multiple schedules, route_graph.py can handle stitching driver positions together so that driver positions align on the same joint route between different schedules. Although if the number of drivers does not match or the schedules span different sets of days then a separate joint route ID should be issued. Route templates use the joint ID for several processing purposes so it is important to properly define it and assign it to the appropriate route sheets.

# Fields

## joint_id (required)

A unique identifier for the joint route that is hexadecimal. Failure to utilize a unique identifier will mean that the scripts will only retain the attributes of the last read line.

## joint parse (required)

A string delimited by & of all route IDs which the joint route affects.

## desc (optional)

A description about the particular joint route at the scheduled times it affects.

## text (recommended)

Displayed text that can be used on report materials.