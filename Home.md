## 1. Introduction
This is the SRS for the IE Bank System. The software supports five different commands; it supports to get the information relating a user, supports the creation of a user, the query for a specific user via their account id, the ability to update the information relating to an account based on their account id, as well as the ability to delete a account via their account id. With this project, we are not only implementing this functionality, but also adding a country field to the account, to have even more information about them.

On top of this the project now supports a User Acceptance Testing (or UAT) Environment. This environment refers to a replica of the production environment for testing new features, before something goes directly into production. The backend also supports application monitoring with Azure App Monitor, checking for each API call. This is implements top keep track of application performance, giving up insight to scale the app if necessary, based on user activity. Finally the application also supports the use of GitHub workflows for version control. This is implemented for more efficient deployment.

## 2. Constrains
* The back end of the project is designed inside of a Flask application, which entails the project being Python based.
* The project is set to use an PostgreSQL database.
* The project is to be delivered on October 15th 2023 at 11:59pm
* The project is set to exist inside of an Azure resource group, having to adhere to the budget constraints it has.

## 3. General System Description
### 3.1 System
The system was built using a Flask web framework, which is used to handle the logins to the system, as well as the as giving us the ability to send different requests to the system, depending on what we want to do specifically. On top of this, the system uses several libraries to enhance its capabilities, such as Flask, Flask-Cors, Flask-SQLAlchemy, psycopg2, python-dotenv, SQLAlchemy, pytest, pytest-cov, and appinsights as seen in the requirements.txt file

To store the data the system uses a PostgreSQL database, which provides an all persistent data store, which allows us to store the users name, account number, balance, country, id, the account status as well as the date when the account was created.

### 3.2 System Architecture design
The system itself follows a modular architecture, following the principles of RESTful API design. It has four main components;
* Flask Application; It is the main component of the back end system, being able to handle HTTP requests.
* Database; The database of the project is a PostgreSQL database, which is then interacted with via the Flask-SQLAchemy via the psycopg2 library. This is what allows our data to be persistent once stored.
* Configuration; we use the python-dotenv, which allows the system to load environment variables, settings and secrets.
* Testing; For testing the system uses the pytest framework. This allows us to do unit testing. With the pytest-cov framework we also  get coverage analysis for insightful info.

### 3.3 Release strategy & environments design
#### Release Strategy:
The application follows a CI/CD (Continuous Integration / Continuous Deployment) model, all using GitHub actions. This facilitates the process of having the most updated resources be deployed to the Azure cloud, since any code changes that are pushed will also update the azure resources. There are 3 main points for the release strategy;
1. Development phase: Code is developed, implementing new features, creating new branches for their work, which are then submitted via a pull request.
2. Code Review: For the code to pass to the next stage there is a pull request review so that all of the changes are accepted by a verified user, as well as the code having to go through different automated tests.
3. Deployment: The workflows are built so that any changes made in the different branches are then merged to the main branch, and are then deployed to the Azure Cloud.

#### Environments:
* Local Environment: The purpose its for developing different features locally.
* Development Environment: The purpose is to deploy code to cloud in a restricted size.
* User Acceptance Environment: The purpose is to test the application on a production-like level without it reaching actual users. One of the key differentiators is that it uses more powerful Azure resources than the Development Environment.

## 4. Functional requirements
### Current Features
* The system supports the addition of new users to the system.
* The system supports to query for a specific user given its UID.
* The system supports the update of a specific user given its UID.
* The system supports the deletion of a specific user from the system given its UID.

### New Features
* The addition of a Home Page greeting the users upon loading up the site.
* A country field parameter added to all of the accounts.

### Sources of Inputs
* User Inputs: The User Inputs are made through forms on the website, being them for accessing a webpage, creating a user, or editing an existing user name.
* API Calls: Backend API endpoints to interact with the database.

### Input Validation
1. Account Fields: 
    * Account creation: the name, currency and country fields all have to be filled, with the currency field only accepting $ or € as valid inputs for the account to be created
    * Account edit: When editing an account username, the name has to have a minimum length of one character for the update to go through.
2. HTTP Requests:
    * The system only accepts GET, POST, PUT and DELETE requests, each of them linked with a different functionality.

### Processing Requirements
   * Database Operations: The PostgreSQL database will handle operations of read, create, update and delete for the different actions in relation to the users.
   * Error Handling: Proper error messages should be displayed as necessary when an operation fails to complete.

### Outputs
   * Account Information: Corresponding account information will be displayed as requested.
   * Error Messages: Corresponding error messages will be displayed as necessary.

## 5. Interface requirements
### Main Interfaces
1. Web User Interface
    * Primary interface for the users to interact with the application. Built using Vue, and styled using CSS. Allows the user to the different information about the different accounts.
2. RESTful API
    * The backend API serves are the bridge between the backend and the frontend to gather all the necessary information. The APIs are in charge of handling the different requests and responses for the different functionalities when dealing with accounts, all done through Flask, and SQLAlchemy.
3. Database Interface
    * The backend interacts directly with the PostgreSQL database directly to perform the read, update, create and delete operations mentioned before.
4. Azure Cloud Interface
    * All of the resources that the application needs to work are hosted directly in Azure, which then allow us to manage them as necessary via the Azure CLI or the Azure portal itself.
5. GitHub Interface
    * All of the corresponding code to work on the application is hosted in GitHub, divided into three different repositories, all properly named with the part they host. On top of this it provides us with version control, code reviews and automated deployment via the GitHub Workflows, under the actions tab.

## 6. Non-functional requirements
### 6.1 System maintenance and support
#### Maintenance Requirements
1. Regular Updates: Throughout the development of the newly different requirements, the system will undergo different maintenances on the different repositories to ensure functionalities and compatibility on the different components of the application.
2. Monitoring: Thanks to the use of Azure Application Insights and Azure Monitor, there will be real-time monitoring for the application, notifying the user based on different thresholds about different factors, such as website traffic. 

#### Support Requirements
1. Documentation: Comprehensive documentation is provided and maintained to provide clear instructions on how to start developing the add on external environments, and well with functionality problems.

## 7. Software modelling
### 7.1 Use Case and Sequential model
#### Access to the Home Page:
| **Attribute** | **Description** |
| ------------- | --------------- |
| Use Case | Title |
| Summary | Text |
| Basic Flow | 1. |
| Postconditions | The user sees the homepage |


7.2 Class model
7.3 Database modelling
8. Software Quality Assurance (SQA) requirements
8.1 Test plan