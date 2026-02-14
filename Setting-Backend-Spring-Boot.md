# Setting the Backend

In this section we will set up the backend with the DB and the Spring Boot Application. For the moment we will disable the security and later with the Front End it will be enabled again.


# Database Maria DB

We can create our database using Docker with the following command:

`docker run --name mariadb-container -e MYSQL_ROOT_PASSWORD=1234 -e MYSQL_DATABASE=cardb -p 3306:3306 -d mariadb:latest`

It will create the container and it will run automatically as you can see:

<img width="1918" height="500" alt="imagen" src="https://github.com/user-attachments/assets/72205b1c-c408-44a3-92db-702d844cb9b3" />

Then you can enter data inside the database using a client and see it:

<img width="1918" height="500" alt="imagen" src="https://github.com/user-attachments/assets/c3c7a9ba-416b-4eec-a70e-bfa1d2eac7b7" />
 
# Spring Boot Application

In this case we will use a Backend that is already built with the only configuration that is to disable the security in the endpoints. In that way, open the **SecurityConfig** class and do the following changes in the method **filterChain**:

<img width="1918" height="500" alt="imagen" src="https://github.com/user-attachments/assets/27c3ab6f-b4af-4149-bac3-f4bd0d5c67fe" />

The project used works with JDK 17 and Gradle. This is the configuration used in Intellij:

<img width="1406" height="600" alt="imagen" src="https://github.com/user-attachments/assets/6591bf93-373e-4517-869c-8f37fddf90d2" />

Start the Application, you will see the Window with the message of running:

<img width="1915" height="500" alt="imagen" src="https://github.com/user-attachments/assets/b01dd94c-1331-4497-8bfb-ecfacfd68638" />

Now, to validate that the backend is running access to the endpoint using Get Method:

_**http://localhost:8080/api/cars**_

You will see the following output:

<img width="861" height="500" alt="imagen" src="https://github.com/user-attachments/assets/54684c9e-ce05-4f52-86a9-1aa442e5ef6e" />


