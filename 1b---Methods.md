#How did we do this?

* No set methodology to begin with 
* Project was experimental - learn and share
* survey technology 
* what could we use
* how to apply to materials
* how to tell a story


#Data

Our "data" came directly from the the Damron Guide. 

Here is an example page of what listings looked like:
![](https://raw.githubusercontent.com/andyrutkowskiucla/WUworkshops/master/images/damron1.JPG)

Here is the code book which changed from guide to guide:
![](https://raw.githubusercontent.com/andyrutkowskiucla/WUworkshops/master/images/damron2.JPG)

##Data entry

Addresses were manually entered into an Excel spreadsheet. The code book information was entered as well. 
##Geocoding

The first challenge was to geocode these addresses and add the additional metadata from the code book.

Geocoding is the process of acquiring longitude and latitude for each address. Without these you can't use the addresses in any mapping software. Many ways to geocode. Because of our smaller number we used Google Fusion tables. Why? We thought it would be the easiest, fastest, cheapest (free), way to do this. It also instantly gave us something to look at and share with others. 

Step 1 - Prepare a CSV file with address, city, state in one cell

Step 2 - Upload to Google Fusion tables

Step 3 - Geocode!

Step 4 - Verify that addresses are correct (student actually went through most of the addresses to verify location)

Challenge - The longitude and latitude is not easily exportable ;-( If I had to have done it over again I would have learned how to use Google API's to geocode. Using the API you can directly get a geojson file with necessary longitude and latitude. 

What did we do? 

We exported a KML out of Google and then converted it using a KML to Shapefile tool in ArcGIS. Then we add the x and y coordinates to an ArcGIS map. ArcGIS




The ONE Archives

First step was acquiring necessary data from Damron Address guide so that it could be mapped. Most important aspect of this was latitude and longitude coordinates. No easy way of doing this. Hand input each address, one by one, into a spreadsheet.
