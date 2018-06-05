In this section it will be described how to create a Java EE application from cratch. The idea is to get a similar verion of the Advanced example showed previously [here](https://github.com/selabhvl/dat250public/wiki/Running-an-advanced-Java-EE-Aplication).

In Eclipse IDE, go to "File" > "New" > "Maven project".

Go to Next in the first window.

Choose the "org.apache.maven.archetypes" with Artifact Id "maven-archetype-webapp" and press Next.

For the next information use the one provided in the picture below, then press Finish:

![There was an error with the image](https://i.imgur.com/0gokcWh.png "Specify Archetype parameters")

We need to change some parts of the configuration properties to get an up-to-date application:

1. Right click in the project, and go to "Properties". Go to"Java Compiler" and deselect the "Enable project specific settings". Click in Configure Workspace Settings... and verify that the "Compiler compliance level" is set to 1.8. Apply and close the changes, and press Yes if you are asked to build the project.

2. The web.xml version created needs to be updated. Go to src/main/webapp/WEB-INF, open the web.xml and sustitute the content with this:

```XML
<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xmlns="http://xmlns.jcp.org/xml/ns/javaee"
	xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee http://xmlns.jcp.org/xml/ns/javaee/web-app_3_1.xsd"
	version="3.1">
    <display-name>Servlet 3.1 Web Application</display-name>
</web-app>

```

3. We need to include the dependencies in the pom.xml file. We can include all the dependencies used in the Advanced example. The dependencies that must be included between the `<dependencies> HERE </dependencies>` tags are listed below:
```XML
	<!-- Needed to build web applications with request/response workflow -->
	<dependency>
		<groupId>javax.servlet</groupId>
		<artifactId>javax.servlet-api</artifactId>
		<version>4.0.0</version>
		<scope>provided</scope>
	</dependency>
	<!-- Dependency for JUnit Tests -->
	<dependency>
		<groupId>junit</groupId>
		<artifactId>junit</artifactId>
		<version>3.8.1</version>
		<scope>test</scope>
	</dependency>
	<!-- Derby dependency for the database -->
	<dependency>
		<groupId>org.apache.derby</groupId>
		<artifactId>derby</artifactId>
		<version>10.12.1.1</version>
		<scope>test</scope>
	</dependency>
	<!-- Contains all Java EE 7 APIs (from EJB, JTA, JCA over CDI to JPA) -->
	<dependency>
		<groupId>javax</groupId>
		<artifactId>javaee-api</artifactId>
		<version>8.0</version>
		<scope>provided</scope>
	</dependency>
	<!-- Dependency for RESTful APIs -->
	<dependency>
		<groupId>javax.ws.rs</groupId>
		<artifactId>javax.ws.rs-api</artifactId>
		<version>2.0-m09</version>
		<scope>test</scope>
	</dependency>
	<!-- RESTful Web Services using Jersey -->
	<dependency>
		<groupId>org.glassfish.jersey.core</groupId>
		<artifactId>jersey-client</artifactId>
		<version>2.0-m05</version>
		<scope>test</scope>
	</dependency>
	<!-- For the management for persistence and object/relational mapping -->
	<dependency>
		<groupId>javax.persistence</groupId>
		<artifactId>persistence-api</artifactId>
		<version>1.0.2</version>
	</dependency>
	<!-- For using JSON to send to Dweet -->
	<dependency>
		<groupId>com.google.code.gson</groupId>
		<artifactId>gson</artifactId>
		<version>2.8.5</version>
	</dependency>
```

4. In the pom.xml again, just below the `<finalName>...</finalName>`tag, and inside the `<build></build>`tag, we need to add the maven compiler plugin configuration. The final result should be:

```XML
<build>
	<finalName>fromscratch</finalName>
	<pluginManagement>
		<plugins>
			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-compiler-plugin</artifactId>
				<configuration>
					<source>1.8</source>
					<target>1.8</target>
				</configuration>
			</plugin>

		</plugins>
	</pluginManagement>
</build>
```
5. We need to update the "org.eclipse.wst.common.project.facet.core.xml" file inside the .settings folder in our workspace, where our application has been created. Navigate to it with the file explorer. In this example I will navigate to:

> C:\Users\Alex\Documents\Eclipses\EclipseDat250\eclipse\workspace\fromscratch\.settings 

If you do not know how to see where your project is located, right click in the project, "Properties" and in the "Resource" tab the Location is showed. Picture below shows this:


![There was an error with the image](https://i.imgur.com/y7MEEd3.png "Project location")

Open the file mentioned above, and modify the "jst.web" property from version "2.3" to "3.1" and "java" from "1.5" to "1.8". Picture below shows the result:

![There was an error with the image](https://i.imgur.com/goEMiA5.png "Jst Web version")

Save the changes, Refresh the project and  Go to "Project" > "Clean..." and Clean the project.

Right click in the project, "Properties", "Project Facets" and verify that Dynamic Web Module and Java are configured as showed in picture below:



6. Create a META-INF folder inside main/resources path and create a persistence.xml inside. Add the next code and save the file: 
```XML
<?xml version="1.0" encoding="UTF-8"?>
<persistence version="2.1" xmlns="http://xmlns.jcp.org/xml/ns/persistence"
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/persistence
http://xmlns.jcp.org/xml/ns/persistence/persistence_2_1.xsd">
	<persistence-unit name="fromscratch" transaction-type="JTA">
   	 <provider>org.eclipse.persistence.jpa.PersistenceProvider</provider>
   	 <jta-data-source>java:app/jdbc/fromscratch</jta-data-source>
	 <properties>
	 	<property name="javax.persistence.schema-generation.database.action" value="create"/>
	 </properties>
	</persistence-unit>
</persistence>
```

7. Right click in the project, "Maven" > "Update Project..." and press OK.

There should not be any error marked now.

8. Check that the project compiles without errors. Right click in the project, "Run as" > "Maven build...", in the "Goals" input text type "Compile", and Run it. Check the "BUILD SUCCESS" in the Console.

9. Now we should be able to add the project to the server and run it. Try to deploy it with the "Add and Remove..." option in the server and check if the Hello World is shown in the browser (http://localhost:8080/fromscratch/).


From this point, the base is set for a project. Now try to build the advanced version of the Tweet examples by yourself.
 