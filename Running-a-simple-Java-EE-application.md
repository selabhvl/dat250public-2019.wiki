
For the first steps we will try to run a small example where the user can send "Tweets" to a database.

Clone the project "xxxxx" (Simple Tweet example) in the workspace.
To execute this project, we will proceed by compiling and deploying both manually (Maven) and with Eclipse IDE.

## Maven

### Compiling the project

Our project presents a typical structure of a Java EE Aplication. The file pom.xml (Project Object Model) contains the information that Maven will use to deploy. The first step is to compile the project. For this we will open a terminal and we will navigate until our project is located.

In the example the project is located in `C:\Users\Alex\Documents\Dat250TweetSimple`. Once we are in such path in our terminal, we will run the next command to build the project and to generate the `.war` file 

`$  mvn install` 

If the compilation success we should see:

![There was an error with the image](https://i.imgur.com/c2H9OVB.png "Mvn install")

In the folder "target" inside our current project, a `Dat250TweetSimple.war` file should have been created.
This is the file that we will deploy in our GlassFish server.

### Deploying the project

Before deploying our project, we need to previously start both the application and the database servers.
In another terminal, we will navigate to `C:\glassfish4\bin`.

For starting the application server we will run the command:

`$  asadmin start-domain` 

![There was an error with the image](https://i.imgur.com/dLgFX3V.png "Start domain") 

To be sure that nothing is deployed already we will check with the command:

`$  asadmin list-applications` 

The result should be:

> Nothing to list.

> No applications are deployed to this target server.

> Command list-applications executed successfully.

If some project is listed, we will run

`$ asadmin undeploy project_name`

We also need to start the database server before deploying our project. For that we will run:

`$  asadmin start-database` 

The last outputs in the terminal should contain:

> Starting database in the background.

> Log redirected to C:\glassfish4\glassfish\databases\derby.log.

> Command start-database executed successfully.

Now we can proceed with the deployment. For it we need to specify where our .war file is. In the next command it is shown with the case we are showing:

`$ asadmin deploy C:\Users\Alex\Documents\Dat250TweetSimple\target\Dat250TweetSimple.war`

> Application deployed with name Dat250TweetSimple.

> Command deploy executed successfully.

If no errors appear, we will have our application ready to be tested. Open the browser and go to the url: `http://localhost:8080/Dat250TweetSimple/`. We should see an empty form where we can write the Author and the Message and send it. If we try to write and send elements we will see that they are stored and displayed inmediatly. In the next picture there is an example of three tweets sent.

![There was an error with the image](https://i.imgur.com/y0LFJk9.png "Example three tweets")

To undeploy the application run the next command:

`$ asadmin undeploy Dat250TweetSimple`

> Command undeploy executed successfully.

If we list the applications deployed with the command showed above (asadmin list-applications), the application should have been succesfully undeployed.

Finally we can shutdown the database and the server by running:

`$ asadmin stop-database`

> Mon Jun 04 15:47:23 CEST 2018 : Conexi¾n obtenida para el host: 0.0.0.0, n·mero de puerto 1527.

> Mon Jun 04 15:47:24 CEST 2018 : Servidor de red Apache Derby: cierre de 10.10.2.0 - (1582446)

> Command stop-database executed successfully.

`$ asadmin stop-domain`
 
> Waiting for the domain to stop .

> Command stop-domain executed successfully.

## Eclipse IDE

In our Eclipse we need to import the project. File / import / Existing project into Workspace and we launch our project.

We need to configure GlassFish to allow us to deploy the project from Eclipse. 

First we need to activate the Server tab. Go to "Window" > "Show View" > "Other..." > "Server" > "Server". 

In this tab, we will select "No servers are available. Click the link to create a new server..."
Oracle / GlassFish Tools and Next (this could take some time), accept the terms and Finish (after this again could take some time to finish the installation of GlassFish tools, check the Progress tab).
We will need to restart Eclipse to apply the installation.

When the restart is done, we will press again "No servers are available. Click the link to create a new server..." and now we will select GlassFish / Glassfish. For the server's host name and the server name we can use the default names.
Going Next we will need to specify where Glassfish and JDK are located. In this example the URLs are:

> GlassFish: C:\glassfish4

> JDK: C:\Program Files\Java\jdk1.8.0_161

Press Next, and leave the fields with the default configuration, except the checkbox "Use JAR archives for deployment", that we will need to mark.

Once we press Finish, GlassFish will be ready.

Before deploying, we need to run the database server. For that we will open a terminal and navigate to the bin folder inside GlassFish, and run the command:

`$  asadmin start-database` 

The last outputs in the terminal should contain:

> Starting database in the background.

> Log redirected to C:\glassfish4\glassfish\databases\derby.log.

> Command start-database executed successfully.

Back in Eclipse, we will go to the created server, right click, Add and Remove, add our project, Finish, and right click again in the server Start.

Similarly as done in the end of the Manually section we can open the browser and go to the url: `http://localhost:8080/Dat250TweetSimple/`. If the database has not been removed we should see the tweets that we previously created. 

### Running SQL queries in Eclipse

When we run the project, it is checked if the database is created, otherwise it takes the information from our entity classes and creates it automatically.

To inspect how our database looks like, we will go to "Window" > "Show View" > "Other..." > "Data Management" > "Data Source Explorer".

In the new window, right click in "Database Connections" and select "New".

Select "Derby", name it "Dat250TweetSimple" and press "Next".

In the picture below it is specified the next step.

Now there must be specified the Derby Client JDBC Driver.

In the Jar List tab we will navigate to our glasfish folder, and select the derby client plugin inside the lib folder:

> C:\glassfish4\javadb\lib

![There was an error with the image](https://i.imgur.com/MgliPVT.png "Setting the database endpoint")

Now you need to fill the properties set in the "glassfish-resources.xml" file inside our project in the "general" tab.
Picture below shows both the glassfish-resources.xml configuration and the last step to see our database.

![There was an error with the image](https://i.imgur.com/1bsTwB9.png "Database properties")

Press the "Test Connection" button to verify that the properties were properly set, then "Finish".

If we navigate through the new Database displayed we will find our table Tweet and we can see/modify the properties.

Right click in the Dat250TweetSimple (Apache Derby...) > Open SQL Scrapbook will open a window to run Derby commands.

Picture below shows the editor and the database views:

![There was an error with the image](https://i.imgur.com/OaFN49T.png "Scrapbook and Data Source views")

In the last step we will run three commands, one to display the current values (they should be three that we added in the browser), another to add a row and the last again to show how the new element was added. After this, refreshing the browser should display the new value. The picture below shows the commands and the outputs from the Eclipse SQL Results window.

![There was an error with the image](https://i.imgur.com/tqEneiv.png "SQL statements and outputs")



