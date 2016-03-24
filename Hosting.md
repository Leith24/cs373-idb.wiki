# Setting Up The Rackspace Server  

  The website is hosted through Carina using Docker Clusters. Information to set up the clusters was provided through tutorials located [here](https://getcarina.com/docs/tutorials/create-connect-cluster/#quickstart-terminal).

# Creating the Cluster

 -  By going to [Carina] (getcarina.com) you can create an account for free.  
 -  Once you have an account created, you can navigate to your dashboard to see a list of your clusters.  
 -  Click inside the dotted box labelled "Add Cluster..." to create a new cluster and give it a name of your choosing.
    -  Note: The [tutorial] (https://getcarina.com/docs/tutorials/create-connect-cluster/#quickstart-terminal) mentions enabling autoscaling.
 -  Wait for the cluster to build and then click the "Get access" button. You will be able to download a .zip of your cluster  
 - Depending on the OS you are running, you will have various commands. For our set-up, we ran:  

    `$ cd Downloads/mycluster`  
    `$ source docker.env`    
    `$ export DOCKER_CERT_PATH=$(echo $DOCKER_CERT_PATH | sed 's#\/##1' | sed 's#\/#:\/#1')`  
 -  From here, you can run `docker info` to display all the information about your new cluster  

# Building the App

 -  Before attempting to build anything, source the environment to be sure it is correct 
   -  Note: This is the `source docker.env` command that is ran during the cluster creation tutorial
 - Run `docker login` and enter in your log in information that was created as a prerequisite through [Docker] (hub.docker.com)
 - Once you are logged in, you can run : 
    `docker build -t ${DOCKER_HUB_USERNAME}/${IMAGE_NAME} ${image}` 
   for every image you want pushed to docker.
 - Once the images are built, run: 
    `docker push ${DOCKER_HUB_USERNAME}/${IMAGE_NAME}`
   for every image that needs to be pushed.

# Deployment 

 - One crucial element not mentioned in the [tutorial] (https://getcarina.com/docs/tutorials/develop-a-python-web-application/) is the docker-compose.yml files. Be sure that the "docker-compose-prod.yml" file looks similar to [this one] (https://github.com/Leith24/cs373-idb/blob/dev/docker-compose-prod.yml)
 - Once the docker files are customized to the app ready fro deployment, run : 
     `docker-compose --file docker-compose-prod.yml up -d`
   to deploy the app to your cluster.

# Hosting

We got www.meteorite-landings.me through [Namecheap] (https://www.namecheap.com/).
- After registering a domain name, navigate to the dashboard to select the domain and got to `Manage`. 
- Navigate to Advanced DNS and add an A record with the host `www.` and then set the IP to be the IP that is given when 
   `docker port [app name lb] 80`  
  is ran.

 - Finally, test the the domain name given to use the app.