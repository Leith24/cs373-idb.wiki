# Routing
All of the routing is done by a combination of Angular and Flask. We use Flask to run unit tests and to direct the client to the 5 pillars (meteorites, countries, classifications, splash page and the about page) when they first access the website. This means that a client can access any of these 5 pages with the name of the website(meteorite-landings.me) followed by a '/' followed by any of the 5 aforementioned pages. Once the client has arrived at these pages, they have the ability to navigate into the single instances of the 5 pillars, for example, once on meteorite-landings.me/meteorites, clients can then access a meteorite, which will result in their url becoming meteorite-landing.me/meteorites/idofmeteorite. From the single instance, the client can go back to the 5 major pillars by clicking on the navbar OR they can route to another specific instance of a seperate major pillar. 

# RESTful API  

The API is designed to be simple to use and easy to understand for any client that wants to use our website. We have three main pages for our site which is the bulk of the information to be pulled from the website. They consist of meteorites, classifications of meteorites, and countries where meteorites have fallen. The requests are split in two types single and all for each main page. Single requests to request a specific meteor, classification, or country and all requests to request a list of all meteorites, classifications, or countries. The meteorites page contains the following information: the name of the meteorite, the mass of the meteorite, the unique id of the meteorite in the database, the classification of the meteorite, the year it fell, the latitude and longitude of where it fell, and the name of the country where it landed. The meteorite page will have links to both its classification as well as its location which is the name of the country it landed in. The classification page contains the following information: the classification name, the unique id of the classification in the database, the class id name of the classification, the composition type of the classification, the parent body of the classification, the number of meteorites within the classification, and a list of meteorites within the classification. The classification page will only have links to the meteorites within its classification. The countries page contains the following information: the name of the country, the unique id of the country in the database, the area in square kilometer of the country, the centroid of the country, the number of meteorites found in the country, and a list of meteorites that have fallen in the country. The countries page will only have links to the meteorites that have fallen in the country.

## Meteorites
The API is documented [here] (https://app.apiary.io/meteorites1/editor). Our calls to Meteorite allows for the retrieval of the entire collection of Meteorites (in the phase, there are only 3 given as per the requirements). We also allow for the retrieval of a specific meteorite through the use of the meteor_id (one of the attributes of the Meteorite class). 

### Explanation of Meteorites Attributes
* Meteorite name - The name given to meteorite most likely by the person/organization that founded it or named after a place it fell next to
* Mass of the Meteorite - The total known mass of the meteorite in kilograms
* Unique id - This id named meteor_id is the id that it is given in the database for quick GET requests and other such requests
* Meteorite Classification -  This places specimens into "groups" in which all members share certain key physical, chemical, isotopic, and mineralogical properties consistent with a common origin on a single parent body, even if that body is unidentified
* Year - This is the year that it has fell on Earth
* Latitude - The latitude of where it fell
* Longitude - The longitude of where it fell
* Country - The country where the meteor fell

## Classes

![](https://github.com/Leith24/cs373-idb/blob/master/app/static/images/classifications_table-L5.png)

There is a similar implementation for classifications of meteorites - referred to as classes in the API - where we can retrieve all the classes in our collection. To retrieve a single classification, we give in a classification_id and will retrieve all attributes from that specific classification.

### Explanation of Classes Attributes
* Classification Name - The name given to the classification which is essentially universally accepted, there is no consensus among researchers as to what hierarchy of classification terms is most appropriate
* Unique id - This id named classification_id is the id that it is given in the database for quick GET requests and other such requests
* Class id -  This is the name of groups that classifies all meteorite specimens that share a common origin on a single, identifiable parent body
* Parent Body - This  is the celestial body from which originates a meteorite or a class of meteorites
* Number Found - This refers to the number of meteorites within the same classification
* Meteorites - This is the list of all meteorites that correspond to the classification

## Countries
Finally, we are able to list all countries where any meteorite has fallen. The end goal will to be add a new country every time we retrieve a new meteorite location. To retrieve a single country, a unique country_id is supplied to the API and will return all attributes (name, area, centroid, number found and last meteorite found) of that specific country. The end goal will be when a country is selected from the countries pillar, the country page will present the meteorites that were found in the country and where in the country they were found. 

### Explanation of Country Attributes
* Name - This is the name of the country
* Unique id - This id named country_id is the id that it is given in the database for quick GET requests and other such requests
* Area - This is the area of the entire country given in square kilometers to keep measurements standard around the world.
* Centroid - This is the latitude and longitude of the most center part of the country which is the arithmetic mean ("average") position of all the points in the shape.
* Number Found - This refers to the number of meteorites within the same country
* Meteorites - This is the list of all meteorites that correspond to the country



#Models

![UML](https://github.com/Leith24/cs373-idb/blob/master/app/static/images/Capture.PNG)  
The models represent the three objects of interest for the website. Meteorites, their classifications, and the country in which they have fallen. Each contains information relevant to the individual objects, like touch down location and country square footage, things that would be relevant to analysis or quick information gathering on meteorites. Basic interconnection is that a meteorite has both a location and classification. Both have lists that contain meteorites that fall under them, for later display. 

Countries and Classifications are handled differently in terms of how they are created/initialized. All the classifications should be initialized/set up before meteorites are added. This is because there is a limited number of them and acquiring all the necessary information is difficult to standardize just using something like the Wikipedia API. Countries, on the other hand, are created as meteorites are added to the database. This avoids adding countries that don't need to be added, and the information for the countries is easily acquirable by determining the country that the meteorite landed in via the meteorites latitude and longitude. We also avoid the possibility of having a country that will never show a meteorite as none have fallen there. Both will keep track of meteorites that belong to each respective country/classification within the class. This design choice was made because while both contain many meteorites, neither rely on meteorites to exists. An example of the contrary would be meteors to craters, which would be implemented as a child rather then an aggregation. 

Furthermore, in Countries, we grab the most recent meteorite to have fallen there (based on the year in Meteorite class) and then update the Country's most recent Meteorite. This allows for a unique sorting option in our table. It will also be a dynamic attribute as the most recent year will change as meteorites are added to the database. We also have the possibility of "earliest year" changing as more meteorites are added. However, this would only occur if the new addition to the meteorite table has an earlier date. If our meteorites are added in a specific order (which would be unlikely), our earliest year would not change.

Other parts of Location and Classification also update when a meteorite is added. Both list the number of meteorites that are contained by them. A more interesting example is in the case of Countries, which keeps track of the most recently touched down meteorite, something that only updates under a specific circumstance. Another necessary part of the implementation was that the class keep track of instances of itself. This is what allows countries to be created as necessary, rather then wasting time, space, and energy implementing them all at the beginning.