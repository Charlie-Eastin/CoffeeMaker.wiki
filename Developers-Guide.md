The developer's guide details how to setup, test, and run CoffeeMaker.

## Import CoffeeMaker into your Eclipse Workspace

If you cloned your repository on the command line, you'll need to add a reference to the repository in Eclipse by adding a local repository in the Git Repositories view.

If you cloned your repository using eGit, the repository will be listed in the Git Repositories view.

In the Git Repositories view, select the Refresh button in the top level tool bar. This will update the Eclipse view of the repositories as updated on your file system.

### To import your project:

    Right click in the Package Explorer and select Import... > Maven > Existing Maven Projects.
    Browse to your repository location
    Select /CoffeeMaker/pom.xml
    Click Finish

Give your project time to build. If you happen to experience issues with your project building, try to shut down Eclipse, delete the .m2 directory in your user directory, and restart Eclipse with Maven.

There's a properties file that need to be set up for CoffeeMaker to talk with the SQL database via your account. Copy Coffeemaker/src/main/resources/application.yml.template to Coffeemaker/src/main/resources/application.yml and add in your database credentials (password). Renaming the application.yml file to anything else will mean that it will not get caught by gitignore and you will expose your credentials to the public, a glaring security issue. If you or anyone on the team accidentally uploads their credentials, remove them from the repository as soon as possible.


