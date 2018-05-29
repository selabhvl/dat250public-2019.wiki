Eclipse provides tools supporting Java developers in creating Java EE and Web applications, including a Java IDE, plugins for Java EE, JPA, JSF, Mylyn and Git.

We will use the Eclipse Oxygen version of the Eclipse IDE for Java EE Developers. It can be downloaded from the [official Eclipse IDE Downloads](https://www.eclipse.org/downloads/eclipse-packages/). Click in `Eclipse IDE for Java EE Developers` and in the redirected page you will find our distribution at the right side of the page.

Extract it in the folder we want to have Eclipse.

## Checking Eclipse is correctly installed

Open Eclipse and set a workspace for the projects to be stored.

Create a new Maven project:

"File" > "New" > "Maven Project".

Press "Next".

Select the option wirh Artifact Id "maven-archetype-quickstart and click "Next"

For the last window select the next configuration and press "Finish":

![There was an error with the image](https://i.imgur.com/XMDA0WS.png "Creating a Maven project")

The project is now created, but there are some properties that need to be ajusted.

Right click in the project created and click in "Properties".

In the "Java Compiler" tab, deselect the option "Use compliance from execution 'J2SE-1.5' on the 'Java Build Path'"

and change the version to 1.8. Picture below clarifies this:

![There was an error with the image](https://i.imgur.com/JkLohuE.png "Changing the Java Compiler version")

In order to refresh our project, we will right click "Maven" > "Update project...", verify that the project is marked  and press "OK".

When it finishes, again right click, "Run as" > "Maven build..." and in the Goals input type `compile`.

Press "Run" and verify that the compilation success in the Console. The output should be similar to:

> [INFO] Scanning for projects...

> [INFO]        
                                                                 
> [INFO] ------------------------------------------------------------------------

> [INFO] Building helloworld 0.0.1-SNAPSHOT

> [INFO] ------------------------------------------------------------------------

> [INFO] 

> [INFO] --- maven-resources-plugin:2.6:resources (default-resources) @ helloworld ---

> [INFO] Using 'UTF-8' encoding to copy filtered resources.

> [INFO] skip non existing resourceDirectory C:\Users\Alex\Documents\Eclipses\EclipseDat250\eclipse\workspace\helloworld\src\main\resources

> [INFO] 

> [INFO] --- maven-compiler-plugin:3.1:compile (default-compile) @ helloworld ---

> [INFO] Nothing to compile - all classes are up to date

> [INFO] ------------------------------------------------------------------------

> [INFO] BUILD SUCCESS

> [INFO] ------------------------------------------------------------------------

> [INFO] Total time: 0.939 s

> [INFO] Finished at: 2018-05-29T15:04:13+02:00

> [INFO] Final Memory: 8M/238M

> [INFO] ------------------------------------------------------------------------

The last step is to Run the project.

If you navigate into the project, inside the src/main/java folder, in the com.hvl.helloworld package it should be a java file "App.java".

It contains a "Hello World" program.

To run it press the "Run App" button located in the tool bar.


![There was an error with the image](https://i.imgur.com/9JNJWfN.png "Run App Eclipse")

It should prompt "Hello World!" in the Console window.