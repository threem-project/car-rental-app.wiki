[@Marek]

### Brief Description
As of now, this Academic Project is early development phase. Since, this application is directed to medium organisations, basic assumption is the on the customer side there will be a technical resource able to follow this installation manual.

### Prerequisites
* Java JDK with at least 1.8.0.171
* MySQL database, with clean fresh schema and user with proper CRUD grants

### Installation guide
#### Database
* Prepare MySQL DB and create user granted for CRUD operations for this DB
* Go to the application.properties and comment whole H2 configuration section
* Enable MySQL connection by UNCOMMENTING MySQL configuration section
* Set proper db url for connection
* Make sure that username and password are set correctly (check corresponding properties)

#### Initialization
* Run application
* If connection with DB works, application will start and all db tables will be created correctly
* Open web browser and navigate to the http://localhost:8080/install and send proper JSON (for details, use swagger explanation of this endpoint on http://localhost:8080/documentation
* DB will be initialized and application is ready for usage and customer configuration