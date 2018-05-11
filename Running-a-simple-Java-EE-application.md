
For the first steps we will try to run a small example where the user can send "Tweets" to a database.

Clone the project "xxxxx" (small tweet example) in the workspace.
To execute this project, we will proceed both by compiling and deploying with the help of Eclipse IDE and manually.

## Eclipse IDE

In our Eclipse we need to import the project. File / import / Existing project into Workspace and we launch our project.

We need to configure GlassFish to allow us to deploy the project from Eclipse. 

In the Server tab, we will select "No servers are available. Click the link to create a new server..."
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

If no errors appear, we will have our application ready to be tested. Open the browser and go to the url: `http://localhost:8080/Dat250TweetSmall/`. We should see an empty form where we can write the Author and the Message and send it. If we try to write and send elements we will see that they are stored and displayed inmediatly. In the next image there is an example of three tweets sent.



## Manual proceeding

### Compiling the project

Our project presents a typical structure of a Java EE Aplication. The file pom.xml (Project Object Model) contains the information that Maven will use to deploy. The first step is to compile the project. For this we will open a terminal and we will navigate until our project is located.

In the example the project is located in `C:\Users\Alex\Documents\Dat250TweetSmall`. Once we are in such path in our terminal, we will run the next command to build the project and to generate the `.war` file 

`$  mvn package` 

If the compilation success we should see:

mvnpackage screen

In the folder `target` inside our current project, a `Dat250TweetSmall.war` file should have been created.
This is the file that we will deploy in our GlassFish server.

### Deploying the project

Before deploying our project, we need to previously start both the application and the database servers.
In another terminal, we will navigate to `C:\glassfish4\bin`.

For starting the server application we will run the command:

`$  asadmin start-domain` 

startdomain screen

To be sure that nothing is deployed already we will check with the command:

`$  asadmin list-applications` 

The result should be:

> Nothing to list.

> No applications are deployed to this target server.

> Command list-applications executed successfully.

If some project is listed, we will run

`$ asadmin undeploy project_name

We also need to start the database server before deploying our project. For that we will run:

`$  asadmin start-database` 

The last outputs in the terminal should contain:

> Starting database in the background.

> Log redirected to C:\glassfish4\glassfish\databases\derby.log.

> Command start-database executed successfully.

Now we can proceed with the deployment. For it we need to specify where our .war file is. In the next command it is shown with the case we are showing:

`$ asadmin deploy C:\Users\Alex\Documents\Dat250TweetSmall\target\Dat250TweetSmall.war`

> Application deployed with name Dat250TweetSmall.

> Command deploy executed successfully.

Now our project is deployed and ready to be used. Following the same proceeding explained at the end of the Eclipse IDE section, we will be able to interact with the application going to the URL in our browser.

