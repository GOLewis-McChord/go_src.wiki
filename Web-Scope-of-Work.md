## Overview

GO Lewis-McChord plans to expand its web framework to improve data management and reporting. This will reduce asset loss, wasted administration time, and costs for most particularly GO Transit and GO Bike. The key components of this include a base application, a driver entry portal, a bike check-in/out portal, a maintenance portal, and a report running portal in the cloud. Secondary components include wiki documentation for users and administration staff, email management, route planning portal, and an editable content-driven website.

## Base Application
The current base application is a django based framework with RESTful API (JSON formatted data). It is hosted on heroku. A determination must be made about whether to continue using the existing base application for data management or to switch this back-end to something else. Note that most scripts utilized in the GO Lewis-McChord project are written in python and must be called to be able to generate queries used for the driver entry and report running portals. The django application would need modification for CORS if the front-end comes from a different application.

The base front-end must have a login that utilizes session authorization. This is required for users to access any of the portals. History on login information must be stored somewhere within the GO Lewis-McChord web framework.

## Driver Entry Portal
This portal will allow drivers using tablets in the field to input ridership data. The main screen will provide them with which stops are available on their current route and direction so they can select on and off stops, a default of the current time to select for boarding times, and a counter to let them mark how many passengers got on for each destination. The data should be stored in session and be recoverable should any server or network connection go down. It should also submit automatically to the back-end on logout when the driver is done with their shift.

## Check-In/Out Portal
This portal will allow a cyclist to check out a bicycle from the current fleet location they are at. The application should query which bikes are available at that location and assign the one with the lowest battery power given current data available by API to the bike GPS provider. The application will review the user's profile information to ensure their waiver is current and then inform staff that the user may check-out the bike they have been assigned. Another handle will enable the user to check the bike back in and ask them questions about the condition of the bike.