# Overview

The direction.csv file stored in go/data/routes/ identifies names, descriptions, origin, and destination information for a direction. Each time a direction has a unique combination of name, origin, and destination a new direction ID must be created. Route templates use the direction ID which is then linked to these attributes.

# Fields

The following are the fields for direction.csv:

## direction_id (required)

A unique identifier for the direction that is hexadecimal. Failure to utilize a unique identifier will mean that the scripts will only retain the attributes of the last read line.

## name (required)

The name of the direction which will be displayed alongside TO such as TO 'Madigan'.

## description (optional)

A description about what this direction serves.

## origin (recommended)

Most scripting ignores the origin field so ignoring it will still allow most scripts to process as expected although its usage for internal consistency is highly recommended.

## destination (recommended)

Most scripting ignores the destination field so ignoring it will still allow most scripts to process as expected although its usage for internal consistency is highly recommended.