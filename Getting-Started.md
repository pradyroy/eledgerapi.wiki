# Prerequisites

You are going to need :
* Knowledge of Java
* [Building SpringBoot Maven Project ](https://www.javatpoint.com/spring-maven-project)
* SQL commands
* [SpringToolSuite](https://spring.io/tools) (Eclipse based IDE used to develop spring applications)
* MariaDB for Database (We have used the [docker image of MariaDB](https://hub.docker.com/_/mariadb/) for this project.)
***
# Using this project

To use this project, simply clone the project to your local directory. To clone this project, you can :

1. **Git** on your Command Line Interface or Terminal and clone this repository using the command -
`git clone https://github.com/royforge/eledgerapi.git`

2. From Github.com, Clone or Download the project from GitHub. This is the [Project link](https://github.com/royforge/eledgerapi/).

## Running the project

* To run this project, open your [SpringToolSuite](https://spring.io/tools) IDE 
* Open the cloned directory as a module in the IDE and its sub-modules.
![Project Explorer](https://github.com/royforge/eledgerapi/blob/Wiki-Images/Wiki-Images/PExp.png)
* The module contains 3 sub-modules:
   1. **Api** : It contains all the APIs for wallets and transactions. (Working on port 8080)
   2. **bddTest** : Module for testing.
   3. **ConnectionService** : Module for connecting the Api module with the [User Management Service](https://github.com/arpitgoyal43/EledgerUser/tree/edevelop) (having APIs for User Management with Lenders and Customers)

* Run the **Api** module as a SpringBoot Application
* To run different APIs, either use the browser or a API development platform like **Postman**. The base URL : ` http://localhost:8080`
* This project is also using an API documentation tool **Swagger** which list all the APIs of the application in a single URL. To use swagger for reviewing all the APIs the URL is : `http://localhost:8080/swagger-ui.html#/`


Now you are ready to use this App and its APIs.

 
