# Setting the Backend

In this section we will set up the backend with the DB and the Spring Boot Application. For the moment we will disable the security and later with the Front End it will be enabled again.


# Database Maria DB

We can create our database using Docker with the following command:

`docker run --name mariadb-container -e MYSQL_ROOT_PASSWORD=1234 -e MYSQL_DATABASE=cardb -p 3306:3306 -d mariadb:latest`

It will create the container and it will run automatically as you can see:

<img width="1918" height="500" alt="imagen" src="https://github.com/user-attachments/assets/72205b1c-c408-44a3-92db-702d844cb9b3" />

Then you can enter data inside the database using a client and see it:

<img width="1918" height="500" alt="imagen" src="https://github.com/user-attachments/assets/c3c7a9ba-416b-4eec-a70e-bfa1d2eac7b7" />
 
