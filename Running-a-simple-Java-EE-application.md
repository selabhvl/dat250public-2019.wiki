
Below we will compile and deploy a small example of a Java EE application where a user can enter tweets in a web application and the tweets are stored in a database.

The code for the tweeet application example is contained in the [DAT250 repository](https://github.com/selabhvl/dat250public/tree/master/Dat250TweetSimple).

Below you learn how to compile and deploy the project using Maven and using the Eclipse IDE.

### Maven

Our project has the typical structure of a Java EE Application. The file `pom.xml` (Project Object Model) contains the information that Maven uses to compile and deploy the application. Below, we assume that the project is located in `C:\Users\Alex\Documents\Dat250TweetSimple` and you will have to adapt the commands to where you have cloned the DAT250 repository.

#### Compiling

The first step is to compile the project.

1. Open a command prompt/terminal and navigate to the folder where the pom.xml file is located.

2. Run the maven command to compile and generate the `.war` file for the application:

  `$  mvn install`

If the compilation succeeds you should see an output similar to

![There was an error with the image](https://i.imgur.com/dqw5QgN.png "Mvn install")

and in `target` folder inside our current project, a `Dat250TweetSimple.war` file should have been created. This is the file that we will deploy to the GlassFish application server.

#### Deploying

Before deploying the application both the application and the database server need to be started.  

1. Navigate to `C:\glassfish5\bin` and start the server by executing the command:

   `$  asadmin start-domain`

![There was an error with the image](https://i.imgur.com/deQZcr2.png "Start domain")

2. Check that no applications are currently deployed using the command:

`$  asadmin list-applications`

The output should be similar to

```
Nothing to list.
No applications are deployed to this target server.
Command list-applications executed successfully.
```

3. If some application is listed run

`$ asadmin undeploy project_name`

4. Start the database server by running

`$  asadmin start-database`

The output in the terminal should contain

```
Starting database in the background.
Log redirected to C:\glassfish5\glassfish\databases\derby.log.
Command start-database executed successfully.
```
5. Deploy the application using

`$ asadmin deploy C:\Users\Alex\Documents\Dat250TweetSimple\target\Dat250TweetSimple.war`

```
Application deployed with name Dat250TweetSimple.
Command deploy executed successfully.
```

If no errors occur, the application is ready to be tested by opening a browser at  http://localhost:8080/Dat250TweetSimple/.

The result should be an empty form where you can write the *Author* and the *Message* and a button that can be used to publish the tweet. Try sending a couple of tweets. The figure below show the result of sending three tweets.

![There was an error with the image](https://i.imgur.com/y0LFJk9.png "Example three tweets")

#### Undeploying

To undeploy the application run the command:

`$ asadmin undeploy Dat250TweetSimple`

```
Command undeploy executed successfully.
```

If we list the applications deployed with the command showed above (asadmin list-applications), the application should have been successfully undeployed.

Finally, we can shutdown the database and the server by running

`$ asadmin stop-database`

```
Mon Jun 04 15:47:23 CEST 2018 : Conexi¾n obtenida para el host: 0.0.0.0, n·mero de puerto 1527.
Mon Jun 04 15:47:24 CEST 2018 : Servidor de red Apache Derby: cierre de 10.10.2.0 - (1582446)
Command stop-database executed successfully.
```

`$ asadmin stop-domain`

```
Waiting for the domain to stop .
Command stop-domain executed successfully.
```

### Eclipse IDE

To compile and deploy the application using Eclipse first import the application project into Eclipse using *File > Import... > Existing project into Workspace* and choose *Project > Clean...*.

Next, the GlassFish application server needs to be configured to deploy the application from Eclipse.

Note that if you encounter problem installing the GlassFish Tools in Eclipse following the next steps, then goto `Help > Install New Software...` and add the glassfish update site: http://download.eclipse.org/glassfish-tools/1.0.0/repository and install the GlassFish tool this way.

1. Activate the *Server* tab by going to *Window > Show View > Other... > Server > Servers* or *Window > Show View > Server*.
2. Select *No servers are available. Click the link to create a new server...*,
*Oracle / GlassFish Tools* and *Next* (this could take some time), accept the terms and *Finish*. It may take some time to finish the installation of GlassFish tools, check the Progress tab.
3. Restart Eclipse to apply the installation.
4. Select *Window > Show View > Other... > Server > Server* and *No servers are available*. Click the link to *create a new server...* and select *GlassFish / Glassfish*.
5.  For the server's host name and the server name use the default values.
6. Select *Next* and specify where Glassfish and JDK are located. In this example the URLs are

```
GlassFish: C:\glassfish5
JDK: C:\Program Files\Java\jdk1.8.0_161
```

7. Press *Next*, and leave the fields with the default configuration, except the checkbox *Use JAR archives for deployment* that needs to be marked.
8. Press *Finish* and GlassFish is ready.

Before deploying the simple tweet application, we need to run the database server

`$  asadmin start-database`

The output should be similar to

```
Starting database in the background.
Log redirected to C:\glassfish5\glassfish\databases\derby.log.
Command start-database executed successfully.
```

9. Back in Eclipse, go to the created *Server* tab, right click, *Add and Remove*, add the application project and select *Finish*

10. Right click again in the server tab ans select *Start*.

Similarly as done in the end of the Maven section, we can open the browser and go to the url: http://localhost:8080/Dat250TweetSimple/. If the database has not been removed we should see the tweets that we previously created.
