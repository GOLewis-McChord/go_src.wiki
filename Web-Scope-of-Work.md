## Overview

GO Lewis-McChord plans to expand its web framework to improve data management and reporting. This will reduce asset loss, wasted administration time, and costs for most particularly GO Transit and GO Bike. The key components of this include a base application, a driver entry portal, a bike check-in/out portal, a maintenance portal, and a report running portal in the cloud. Secondary components include documentation for users and administration staff, email management, route planning portal, and an editable content-driven website.

### Background
The GO Lewis-McChord software suite takes data from an online database and converts it to web pages, general transit feed specification (GTFS), timetables, and reports. The database stores data in a PostgreSQL database with a JSON facing REST API. The middle application for staff use and the REST API are built using python's Django web framework which is currently hosted using Heroku. Python scripts are responsible for executing the building of all reports and outputs. To run the scripts a user must call them from a home machine with the appropriate software installed. A Docker based machine is available with all software installed but ideally a cloud solution would allow users to run and retrieve reports in the cloud.

### Qualifications
To complete this project the contractor must have:

(1) Proficiency with building web and/or mobile applications including design/UX, storing/retrieving data, and managing files on a server

(2) Experience deploying applications which includes building a test suite, a devops pipeline (Vagrant, Docker, Git/GitHub, CircleCI, etc.), testing, and management of applications in production

(3) Familiarity with python and knowledge about how to run scripts and return files in the cloud

(4) Knowledge about transit planning (GTFS, route planning, ridership tracking) is highly preferred

## Base Application
**Time: 160 hours**

The current base application is a django based framework with RESTful API (JSON formatted data). It is hosted on heroku. A determination must be made about whether to continue using the existing base application for data management or to switch this back-end to something else. Note that most scripts utilized in the GO Lewis-McChord project are written in python and must be called to be able to generate queries used for the driver entry and report running portals. The django application would need modification for CORS if the front-end comes from a different application.

The base front-end must have a login that utilizes session authorization. This is required for users to access any of the portals. History on login information must be stored somewhere within the GO Lewis-McChord web framework.

## Driver Entry Portal
**Time: 25 hours**

This portal will allow drivers using tablets in the field to input ridership data. The main screen will provide them with which stops are available on their current route and direction so they can select on and off stops, a default of the current time to select for boarding times, and a counter to let them mark how many passengers got on for each destination. The data should be stored in session and be recoverable should any server or network connection go down. It should also submit automatically to the back-end on logout when the driver is done with their shift.

## Check-In/Out Portal
**Time: 20 hours**

This portal will allow a cyclist to check out a bicycle from the current fleet location they are at. The application should query which bikes are available at that location and assign the one with the lowest battery power given current data available by API to the bike GPS provider. The application will review the user's profile information to ensure their waiver is current and then inform staff that the user may check-out the bike they have been assigned. Another handle will enable the user to check the bike back in and ask them questions about the condition of the bike.

## Maintenance Portal
**Time: 20 hours**

This portal will allow authorized users to report asset conditions from inventory, damage/loss forms, and maintenance logs for work performed. Upon login users will only have access to the types of assets they have permission to view and report upon. The system needs to feature easy to fill in forms for inventories to ensure that routine checks where nothing is to report are easy to file. The system should also use automatic email pings to inform GO staff that repairs are needed.

## Reporting Portal
**Time: 60 hours**

GO Lewis-McChord needs reports on ridership, bicycle usage, maintenance, operations, and outreach statistics (website and application views, membership activity) in addition to report outputs such as the website, GTFS, and midi guide pages. The current system requires downloading the data from the cloud, running reports, and then uploading them. This is time intensive and will grow with the grow rate of the program which has been quite dramatic. This is already too slow for operational need. A reporting portal would instead run all reports in the cloud and then display them in the cloud. Users would have the option to download PDF copies but the principle driver would be the online reports. The code can compute the reports in under a second although downloads already take about 15 to 20 minutes.

## Supplementary Documentation
**Time: 20 hours**

Supplementary documentation includes any GitHub wiki or video tutorials that explain to users or staff how to utilize the tools. This would include video clips showing users how to fill out forms as well as instruct staff how to run reports and manage the system. The wiki documentation would serve as a quick text reference that would tie links to videos together and provide a narrative for learning the system.

## Listserve Management
**Time: 5 hours**

GO Lewis-McChord has several groups and sub-groups within its organizational structure. A listserve management system would enable email groups where users could subscribe and unsubscribe to content that matches their role and/or interest. The primary focus would be for the inner team, stakeholders, and those that receive outreach newsletters. The system would be built to allow GO Lewis-McChord staff to create/update/delete listserves.

## Route Planning Portal
**Time: 80 hours**

Route planning is very complex. Utilizing interactive fillable forms with Google maps could significantly simplify this process to reduce planning time and the complexity of learning the role. Simple solutions may exist although a more robust system may require significant development.

## Editable Content Management Website
**Time: 80 hours**

Many websites that are designed to be maintained by non-developers use a content management plugin such as WordPress. Go Lewis-McChord does require that the route planning feed a scripting process that outputs webpages. The challenge would be to combine both systems to allow staff to update the website for content while preserving the automation of outputs.

