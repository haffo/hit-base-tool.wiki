Welcome to the hit-base-tool wiki!

# Overview
The hit-base tool is the foundational tool for the MU-3 ONC 2015 Certification Program Validation Suites. The base tool is configurable and domain independent. The base tool is composed of multiple packages:
1. hit-base-service
2. hit-base-web

## hit-base-service
This is the service layer of the base-tool. It contains services only specific to the base-tool. Here we can put specific validation plugin shared across MU-3 tools independently to the domain implementation (eRx,HL7) etc...

## hit-base-web
This contains the rest api of the tool.

# How to set up the project ?
The tool is created using the following technologies:

### Server Side
* Spring 4 
* Hibernate 
* H2 DB
* Maven for build and dependency management 

### Client Side:
* Angular JS
* Bower 
* Grunt 
* Twitter Bootstrap

# How to configure ?
The base tool in itself is domain independent and is using maven to manage its build and dependencies. To configure the base the domain developer must:
1. Fork the hit-base-tool repository 
2. Create a separate domain specific package
3- Update the forked repository pom file to include the new package as a dependency.

# How to set build project ?
## Client Side
1. Install nodejs: https://nodejs.org/
2. Install grunt and grunt-cli: http://gruntjs.com/getting-started 
3. Navigate to hit-base-tool/hit-base-web/client
4. Run `npm install`
5. Run `bower install`
6. Run `grunt build`. This will build the client and export to hit-base-tool/hit-base-web/webapps/

## Server Side
1. mvn install all the dependencies of the project
2. Go to hit-base-tool root directory and run `mvn clean install` to generate the war file 



