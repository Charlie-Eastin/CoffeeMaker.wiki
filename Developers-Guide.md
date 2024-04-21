The developer's guide details how to setup, test, and run CoffeeMaker.

## Importing CoffeeMaker into your Eclipse Workspace

If you cloned your repository on the command line, you'll need to add a reference to the repository in Eclipse by adding a local repository in the Git Repositories view.

If you cloned your repository using eGit, the repository will be listed in the Git Repositories view.

In the Git Repositories view, select the Refresh button in the top level tool bar. This will update the Eclipse view of the repositories as updated on your file system.

### To import CoffeeMaker

    Right click in the Package Explorer and select Import... > Maven > Existing Maven Projects.
    Browse to your repository location
    Select /CoffeeMaker/pom.xml
    Click Finish

Give your project time to build. If you happen to experience issues with your project building, try to shut down Eclipse, delete the .m2 directory in your user directory, and restart Eclipse with Maven. Once the project is done importing, you should see the correct repository name next to CoffeeMaker.

There's a properties file that need to be set up for CoffeeMaker to talk with the SQL database via your account. Copy Coffeemaker/src/main/resources/application.yml.template to Coffeemaker/src/main/resources/application.yml and add in your database credentials (password). Renaming the application.yml file to anything else will mean that it will not get caught by gitignore and you will expose your credentials to the public, a glaring security issue. If you or anyone on the team accidentally uploads their credentials, remove them from the repository as soon as possible.

## To run CoffeeMaker
1. Open Eclipse and locate the CoffeeMaker in the package manager
2. Right click on CoffeeMaker and click on the "Run As" button in the ui displayed after right clicking
3. Select "Java Application" from the window opened by the "Run As" button
4. The "Select Java Application" window should now be visible, locate and select the "CoffeeMakerApplication - edu.ncsu.csc.CoffeeMaker" option then press the "OK" button to run CoffeeMaker as a Java application.
5. In your web browser, enter "http://localhost:8080/" in the search bar and search

### Error flows when trying to run
if prompted that coffeemaker was compiled or ran with a newer version of Java, make sure to update the version you are using in order to compile correctly.

if you suddenly get WebSecurityConfig import errors then try making sure your pom file wasn't changed. If it was, see if reverting it to it's previous form fixes the WebSecurityConfig errors.

If tests seem to fail for reasons pertaining to your data and/or data storage from previous testing, drop your database (through MySQL Workbench or similar) and rerun. Running all of the tests will obviously take the most time and individual will take the least.

If you're making a new class that is similar to a previous one but the new one's tests are failing then make sure the tags are correct on the new one by checking the old one.

## To run tests

1. (All):Run all of the tests at once by right clicking on the src/test/java folder and selecting Run As > JUnit
2. (By type): Run the tests by type by selecting each package and then selecting Run as > JUnit Test.
3. (Individual): Run individual tests by type by selecting a specific test class and then selecting Run as > JUnit Test.


## Run CheckStyle

CoffeeMaker has been set up with the CSC Checkstyle configuration in src/test/resources/reporting/csc_checkstyle.xml. The requirement for the @author tag has been removed, so you can update your local Checkstyle to use the updated configuration file in your CoffeeMaker project.

## Run Maven Build

Maven is set up to run locally so you can start testing what the build will look like on Github Actions. The goals are clean test checkstyle:checkstyle.

If you don't want to use Eclipse, you can also run CoffeeMaker in development mode directly from the command line. To run the main CoffeeMaker server, run mvn spring-boot:run. Note that to run any of these, you'll need to have Maven on your path. If you do not, instructions are available [here](https://maven.apache.org/install.html).

## Push to GitHub

After the initial configuration is complete and your CoffeeMaker is working locally, one team member should push the project to [GitHub](http://github.ncsu.edu/). Ensure that the project structure is correct and make sure your application.yml file is not in your repository. Always pull, unless the remote branch is failing, before beginning work on any part of the project to avoid losing work and merge conflicting.

## Share Project

The other team members should now clone the repository and import CoffeeMaker to their workspace by following the instructions starting with "Import CoffeeMaker into Eclipse Workspace", above. Don't forget to import as a Maven project and set up your database properties (including a application yml file if you don't have one because you won't get it thought git)!

## CoffeeMaker REST API Help
When developing API endpoints, it can be helpful to test them outside of your regular development setting to make sure you have the JSON structure right. [Postman](https://www.postman.com/) is a great tool for this that you can check out to help isolate problem from your development environment. 

## Test Naming Conventions
Local tests should contain the word "Test" like for testing a recipe it would be recipeTest or TestRecipe. Multiple words shouldn't be separated by a space or underscore but instead be capitalized to distinguish when a word starts and ends. Tests should also be located in the test file, which should be separate from the source folder that has the content that will be tested by the content of the test folder.

## User Information For Testing
While performing system testing, remember that there are different roles (either staff or customer) that will impact what you can do. No two users, regardless of their roles, should have the same login information (username and password). See the user guide for more information on what specifically users can do but for development use the following information for logging in through the spring security. The customer's username is customer and the password is password; Similar to the customer, the staff's username is staff and the password is password. For adding or removing users, edit the class called "WebSecurityConfig" in the main package of CoffeeMaker. Go there and edit the "userDetailsService" class. There you will can see how customer and staff accounts were added, just copy that for a new account and change any necessary information.