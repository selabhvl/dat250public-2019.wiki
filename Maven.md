### Windows installation

Visit the page [Maven official website](https://maven.apache.org/download.cgi) and download the `apache-maven-3.5.x-bin.zip` file and extract it (where "x" is the last revised version. Be sure to properly set the paths, in the example used for this documentation, we use version 3.5.2). Unzip it to the folder you want to install Maven .

We recommend to unzip to this folder – C:\Program Files\Apache\maven

As we did for Java ([check here](https://github.com/selabhvl/dat250public/wiki/Java-Development-Kit-(JDK))), we also need to set both `M2_HOME` and `MAVEN_HOME` variables in the Windows environment, and point it to the Maven folder.

We can see the two steps in the next two images.

![There was an error with the image](https://i.imgur.com/Fsp3pdI.png "Creating Maven system variables")

![There was an error with the image](https://i.imgur.com/Q68OIlU.png "Adding to the PATH")

Check that the installation succeded running the next Maven command with the Windows terminal:

`$  mvn - version`

And the result is similar to:

>Apache Maven 3.5.2

> Maven home: C:\Program Files\Apache\maven\apache-maven-3.5.2\bin\..

> Java version: 1.8.0_161, vendor: Oracle Corporation

> Java home: C:\Program Files\Java\jdk1.8.0_161\jre

> Default locale: es_ES, platform encoding: Cp1252

> OS name: "windows 10", version: "10.0", arch: "amd64", family: "windows"

### Mac OS installation

Visit the page [Maven official website](https://maven.apache.org/download.cgi) and download the `apache-maven-3.5.x-bin.zip` file and extract it (where "x" is the last revised version. Be sure to properly set the paths, in the example used for this documentation, we use version 3.5.2). Unzip it to the folder you want to install Maven.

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


### Ubuntu installation

Visit the page [Maven official website](https://maven.apache.org/download.cgi) and download the `apache-maven-3.5.x-bin.zip` file and extract it (where "x" is the last revised version. Be sure to properly set the paths, in the example used for this documentation, we use version 3.5.2).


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
