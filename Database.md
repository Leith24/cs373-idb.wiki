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

so that we can utilize these methods we created.