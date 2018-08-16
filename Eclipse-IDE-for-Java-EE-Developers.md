Eclipse provides tools supporting Java developers in creating Java EE and Web applications, including a Java IDE, plugins for Java EE, JPA, JSF, Mylyn and Git.

### Download

We will use the Eclipse IDE for Java EE Developers. It can be downloaded from the [official Eclipse IDE Downloads](https://www.eclipse.org/downloads/eclipse-packages/).

### Installation

- **Windows**: Extract the .zip in the folder where you want install Eclipse.
- **MacOS**: double-click on the .dmg file and move the Eclipse application to the folder where you want to install.
- **Linux**: extract the tar.gz file in the folder where you want to install Eclipse.

### Validation

1. Open Eclipse and set a workspace where the projects are to be stored.
2. Create a new Maven project using  *File > New > Maven Project* and Press *Next*.
3. Select the option wirh Artifact Id "maven-archetype-quickstart and click *Next*.
4. For the last window select the next configuration and press *Finish*

![There was an error with the image](https://i.imgur.com/XMDA0WS.png "Creating a Maven project")

The Eclipse project is now created, but there are some properties that need to be adjusted.

1. Right click on the project created and select in *Properties*.
2. In the *Java Compiler* tab, deselect the option *Use compliance from execution 'J2SE-1.5' on the 'Java Build Path'* and change the version to 1.8 as illustrated in the figure below

![There was an error with the image](https://i.imgur.com/JkLohuE.png "Changing the Java Compiler version")

3. Refresh the project by right click and selecting *Maven > Update project...*, verify that the project is marked and press *OK*.

4. When the update finishes, right click on the project and select, Run as > Maven build...* and in the *Goals* input type `compile`.

5. Verify that the compilation success in the Console. The output should be similar to:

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

1. Navigate to the src/main/java folder, in the com.hvl.helloworld package it should have a file named *App.java*. It contains a *Hello World* program.
2. Run it by pressing the *Run* button located in the tool bar.


![There was an error with the image](https://i.imgur.com/9JNJWfN.png "Run App Eclipse")

It should output "Hello World!" in the Eclipse console window.
