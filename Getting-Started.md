Instructions on how to get the project up and running for local development.  
All commands written are to be run from the project root.  

### **Prerequisites**
---
- java
- maven
- node
- yarn
- docker
- docker-compose

The project is built with maven and yarn.  
Java version 17 is required, if using sdkman run `sdk env` to set the correct java version.  
The project contains a docker-compose file that can is used to start a postgres database.  

### **Installing dependencies**
---
Backend dependencies are installed by running  
`mvn clean install` 

If install is failing due to test failures, run  
`mvn clean install -DskipTests=true`  

Frontend dependencies are installed by running  
`cd extensions/tasks-parent/tasks-ui`  
`yarn install`  

### **Running the app**
---
Backend and frontend are found in tasks-parent.  
Before running the application, make sure the database is running.  

**Running the database:**   
`docker-compose -f doc/tasks-docker-db.yml up -d`

**Running the backend:**  
`cd extensions/tasks-parent/quarkus-dev-app`    
`mvn compile quarkus:dev`

**Running the frontend:**  
`cd extensions/tasks-parent/tasks-ui`  
`yarn start`


### **Database info**  
---

The database is a postgres database running in a docker container.  
Adminer is a web ui for managing the database that is also running in a docker container.  
It can be accessed at http://localhost:8091/  
Connection details:  
- host: localhost
- port: 32788
- database: tasks_db
- user: postgres
- password: postgres

The database can be populated with sample data:  
http://localhost:8080/q/tasks/api/demo/populate/1000

Drop order for database tables:

nested_10_refs  
nested_10_tags  
nested_10_commits  
nested_10_treeitems  
nested_10_trees  
nested_10_blobs  
repos