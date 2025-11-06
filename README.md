# Campus Management Application

## Description of project
This project aims to provide a room reservation program for the buildings in TU Delft, but it is also configurable to be used in any other facility.
The project consists of two parts: the server running on Spring boot, in which a connection is made to a database running MYSQL;
and the client, which provides interactivity and easy connection to the server for the user, with JavaFX.
The user functionality is also implemented, with the users being able to log in, reserve rooms, food and bikes;
and the admin user can use all the CRUD functions.

The project supports implementation for rooms, buildings, reservations, users, facilities and bookings. In addition, these values also can be updated, deleted, or created; as well as be filtered by the user depending on the parameters that they input.

## How to run it
To run the program, the user first needs to set up a MYSQL database.
* Makefile (recommended): `make db_start`
* Docker: ```docker run -d -p 3306:3306 -e MYSQL_ROOT_PASSWORD=pwd -e MYSQL_DATABASE=oopp -v `pwd`/data:/var/lib/mysql --rm --name oopp-db mysql:latest```
* Local MySQL (not recommended): [mac](https://duckduckgo.com/?q=mysql+mac) | [linux](https://duckduckgo.com/?q=mysql+linux) | [windows](https://duckduckgo.com/?q=mysql+windows)  . 

If the Makefile/Docker is changed or not used, make sure to place the correct information in the `application.properties` inside of server

`/server/src/main/resources/application.properties`

Start the server, and after `Seeding complete` shows, start the client


## Acknowledgements
This application was developed for the course Object-Oriented Programming Project at TU Delft.
It was developed together with Sven van den Berg, Halvard Mørstad, Shirley Li, Alexandru Toader, Chuckyin Sin, and Alp Cicimen.
