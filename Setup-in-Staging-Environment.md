* Checkout the code from https://github.com/uasg/uac-crawler.git
* Create a database “uac” on mysql database. If we want to create database with any other name, we can create it. Then we must update the database name in application.properties file to the property name “spring.datasource.url”.  
   
  Query: create database uac  
  
* Create a user in mysql  database(say user name: myuser, password: mypassword).  

  Query: create user ‘myuser’@’localhost’ identified by ‘mypassword’  

* Grant all privileges on “uac” database to the above user.  

  Query: grant all on uac.* to ‘myuser’@’localhost’  
  Query: flush privileges  

* Run maven install and generate the jar file “web-crawler-1.0-SNAPSHOT.jar”  
* Keep the jar file at some location in the local machine  
* Run the following command to launch the UAR Crawler application:  
   
  java -Dtapestry.production-mode=false -Dtapestry.secure-page=false -jar <LOCATION_OF_JAR_FILE>  
  --server.port=8085 > uar-crawler.log&  
  
* UAR application will open at http://localhost:8085/web-crawler/home  
  
  
# Deployment
  
After developing new enhancements or fixing bugs, we can deploy the new code into the environment.  
The following are the steps:  
* After all the code is developed, run maven install to generate the jar file - “web-crawler-1.0-SNAPSHOT.jar”  
* Stop the current running java spring boot application for UAR Crawler  
* Replace the old jar file with the latest jar file  
* Start the spring boot application for UAR Crawler using the below command:  
  
  java -Dtapestry.production-mode=false -Dtapestry.secure-page=false -jar <LOCATION_OF_JAR_FILE>  
  --server.port=8085  > uar-crawler.log&


