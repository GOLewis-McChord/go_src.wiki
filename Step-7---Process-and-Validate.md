## Overview
The final step is to run the scripting from pycharm and validate the output shapes, GTFS, and website.

## Run Scripting
In /src/scripts/ there is a file called `master.py`. This file will run the entire process of route planning and outputs GTFS, webpages, and timetables if `ROUTE = True`.

Simply open the file in pycharm with an anaconda 3.5 environment then click run (green play arrow) at the top. Any warnings or errors from the scripting will appear in the console at the bottom of the window. When each step is completed it will output a message. Remember that it will download all data from online so the first step may take anywhere from a minute to upwards of 10 minutes. To tell if its working check subdirectories in /data/ and see if their timestamps have been updated.

Note: For running ridership use `rider/ridership.py`. The multithreading package called `multiprocessing` errors when it is called from another script.

## Validate Shapes
The first step in validation is to review shape orderings in /reports/gtfs/test/. When Google My Maps exports shapes to KML they are often broken into pieces. However, for the GTFS to work it needs every point in order. The script employs a lot of heavy algorithmic logic to stitch the pieces in order to form a coherent route and then assign incrementing numbers to each point. It also outputs how it orders all of the points as a KML file that you can verify in Google My Maps. These are the files in /reports/gtfs/test/. You do not need to verify them all but test the most complicated routes by loading the KML files into Google My Maps and clicking on points to make sure they are ordered properly.

## Validate GTFS
In /reports/gtfs/validate/ there is an executable called `feedvalidator.exe`. On Windows run the file and select the location `../files`. In Linux download and install WINE to run the executable. The executable will produce an HTML file with the errors and warnings it found in validation. All errors must be resolved before submitting the GTFS feed to OneBusAway.

The following lists common errors  and how to solve them:
* **Stop is not in stops.txt**: In Django check the availability to make sure the stop is currently available
* **Shape is not in shapes.txt**: Make sure that the latest version of the Google Maps has exported correctly and has been labeled shapes.kml in /data/routes/kml/
* **Timetravel detected**: Check to make sure the segment has proper arrival and departure times; if a joint is involved check the schedules and offsets
* **Warning in trip X-X-X-X**: This is safe to ignore but you can check the ID as `joint-schedule-segment-X` where X is the current iteration of generating a trip from the segment

## Validate Website
This is a more manual validation. Before pushing all results to the go_reports GitHub open /reports/web/index.html in your browser of choice. Explore the transit pages and confirm that what is displayed is as expected.

## Publish
Once all of these validations have passed run these commands in the /src and /reports directories:
```
git add .
git commit -m 'ADD A MESSAGE HERE.'
git push origin master
```

Then zip the GTFS files and the web files. Email the GTFS files to Sound Transit and/or their OneBusAway contractor. The web pages are emailed to MWR. Note that the git push will automatically update the maps but MWR must update the webpages for the schedules.