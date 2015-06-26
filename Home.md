Welcome to the hit-base-tool wiki!

# Overview
This wiki is for developer desiring to create an instance of the ONC MU-3 2015 Certification Program Validation Suites tool from the hit-base-tool.

# Tool Architecture (in progress)
The tool is developed using the following technologies:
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
2. Create a separate domain specific package (hit-hl7-v2, hit-eprescribing etc...) 
3- Update the forked repository pom file to include the new package as a dependency.

The new package must either have direct implementation of interfaces in the hit-core or must must have dependencies that have the implementation of the interfaces in the hit-core. The following interface must be implemented in the new package:

* gov.nist.hit.core.service.MessageValidator
* gov.nist.hit.core.service.ProfileParser
* gov.nist.hit.core.service.MessageParser 


### Resource bundle Configuration
Please see the example resource bundle for the structure of the resource bundle. 
The tool gets all its confiugration information from the resource bundle. The resource bundle is a maven dependency (jar) containing necessary resources. The structure of the resource bundle is as follow:

    1. About
    2. Context-based 
    3. Context-free
    4. Documentation
    5. Global
       5.1 Global/Profiles
       5.1 Global/Constraints
       5.1 Global/Tables

#### About
This folder contains the metadata information of the tool. The information are stored in the MetaData.json file with the following structure:
***

`{`
    	`"version"	: "1.0-beta",`
    	`"igVersion":"",`
    	`"name"	:"",`
		`"domain"		:"",`
		`"adminEmail"	:"",`
		`"description"	:"",`
		`"header" 	:"",`
		`"homeTitle":"Welcome",`
		`"homeContent":""`
`}`

#### Context-based 
It contains the non-global context-based artifacts such as TestPlan, TestCaseGroup, TestCase, TestStep etc...
The dependency is as follow: 

    * TestPlan
      * TestCaseGroup[0..*]
        * TestCaseGroup[0..*]
          * TestCase[1..*]
             * TestStep[1..*]
       * TestCase[0..*]
          * TestStep[1..*]

A TestPlan has a list of TestCaseGroups or TestCases. A TestCaseGroup can contain a list of TestCaseGroups or TestCases. A TestCase  must contain at least one TestStep.
 

#### Context-free 


#### Documentation

#### Global

##### Global/Profiles
##### Global/Tables
##### Global/Constraints

# How to build
## Client Side
1. Install nodejs: https://nodejs.org/
2. Install grunt and grunt-cli: http://gruntjs.com/getting-started 
3. Navigate to hit-base-tool/hit-base-web/client
4. Run `npm install`
5. Run `bower install`
6. Run `grunt build`. This will build the client and export to hit-base-tool/hit-base-web/webapps/

## Server Side
1. mvn install all the dependencies of the project
2. Go to hit-base-tool root directory and run `mvn install` to generate the war file.
