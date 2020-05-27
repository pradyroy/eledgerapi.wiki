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

![Swagger Api home](https://github.com/royforge/eledgerapi/blob/Wiki-Images/Wiki-Images/SwaggerHome.png)

![List of APIs](https://github.com/royforge/eledgerapi/blob/Wiki-Images/Wiki-Images/SwaggerAPIs.png)

Now you are ready to use this App and its APIs.
