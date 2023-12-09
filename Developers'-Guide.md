# Developers' Guide
---
The developers' guide details how to set up, test, and run the CoffeeMaker Application.

## Import CoffeeMaker into Eclipse System

If you cloned your OBP repository on the command line, you'll need to add a reference to the repository in Eclipse by adding a local repository in the Git Repositories view.

If you cloned your OBP repository using eGit, the repository will be listed in the Git Repositories view. 
 
In the Git Repositories view, select the Refresh button in the top-level toolbar. This will update the Eclipse view of the repositories as updated on your file system. 
  
To import your project do the following:
- Right-click in the Package Explorer and select Import
- Open the arrow next to Maven and select Existing Maven Projects
- Browse to the clone copy of your repository in your file system
- Select /CoffeeMaker/application.yml 
- Click Finish

Give your workspace time to build. If you run into any issues when building your project try deleting the directory on your local setup, shutting down Eclipse, and restarting Eclipse with a fresh Maven setup. Follow the instructions above to reclone your local directory and run the project again. 

## CoffeeMaker Properties 
  There are multiple configuration files that are necessary to run the CoffeeMaker application to correctly interact with your database. These files include configuration for Spring, which manages the application, and Hibernate, which connects to the database. 
   * Copy src/main/resources/application.yml.template to 
   * src/main/resources/application.yml and update line 6 with your database credentials. (If needed) **Do not rename this file or you will break the project's gitignore from running.**

## Running CoffeeMaker on Tomcat

To run the CoffeeMaker application
1. Right-click on the CoffeeMaker project and select **Run As > Java Application**
2. In your browser, enter localhost:8080 in the browser.

## Creating a new user
A user is required to access the beverage list and create an order for pickup. Once CoffeeMaker launches click "Create Account" on the login screen. Enter a "Username" and "Password" for authentication. Click the "Submit" button on the screen.

## Running Tests
All tests are located in the src/test/java source folder and the edu.ncsu.csc.CoffeeMaker.api and edu.ncsu.csc.CoffeeMaker.unit package. 

To run a selected package's tests:
1. Right-click on a package and 
2. Select **Run As -> JUnit Test** 
<br>

To run all unit tests: 
1. Right-click on a package and 
2. Select **CoffeeMaker -> Run As -> JUnit Test** 

Note: If you happen to encounter any errors, first drop your CoffeeMaker schema in your database, relaunch Eclipse and run the tests again.


## Running CheckStyle 

The CoffeeMaker Application is set up with the CSC Checkstyle configuration located in the src/test/resources/reporting/csc_checkstyle.xml.

## Run Maven Build
Maven has been set up to run locally under CoffeeMaker/pom.xml to confirm the build results on Github Actions. Our goals are clean test results for Checkstyle, Test Report, and build CoffeeMaker.

## Github
After finishing the initial configuration and your CoffeeMaker application is working locally, one team member should push the project to GitHub and ensure the project structure is correct. 

## Sharing Project
After the project is pushed to Github, the other team member should clone the repository and import the CoffeeMaker to their workspace following the instructions starting with "Import CoffeeMaker into Eclipse System". The other team members must import as a Maven project and set up your database properties in MySQL.

## CoffeeMaker REST API Information
When developing API endpoints for CoffeeMaker, it is important to ensure that the object you intend to manipulate is there. To see a list of our applications API please visit [REST API](https://github.ncsu.edu/engr-csc326-fall2023/csc326-OBP-204-1/wiki/REST-API)

## Test Naming Conventions
All unit tests must contain **Test**, either preceding or following their unique names. For example "TestRecipe" and "ApiRecipeTest". This is to ensure unit tests will run via the surefire plugin. 

