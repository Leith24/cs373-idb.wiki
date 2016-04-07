# Front-End  
### Bootstrap
 Bootstrap used for GUI of the website. By using the grid style system, pages can be easily organized by column length and row height. This allows for an easy transition to mobile screens with a future possibility of adding variable sized screens over certain fixed sizes.
### AngularJS
 Used with JavaScript to implement the front end, allowing the website to function as a single page application where all pillars are partials and are injected into a single page (index.html). We mainly use the open source 'ui-router' addon for routing in Angular. We chose ui-router because it allows for state-based views and therefore allow for nested views. We make API calls with Angular that serves the data needed for various pages. For example, with the meteorites pillar, we use the service $http and ui-routers 'resolve' method to make a GET request from our server. The server returns an array of meteorite objects, which we loop through and display with the directive 'ng-repeat'. Furthermore, we implement the sortable tables via Angular, by using onClick events to order the tables based on their attributes values, e.g. while 'name' for meteorites is ordered alphabetically, 'mass' is ordered from lowest to highest number.

# Back-End  
### Rackspace, Carina
 Rackspace used to host the Carina cluster (set up instructions can be found in Hosting)
 Carina uses a cluster to host IDB app
### Apiary
 Used to document the API used for the IDB app. See the design section of this wiki for further details.
### Python, Flask, flask-restless
Flask is implemented via Python and is a lightweight framework that brings the various tools we've  used together. For example, we use the routing functionality of Flask to send the major urls (/countries, /about, /meteorite, /classifications) to angulars routing service 'ui-router'. We also use Flask-restless, a add-on for Flask, to create a RESTful API that can be called and return various information (See the design section of this wiki for further details). 
##SQLAlchemy
  SQLAlchemy is a ORM (Object Relational Mapper) that allows us to convert the tables that mySql uses to objects that flask can use.
##MySql


# Embedding-Media Services  

### NASA tweets
 Shows a stream of tweets send out by the official NASA twitter account. Relevant for meteorites.
### Google Maps
 Shows the coordinates where the meteorite landed. We can then uses this dynamically fill our tables and pages - a feature which will be extremely useful in the coming phases where we will be using a database to fill in the information for our models.

# Third party services
### Git, GitHub
 Used to host source code for ease of sharing within the group. We used a dev branch to keep our master in tack so that any broken code would not damage a working product. Further branches may be required to separate the repository into distinct phases. However, this may not be necessary.

### Namecheap
 Free hostname given to host the IP given by Carina. Namecheap provided the free .me domain. By using the same instructions given in 'Hosting' we attached the Carina IP to the Advanced DNS so that an address look-up of both meteorite-landings.me or www.meteorite-landings.me will deliver the same page.
### Slack
 Used to streamline messaging, git pushes, and Travis CI into one location. Most the planning, scheduling, and distribution of work was done through slack. Github functionality was added early on so that all issues and initial commits were seen by all members. This was especially useful during spring break where some members of the group were on vacation. This allowed for them to keep up with the progress of the IDB without needing to consistently check GitHub