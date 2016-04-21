As an extension of our use cases, we made a planning site on www.planitpoker.com where we made a total of ten user stories that would apply to our site. Many of these had already been completed by phase three of the project. Show here, again, are our user stories for ease of use rather than having to navigate back to our introduction page. Below each case was our voted on scrum number scales (0, 1/2, 1, 2, 3, 5, 8, 13, 20, 40, 100, and unknown) to estimate the time to completion and then the actual completion time (in the same scrum scale to represent our accuracy).

####1. 
As an astronomer, I want to be able to grab data from this website. I want the format to be in JSON. This is for my blog about classifications of meteorites.

-  Voted: 3 Actual: 3 
-  This was a lower number because our project needed to be able to produce JSON for our API calls. This is why we ended up ranking this higher than a 1/2. The actual time to completion was ranked as a 3 also because phase 2 was focused on this feature.

####2. 
As a unit tester, I want to be able to check that the produced website can run tests. I want these tests to be in the about page to verify that the tests work in production. Also I want to see coverage data on the code.

-  Voted: 1/2 Actual: 3
-  These unit tests were made during phase 1 and were regarded to be taken care of. However, once phase 2 was implemented, we realized that many of our test cases were actually broken due to database errors. These ended up taking more time than initially thought to complete.

####3. 
As the UI designer of the website, I want to be able to see the tables in pages. This is so our users do not have to scroll down too much to find the data they want. Also each page should not be too long and should be consistent with other pages.

-  Voted: 2 Actual: 3
-  The pagination of the website was done in phase 2, but it had to be refined in phase 3. It turned out that some of the pages were giving errors but they were resolved immediately. 

####4. 
As a visitor of the website I want to be able to sort by year for meteorites. This is for any type of research I have that deals with trends or any year I consider special. Also it should be able to go ascending and descending.

-  Voted: 1/2 Actual: 1/2
-  This was pretty easy to do as it just required a button on the front end to run a command on the database to sort it and then refresh the table.

####5. 
As the backend engineer of the website, I want to see that the databases are related. This should be shown in the API as well by having the other tabular data in each API call. For example, the meteorites API response has data for its classification as well as the country that it fell in.

-  Voted: 1 Actual: 3
-  We initially had a complex way of adding in database relations but then realized that there was an API plugin called Flask-Restless that made relations easier.

####6.  
As a person using the API, I want a clear documentation of how to use the API. This documentation should tell me how to retrieve a single classification or all classifications. Also the website should have a link to this document in the about page.

-  Voted: 1 Actual: 1
-  This required using other APIs as a template and then refactoring it to have information about our API as well as the responses that are given for each API request whether it is for a single datapoint or all data points.

####7. 
As a researcher, I want to be able to search for the data that I need. I do not want to waste time going through each page of countries to find Pakistan or Ireland. This search bar should be pretty prevalent in each table.

-  Voted: 3 Actual: 5
-  The search bar was one thing that was kind of hard to build because it required a list of responses from the database and it had to fit in with the current image of our website. It had to be built in by both the front end and back end team.

####8. 
As the UI designer, I want the splash page to have a map. This map should contain all the meteorite landings in the correct countries. Also I should be able to zoom in and out and move the map around.

-  Voted: 3 Actual: 2
-  Google Maps API was pretty helpful in making the map a smooth transition into our website. Also we were able to change the colors to match our website which was a bonus!

####9. 
As a user of the website, I want to be able to move from meteorites to classifications or countries. This is so that a person interested in a classification/country has easy access to that page.  Also I should have more info on that country/classification.

-  Voted: 2 Actual: 2
-  Routing was done in phase 1 and was refined in phase 2. Each table links to the other respective table/page that it should link to.

####10. 
As the product manager of the website, I want to see the team members involved. I want to know how many commits they made as well as their name and bio. Also I want to see the group name in this page.

-  Voted: 1 Actual: 2
-  This required getting the pictures up on the frontend and compiling the stats for each group member. It gets updated with every phase completion.