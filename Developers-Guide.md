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


