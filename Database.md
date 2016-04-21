#Database

####Setting up Carina Database
To get the database online and hosted through Carina, we first had to add two files:  

- meteor-mysql-prod.env  
- meteor-mysql-root-prod.env  


These two files, and their contents were retrieved from the Carina tutorial located [here] (https://getcarina.com/docs/tutorials/develop-a-python-web-application/#prerequisites). The contents of these files were modified to reflect our specific sql user info (meteor-db-admin instead of guestbook-db-admin).

Once these files were added, we could now modify our original docker-compose files from phase 1. In phase 1, we had commented out all database calls so that Carina and Docker would not attempt to create any stored data for our hard-coded html. Now that we are implementing our database, the references to DB were placed back into the file. The image, like in the original docker-compose files were set to be our Docker login with the name of the image were were pushing. The most important part to note in this change to the docker files is that the env_file calls will be the names of the files listed above (meteor-mysql-prod.env and meteor-mysql-root-prod.env).

####Modifying the App

Now that we have the files ready for Carina, we can continue to set up our MYSQL server to store our data. In our app.py file, we then added in the following code block:

    ` SQLALCHEMY_DATABASE_URI = \
    '{engine}://{username}:{password}@{hostname}/{database}'.format(
        engine='mysql+pymysql',
        username=os.getenv('MYSQL_USER'),
        password=os.getenv('MYSQL_PASSWORD'),
        hostname=os.getenv('MYSQL_HOST'),
        database=os.getenv('MYSQL_DATABASE'))

      app.config['SQLALCHEMY_DATABASE_URI'] = SQLALCHEMY_DATABASE_URI
      app.config['SQLALCHEMY_COMMIT_ON_TEARDOWN'] = True
      app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False `  

Furthermore, we also add in a manager object so we can call methods to create, manipulate, or tear down the data base from Carina. Our most notable methods are the createdb() and getfiles() methods. The createdb() creates our database so that we can populate it with our scraped data from our data sources. The getfiles() method then allows us to get the json files that contain the scraped data. From there, we can populate the database. 

For Carina to be able to use the manager methods, we referred to the same tutorial as before, located [here] (https://getcarina.com/docs/tutorials/develop-a-python-web-application/#prerequisites) and ran the command 

` docker-compose --file docker-compose-prod.yml run -d --rm --no-deps app python app.py createdb `  
and  
` docker-compose --file docker-compose-prod.yml run -d --rm --no-deps app python app.py getfiles `    

This getfiles method is a manager method that can be ran locally or through Carina/Docker. For our implementation, we ran the getfiles method locally so we could verify that the JSON files were all loaded correctly. This may take several minutes as we pull the data from our chosen APIs. Once all the data is scrapped, and the JSON files are loaded, we can run

` docker-compose --file docker-compose-prod.yml run -d --rm --no-deps app python app.py create_db `  

This will call our manager method create_db which is a simple call to our populate.py file. In here, we iterate through each JSON file (meteorites, classifications, and countries) to build the MYSQL tables and build the relationships. We run this command through docker so that the Carina hosted Database is loaded with the correct data. The database is then filled and able to be viewed at 
-  www.meteorite-landings.me/meteorites
-  www.meteorite-landings.me/classifications  
-  www.meteorite-landings.me/countries  


####Local Hosting

To host the app locally, you will first need to set up a local instance of MYSQL. There are many tutorials on how to do this, so completing this shouldn't be too difficult. For further help on how to achieve this, the documentation for MYSQL can be found [here] (http://dev.mysql.com/doc/).  

Once you have your MYSQL server up and running, you must change the db.py file. Comment out the following block of code:  

    ` SQLALCHEMY_DATABASE_URI = \
    '{engine}://{username}:{password}@{hostname}/{database}'.format(
        engine='mysql+pymysql',
        username=os.getenv('MYSQL_USER'),
        password=os.getenv('MYSQL_PASSWORD'),
        hostname=os.getenv('MYSQL_HOST'),
        database=os.getenv('MYSQL_DATABASE')) `

and replace it with:  

`  app.config['SQLALCHEMY_DATABASE_URI'] = 'mysql+pymysql://root:password@127.0.0.1/test_models'  `

In the above example, the engine remains the same as mysql+pymysql, the username is root (which should be the default given on the creation of a MYSQL server), the chosen password was 'password', the host is the local host 127.0.0.1, and the database was named test_models. File in the database URI string with your MYSQL information and save the db.py file.

Once this is done, run:

` python app.py getfiles `  
in your command line terminal to retrieve all the data and place it into three JSON files.

######THIS MAY TAKE SEVERAL MINUTES TO COMPLETE

Once the files are finished, you may run either:  

` python app.py create_db `  
or  
` python populate.py `  

To populate your database. Once the database is populated, run:  

`python app.py runserver `  

to launch the local app. Navigate in your favorite web browser to 127.0.0.1 to find the app running on your local host with your local MYSQL database.