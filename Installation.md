# Software Development environment

This page explains how to install and validate the software development environment required for the JAVA EE part of the course.

_Note: The dollar symbol is used to express that the following text is a bash command_
## Version Control: Git

We will use Git for distribution and sharing of code and Projects. We will therefore have:

- create a Github account https://github.com/

- Install Git: We can easily install Git by following the next steps:
   
### Ubuntu 
 The easiest way of getting `git` installed and ready to use is by using Ubuntu's default repositories. 
 It is recommended to have the distribution up to date. Run the next command in the console:
 
`$  sudo apt-get update`

 Then we can download and install the program:
 
`$ sudo apt-get install git ` 

 This will download and install `git` to our system.

### Windows

The most official build is available for download on the Git website. Go to https://git-scm.com/download/win to get our Windows version.

Follow the steps to get the installation completed. Once we finish, we might restart just in case. 
The installation includes a command line version of Git as well as the GUI.

### Mac

There are several ways to install Git on a Mac. The easiest is probably to install the Xcode Command Line Tools. On Mavericks (10.9) or above we can do this simply by trying to run git from the Terminal the very first time.

`$ git --version`

If you don’t have it installed already, it will prompt you to install it.


### First steps

Now that we have Git on our system, we’ll want to do a few things to customize the Git environment. We should have to do these things only once on any given computer; they’ll stick around between upgrades. You can also change them at any time by running through the commands again.

 Still we need to follow some steps to have `git` properly configured.
The easiest way of doing this is through the `git config` command. Specifically, we need to provide our name and email address (the ones we used to create the account) because `git` embeds this information into each commit we do. We can go ahead and add this information by typing:

`$  git config --global user.name "Your Name"`

`$  git config --global user.email "youremail@domain.com"`

We should now have git installed and ready to use on our system. We could see maybe some warnings when committing related to username and email. It is no necessary to do anything, but for more information check [info](https://www.digitalocean.com/community/tutorials/how-to-install-git-on-ubuntu-14-04#how-to-set-up-git).

If we want to check our configuration settings, we can use the git config --list command to list all the settings Git can find at that point:

`$  git config --list`

We can also check what Git thinks a specific key’s value is by typing git config <key>:

 `$ git config user.name`


## Build system: Maven

 Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information. 

**Apache Maven requires Java to be installed. By default, Java is not available in Ubuntu's repository**. 


### Java and Maven in Ubuntu

#### Java

Add the Oracle Java PPA to Apt with the following command:

`$  sudo add-apt-repository ppa:webupd8team/java`

Next, update your Apt package database with the following command:

`$  sudo apt-get update -y`

Install the latest stable version of Oracle Java 8.

`$  sudo apt-get install oracle-java8-installer`

Verify the Java version by running the following command:

`$  java -version`

We will get something like this:

> java version "1.8.0_161"

> Java(TM) SE Runtime Environment (build 1.8.0_91-b14)

> Java HotSpot(TM) 64-Bit Server VM (build 25.91-b14, mixed mode)

The last thing is to register the `JAVA_HOME` environment variable is set and points to our JDK installation:
 
  1. Check the register path of the JDK: 
  
     `$  sudo update-alternatives --config java`

  2. Copy the path and then open `/etc/environment` using `nano` or other text editor.

     `$  sudo nano /etc/environment

  3. At the end of this file, add the next line (**be sure to replace the path we copied before**).
   
     `JAVA_HOME="/usr/lib/jvm/java-8-oracle"`

  4. Save the file, close it and reload it.

     `$  source /etc/environment`

  5. Check that the environment variable has been correctly established:

     `$  echo $JAVA_HOME`

#### Maven
Now Java is installed, so we can proceed with the Maven installation.

Visit the page [Maven official website](https://maven.apache.org/download.cgi) and download the `apache-maven-3.5.2-bin.zip` file and extract it.

Rename the extracted folder from `apache-maven-3.5.2` to `maven`.

Move the folder maven under the directory `/opt`

Next, we will need to setup the environment variables such as `M2_HOME`, `M2`, `MAVEN_OPTS`, and `PATH`. We can do this by creating a `mavenenv.sh` file inside of the `/etc/profile.d/` directory.

`$  sudo nano /etc/profile.d/mavenenv.sh`

Add the following lines:

`export M2_HOME=/opt/maven`

`export PATH=${M2_HOME}/bin:${PATH}`

Save and close the file, update its permissions, then load the environment variables with the following command:

`$  sudo chmod +x /etc/profile.d/mavenenv.sh`

`$  sudo source /etc/profile.d/mavenenv.sh`

Once everything has been successfully configured, check the version of the Apache Maven.

`$  mvn --version`

We should see the something similar to this output:

> Apache Maven 3.3.9 (bb52d8502b132ec0a5a3f4c09453c07478323dc5; 2015-11-10T22:11:47+05:30)

> Maven home: /opt/maven

> Java version: 1.8.0_101, vendor: Oracle Corporation

> Java home: /usr/lib/jvm/java-8-oracle/jre

> Default locale: en_US, platform encoding: ANSI_X3.4-1968

> OS name: "linux", version: "3.13.0-32-generic", arch: "amd64", family: "unix"


### Windows

#### Java

To get the Java JDK version go to [official Java SE Development Kit 8 Downloads](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).
We will work with the "Java SE Development Kit 8u161" distribution, Accept License Agreement and download it.
Follow the steps to install it. It is recommended to keep the default path.

Once it is properly installed, we need to set the environment variable.

Press WinKey + Pause or navigate "Control Panel" > "System and Security" > "System".

Click on "Advanced system settings", "Advanced tab", "Environment Variables".

Create a new variable as it is described in the image below. **Be sure to put the correct url, with the installation we did previously**.

![There was an error with the image](https://i.imgur.com/Abkiv5r.png "Creating Java system variable")

Also we need to update the `PATH`, click edit and append `%JAVA_HOME\bin` to the end (see image below).

![There was an error with the image](https://i.imgur.com/HJwf6s7.png "Adding to the PATH")

#### Maven

Visit the page [Maven official website](https://maven.apache.org/download.cgi) and download the `apache-maven-3.5.2-bin.zip` file and extract it. Unzip it to the folder you want to install Maven.

We recommend to unzip to this folder – C:\Program Files\Apache\maven

As we did for Java, we also need to set both `M2_HOME` and `MAVEN_HOME` variables in the Windows environment, and point it to the Maven folder.

We can see the two steps in the next two images.

![There was an error with the image](https://i.imgur.com/Fsp3pdI.png "Creating Maven system variables")

![There was an error with the image](https://i.imgur.com/Q68OIlU.png "Adding to the PATH")

Reboot and check that the installation succeded by run Java and Maven commands with the Windows terminal:

`$  java -version`

> java version "1.8.0_161"

> Java(TM) SE Runtime Environment (build 1.8.0_161-b12)

> Java HotSpot(TM) Client VM (build 25.161-b12, mixed mode, sharing)

`$  mvn - version`

>Apache Maven 3.5.2

> Maven home: C:\Program Files\Apache\maven\apache-maven-3.5.2\bin\..

> Java version: 1.8.0_161, vendor: Oracle Corporation

> Java home: C:\Program Files\Java\jdk1.8.0_161\jre

> Default locale: es_ES, platform encoding: Cp1252

> OS name: "windows 10", version: "10.0", arch: "amd64", family: "windows"

If the results are similar it means that both Java and Maven were succesfully installed.

### Mac

#### Java

To get the Java JDK version go to [official Java SE Development Kit 8 Downloads](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).
We will work with the "Java SE Development Kit 8u161" distribution, Accept License Agreement and download it.
Follow the steps to install it.

>Note:

>In some cases, a Destination Select window appears. This is a bug, as there is only one option available. If you see this window, select Install for all users of this computer to enable the Continue button.

It is recommended to keep the default installation path.

Now go to "System Preferences" > "Java". In the "Java Control Panel", click on the Java tab to check if the environment setting is correctly set. It should appear the version we just installed.

To be sure, go to a terminal and type `java -version`. It should show a result similar as:

>java version "1.8.0_131"

> Java(TM) SE Runtime Environment (build 1.8.0_131-b11)

> Java HotSpot (TM) 64-Bit Server VM (build 25.131-b11, mixed mode)
 
We also need to set the Java environment variable.

##### Mac OSX 10.5 or later

In Mac OSX 10.5 or later, Apple recommends to set the `$JAVA_HOME` variable to `/usr/libexec/java_home`, just export `$JAVA_HOME` in file `~/. bash_profile` or `~/.profile`. Run next in a terminal:

`$  vim .bash_profile`

Write in the file: `export JAVA_HOME=$(/usr/libexec/java_home)`

`$ source .bash_profile`

`$ echo $JAVA_HOME`

This should prompt similarly to:

> /Library/Java/JavaVirtualMachines/1.8.0_131.jdk/Contents/Home

##### Older Mac OSX

For older Mac OSX, the `/usr/libexec/java_home` doesn’t exists, so, we should set `JAVA_HOME` to the fixed path:

`$  vim .bash_profile`

Write in the file: `export JAVA_HOME=/System/Library/Java/JavaVirtualMachines/1.8.0_131.jdk/Contents/Home`

`$  source .bash_profile`

`$  echo $JAVA_HOME`

The output should be similar as:

> /System/Library/Java/JavaVirtualMachines/1.8.0_131.jdk/Contents/Home

#### Maven

Visit the page [Maven official website](https://maven.apache.org/download.cgi) and download the `apache-maven-3.5.2-bin.zip` file and extract it. Unzip it to the folder you want to install Maven.

Open the terminal and switch to the directory where the files were extracted to and then login as Super – User.

Remove the _zip_ archive:

`$  rm Downloads/apache-maven-3.5.2-bin.zip`

Fix the permissions:

`$  chown -R root:wheel Downloads/apache-maven-3.5.2`

Switch the Maven contents:

`$  mv Downloads/apache-maven-3.5.2 /opt/apache-maven

Archive the Admin session:

`$  exit`

Add Maven binaries to the path and append:

`$  nano $HOME/.profile`
 
`$  export PATH=$PATH:/opt/apache-maven/bin`

Ctrl+x to Save and Exit from “nano”.

To load the new set up run:

`$  bash`

To test the new installation run:

`$ mvn -version`

We should get a similar result like:

> Maven home: C:\Program Files\Apache\maven\apache-maven-3.5.2\bin\..

> Java version: 1.8.0_161, vendor: Oracle Corporation

> Java home: C:\Program Files\Java\jdk1.8.0_161\jre

> Default locale: es_ES, platform encoding: Cp1252

> OS name: "windows 10", version: "10.0", arch: "amd64", family: "windows"

## Integrated Development Environment: Eclipse

Eclipse provides tools for Java developers creating Java EE and Web applications, including a Java IDE, tools for Java EE, JPA, JSF, Mylyn, EGit and others.

For this course we will use the Eclipse Oxygen version of the Eclipse IDE for Java EE Developers. It can be downloaded from the [official Eclipse IDE Downloads](https://www.eclipse.org/downloads/eclipse-packages/). Just click in `Eclipse IDE for Java EE Developers` and in the redirected page we will find our distribution at the right side of the page.

Extract it in the folder we want to have Eclipse.

## Java EE Application Server: Glassfish

GlassFish is the reference implementation of Java EE and as such supports Enterprise JavaBeans, JPA, JavaServer Faces, JMS, RMI, JavaServer Pages, servlets, etc. This allows developers to create enterprise applications that are portable and scalable, and that integrate with legacy technologies. Optional components can also be installed for additional services.

Due to incompatibility with other components, we will not use the last release of GlassFish 5. We will work with GlassFish 4, and the distribution can be found in [Oracle Java EE SDK Downloads](http://www.oracle.com/technetwork/java/javaee/downloads/java-archive-downloads-eesdk-419427.html#java_ee_sdk-7u3-oth-JPR). Specifically, `Java Platform, Enterprise Edition 7 SDK Update 3`. Extract it in the folder we want to have GlassFish.

**It is strongly recommended to decompress the GlassFish 4 file under `/opt` directory (similarly as Maven) directory on Linux systems or C: on Windows systems.

To move our folder to this directory it can be done running `$  sudo mv /home/user/glassfish4 /opt`

For a more comfortable usage of GlassFish, we can create a environment variable to run the command directly in our terminal, similar as we did with Java and Maven.

### Ubuntu

To add the environment variable type:

`$  export PATH=/opt/glassfish4/bin:$PATH`

To update the current session:

`$  source ~/.profile`

or

`$  source ~/.bashrc`

Now GlassFish should be properly configured and we should be able to run commands.


### Windows

In the same way we added the Java and Maven environment variables we can add our `GLASSFISH_HOME` variable by using the path `C:\glassfish4`. Also do not forget to add this variable to the Path, as `%GLASSFISH_HOME%\bin`. Images used in the section for Java and Maven can help in this step.

### Check installation

To run a server in GlassFish we can do by running the command `$  asadmin start-domain` if we configured the environment variable or navigating to our GlassFish folder /bin and the run the same command.
We should see a message with the results of the execution:

>Waiting for domain1 to start ...................

>Successfully started the domain : domain1

>domain  Location: /opt/glassfish4/glassfish/domains/domain1

>Log File: /opt/glassfish4/glassfish/domains/domain1/logs/server.log

>Admin Port: 4848

>Command start-domain executed successfully.

This means that our server is up, and to check it, we can go in our browser to the url `http://localhost:4848`. We should see now a message saying that we will be redirected to the admin page, and then we should be displayed a similar panel as:


![There was an error with the image](https://i.imgur.com/Gb0o4yQ.jpg "GlassFish Console")

To stop the server, similarly as the way to start it, by running the command `$ asadmin stop-domain`.

## Database system: Java DB

Java DB is Oracle's supported distribution of the Apache Derby open source database. It supports standard ANSI/ISO SQL through the JDBC and Java EE APIs. Java DB is bundled in the db subdirectory of the Java JDK and in the javadb subdirectory of the Glassfish installation folder.

Verify that the DERBY_HOME environment variable is set and points to the root directory where the db is located.

Run (for Windows):

`$  echo %DERBY_HOME%`

or (for Mac/Ubuntu)

`$  echo $DERBY_HOME`

If we get a result similar to:
>C:\glassfish4\javadb\bin\..

This means that Java DB is registered, if we get an error we will need to create the environmental variable by doing (we can do it by running these commands or as we did for Java and Maven):

On Windows:

`$ set DERBY_HOME=C:\glassfish4\javadb\bin`

Mac/Ubuntu:

`$ export DERBY_HOME=/opt/glassfish4\javadb\bin`

If we want to run Derby commands from any directory we need to add the new variables to the `PATH`.

Windows: 

`$set PATH=%DERBY_HOME%\bin;%PATH%`

Mac/Ubuntu:

`export PATH="$DERBY_HOME/bin:$PATH"`

Now we should have Java DB (Derby) ready to be used.
