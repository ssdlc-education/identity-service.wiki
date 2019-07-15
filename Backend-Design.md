The backend code is located in directory `backend`.  
# File Structure
## `src/main/resources/api.yaml`
We use [OpenAPI](https://swagger.io/specification/) to define the data structure the API interface.  
The OpenAPI configuration file is located at [api.yml](../backend/src/main/resources/api.yaml).  
You can copy-and-paste the file to [Swagger Editor](https://editor.swagger.io/) to see the rendered UI.  

OpenApi can automatically generate the skeleton code for the API interface at 
`backend/target/generated-sources/openapi/src/gen/java/main`.
The code will be generated again when you run `mvn package`.  
Or, you can only generate code with `mvn generate-sources`.  

## `pom.xml`
A Project Object Model or POM is the fundamental unit of work in Maven.  
It is an XML file that contains information about the project and configuration details used by Maven to build 
the project. It contains default values for most projects.  
Examples for this is the build directory, which is `target`; the source directory, which is `src/main/java`; 
the test source directory, which is `src/test/java`; and so on.  

## `src/`
This project tries to conform to the standard directory layout of a Maven project as much as possible, as shown 
in the following:

Directory               | Content
----------------------- | -------------------------------
`src/main/java`         | Application/Library sources 
`src/main/resources`    | Application/Library resources
`src/main/webapp`       | Web application sources
`src/test/java`         | Test sources

You can generate the html for javadoc using the command below:
```
docker-compose exec identity-backend mvn javadoc:javadoc
```
Open `backend/target/site/apidocs/index.html` in your browser to see the pages.  

## `src/main/resources/mybatis-config.xml`
It's the configuration for [MyBatis](http://www.mybatis.org/mybatis-3/).  
It maps java classes to the DB rows and SQL operations.  

## `src/main/resources/mybatis-mappers/`
This directory contains the MyBatis mappers configuration files.  

### `src/main/webapp` 
This directory contains the web.xml that entails servlet definitions. In our project we use Jersey Servlet container.
