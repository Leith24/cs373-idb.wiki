# Setting Up The Rackspace Server  

  The website is hosted through Carina using Docker Clusters. Information to set up the clusters was provided through tutorials located [here](https://getcarina.com/docs/tutorials/create-connect-cluster/#quickstart-terminal).

# Creating the Cluster

 -  By going to [Carina] (getcarina.com) you can create an account for free.  
 -  Once you have an account created, you can navigate to your dashboard to see a list of your clusters.  
 -  Click inside the dotted box labelled "Add Cluster..." to create a new cluster and give it a name of your choosing.
    -  Note: The [tutorial] (https://getcarina.com/docs/tutorials/create-connect-cluster/#quickstart-terminal) mentions enabling autoscaling.
 -  Wait for the cluster to build and then click the "Get access" button. You will be able to download a .zip of your cluster  
 - Depending on the OS you are running, you will have various commands. For our set-up, we ran:  

    `$ cd Downloads/mycluster `  
    `$ source docker.env  `    
    `$ export DOCKER_CERT_PATH=$(echo $DOCKER_CERT_PATH | sed 's#\/##1' | sed 's#\/#:\/#1')`  
 -  
