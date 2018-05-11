[@Marek]

### Brief Description
As of now, this Academic Project is early development phase. Since, this application is directed to medium organisations, basic assumption is the on the customer side there will be a technical resource able to follow this installation manual.

### Prerequisites
* Java JDK with at least 1.8.0.171
* MySQL database, with clean fresh schema and user with proper CRUD grants

### Installation guide
#### Database Connection
* Go to the application.properties and comment whole H2 configuration section
* Enable MySQL connection by UNCOMMENTING MySQL configuration section
* Make sure that username and password are set correctly (check corresponding properties)