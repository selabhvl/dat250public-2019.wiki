### Running SQL queries in Eclipse

When we run the project, it is checked if the database is created, otherwise it takes the information from our entity classes and creates it automatically.

To inspect how our database looks like, we will go to "Window" > "Show View" > "Other..." > "Data Management" > "Data Source Explorer".

In the new window, right click in "Database Connections" and select "New".

Select "Derby", name it "Dat250TweetSimple" and press "Next".

In the picture below it is specified the next step.

Now there must be specified the Derby Client JDBC Driver.

In the Jar List tab we will navigate to our glasfish folder, and select the derby client plugin inside the lib folder:

> C:\glassfish4\javadb\lib

Note: if the Driver file is already created we can "Edit JAR/Zip" to verify the path where our derby plugin should be located.

![There was an error with the image](https://i.imgur.com/MgliPVT.png "Setting the database endpoint")

Now you need to fill the properties set in the "glassfish-resources.xml" file inside our project in the "general" tab.
The file is concretely located in "src/main/webbapp/WEB_INF/".
Picture below shows both the glassfish-resources.xml configuration and the last step to see our database.

![There was an error with the image](https://i.imgur.com/xro8T4U.png "Database properties")

Press the "Test Connection" button to verify that the properties were properly set, then "Finish".

If we navigate through the new Database displayed we will find our table Tweet and we can see/modify the properties.

The tables are located in "Dat250TweetSimple/Dat250TweetSimple/Schemas/ADMIN/Tables.

Right click in the Dat250TweetSimple (Apache Derby...) > Open SQL Scrapbook will open a window to run Derby commands.

Picture below shows the editor and the database views:

![There was an error with the image](https://i.imgur.com/kMmhVDL.png "Scrapbook and Data Source views")

In the last step we will run three commands, one to display the current values (they should be three that we added in the browser), another to add a row and the last again to show how the new element was added. After this, refreshing the browser should display the new value. The picture below shows the commands and the outputs from the Eclipse SQL Results window.

![There was an error with the image](https://i.imgur.com/5BqZHtW.png "SQL statements and outputs")

### Debugging in Eclipse

Debugging allows you to run a program interactively while watching the source code and the variables during the execution.

To debug our application right click in the GlasFish4 server (in the Servers tab) and press "Debug".
If our application is already running, we can either stop the server and debug it, or press "Restart and Debug" instead.