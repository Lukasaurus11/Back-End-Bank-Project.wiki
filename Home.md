### 1. Introduction
This is the back end of the IE Bank system. The back end supports five different commands; it supports to get the information relating a user, supports the creation of a user, the query for a specific user via their account id, the ability to update the information relating to an account based on their account id, as well as the ability to delete a account via their account id. With this project, we are not only implementing this functionality, but also adding a country field to the account, to have even more information about them.

### 2. Constrains
* The back end of the project is designed inside of a Flask application, which entails the project being Python based.
* The project is set to use an PostgreSQL database.
* The project is to be delivered on (date here)

### 3. General System Description
#### 3.1 System
The system was built using a Flask web framework, which is used to handle the logins to the system, as well as the as giving us the ability to send different requests to the system, depending on what we want to do specifically. On top of this, the system uses several libraries to enhance its capabilities, such as Flask, Flask-Cors, Flask-SQLAlchemy, psycopg2, python-dotenv, SQLAlchemy, pytest, and pytest-cov, as seen in the requirements.txt file

#### 3.2 System Architecture design
The system itself follows a modular architecture, following the principles of RESTful API design. It has four main components;
* Flask Application; It is the main component of the back end system, being able to handle HTTP requests.
* Database; The database of the project is a PostgreSQL database, which is then interacted with via the Flask-SQLAchemy via the psycopg2 library. This is what allows our data to be persistent once stored.
* Configuration; we use the python-dotenv, which allows the system to load environment variables, settings and secrets.
* Testing; For testing the system uses the pytest framework. This allows us to do unit testing. With the pytest-cov framework we also  get coverage analysis for insightful info.

#### 3.3 Release strategy & environments design
* Development Environment;
* User Acceptance Environment;

### 4. Functional requirements
* The system supports the addition of new users to the system
* The system supports to query for a specific user given its UID
* The system supports the update of a specific user given its UID
* The system supports the deletion of a specific user from the system given its UID

### 5. Interface requirements
The system supports two interfaces; one for the system administrator and one for the user. The interface for the user allows them to just see their account. The administrator interface allows him to see all of the account in the system, as well as allowing them to modify them or delete them as necessary.

### 6. Non-functional requirements
### 6.1 System maintenance and support
The maintenance of the system will consist in bug fixing any problems that be discovered when the system will be deployed. As for the support the application will be supported to add any new features as requested.

### 7. Software modelling
7.1 Use Case and Sequential model
7.2 Class model
7.3 Database modelling
8. Software Quality Assurance (SQA) requirements
8.1 Test plan