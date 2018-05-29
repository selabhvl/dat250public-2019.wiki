GlassFish is the reference implementation of Java EE and as such supports Enterprise JavaBeans, JPA, JavaServer Faces, JMS, RMI, JavaServer Pages, servlets, etc. This allows developers to create enterprise applications that are portable and scalable, and that integrate with legacy technologies. Optional components can also be installed for additional services.

Due to incompatibility with other components, we will not use the last release of GlassFish 5. We will work with GlassFish 4, and the distribution can be found in [Oracle Java EE SDK Downloads](http://www.oracle.com/technetwork/java/javaee/downloads/java-archive-downloads-eesdk-419427.html#java_ee_sdk-7u3-oth-JPR). Specifically, `Java Platform, Enterprise Edition 7 SDK Update 3`. Extract it in the folder we want to have GlassFish.


For a more comfortable usage of GlassFish, we can create a environment variable to run the command directly in our terminal, similar as we did with Java and Maven.

### Windows installation

**It is strongly recommended to decompress the GlassFish 4 file under C: directory**

In the same way we added the Java and Maven environment variables we can add our `GLASSFISH_HOME` variable by using the path `C:\glassfish4`. Also do not forget to add this variable to the Path, as `%GLASSFISH_HOME%\bin`. Pictures below show how to add the environment variable.

![There was an error with the image](https://i.imgur.com/Wsm3IrC.png "Creating Glasfish system variable")

![There was an error with the image](https://i.imgur.com/OfMrCJG.png "Adding to the PATH")


### Unix distributions

**It is strongly recommended to decompress the GlassFish 4 file under `/opt` directory**

To add the environment variable type:

`$  export PATH=/opt/glassfish4/bin:$PATH`

To update the current session:

`$  source ~/.profile`

or

`$  source ~/.bashrc`

Now GlassFish should be properly configured and we should be able to run commands.

### Check installation

To run a server in GlassFish we can do by running the command

 `$  asadmin start-domain` 

if we configured the environment variable or navigating to our GlassFish folder /bin and the run the same command.
We should see a message with the results of the execution:

>Waiting for domain1 to start ...................

>Successfully started the domain : domain1

>domain  Location: /opt/glassfish4/glassfish/domains/domain1

>Log File: /opt/glassfish4/glassfish/domains/domain1/logs/server.log

>Admin Port: 4848

>Command start-domain executed successfully.

This means that our server is up, and to check it, we can go in our browser to the url `http://localhost:4848`. We should see now a message saying that we will be redirected to the admin page, and then we should be displayed a similar panel as:

![There was an error with the image](https://i.imgur.com/Gb0o4yQ.jpg "GlassFish Console")

To stop the server, similarly as the way to start it, by running the command

 `$ asadmin stop-domain`.

The result expected if the domain is succesfully stoped is showed below

> Waiting for the domain to stop ..

> Command stop-domain executed successfully.