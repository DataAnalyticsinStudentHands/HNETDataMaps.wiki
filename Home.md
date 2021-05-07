HNETDataMaps is a [Meteor](https://www.meteor.com/) based framework for handling sensor data input, import into a [MongoDB](https://www.mongodb.com/) database, and allows for data edits and automatic and manual exports through a web interface.

HNETDataMaps services are handling streams of incoming sensor data from sites operated by a group of researchers at the Department of Atmospheric Sciences at the University of Houston. It evolved from a project "Houston Network of Environmental Towers" - HNET.

A production version of the site can be accessed at [hnet.uh.edu](https://hnet.uh.edu/)

Incoming sensor data from sites can have different formats that will processed into aggregated data and presented through graphs.

It consists of 2 parts:

1. Frontend client: The web interface to display, analyze and export data.
2. Backend: Each sensor site has its own instance that handles data import and aggregation.

[[/images/screenshot.png|webinterface]]

