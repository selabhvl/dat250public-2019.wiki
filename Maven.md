We will use the Maven software management tool to be able to compile and deploy Java EE applications without relaying on specific IDE functionality.

### Download

Visit [Maven official website](https://maven.apache.org/download.cgi) and download the `apache-maven-3.5.<x>-bin.zip` file where "x" is the last revised version. Be sure to properly set the paths below. In the examples we have uversion 3.5.3, but you may need to change this according to the version of Maven that was downloaded.

### Installation

The first step is unzip the downloaded .zip file it to the folder where you want to install Maven.

#### Windows

We recommend to unzip to this folder

`C:\Program Files\Apache\apache-maven-3.5.x`

We also need to configure `M2_HOME` and `MAVEN_HOME` environment variables. The steps are illustrated in two figures below.

![There was an error with the image](https://i.imgur.com/DCMsm7I.png "Creating Maven system variables")

![There was an error with the image](https://i.imgur.com/rOPavFS.png "Adding to the PATH")

Check that the installation was successful by running the following Maven command in the Windows terminal

`$  mvn -version`

The result should look similar to

>Apache Maven 3.5.2

> Maven home: C:\Program Files\Apache\maven\apache-maven-3.5.2\bin\..

> Java version: 1.8.0_161, vendor: Oracle Corporation

> Java home: C:\Program Files\Java\jdk1.8.0_161\jre

> Default locale: es_ES, platform encoding: Cp1252

> OS name: "windows 10", version: "10.0", arch: "amd64", family: "windows"

#### MacOS

Open a terminal and switch to the directory where the files were extracted and add the maven binaries to the path using

`$  nano $HOME/.profile`

and adding the following line

`$  export PATH=$PATH:/opt/apache-maven/bin`

Use *Ctrl+x* to *Save* and *Exit* from nano.

To load the new set up run

`$  bash`

To test the new installation run

`$ mvn -version`

You should get output similar to

> Apache Maven 3.5.3 (138edd61fd100ec658bfa2d307c43b76940a5d7d; 2017-10-18T08:58:13+01:00)

> Maven home: /opt/apache-maven-3.5.3

> Java version: 1.8.0_45, vendor: Oracle Corporation

> Java home: /Library/Java/JavaVirtualMachines/jdk1.8.0_45.jdk/Contents/Home/jre

> Default locale: en_US, platform encoding: UTF-8

> OS name: "mac os x", version: "10.8.5", arch: "x86_64", family: "mac"


#### Ubuntu Linux

Rename the extracted folder from `apache-maven-3.5.2` to `maven`.

Move the folder maven under the directory `/opt`

Next, we will need to setup the environment variables such as `M2_HOME`, `M2`, `MAVEN_OPTS`, and `PATH`. We can do this by creating a `mavenenv.sh` file inside of the `/etc/profile.d/` directory.

`$  sudo nano /etc/profile.d/mavenenv.sh`

Add the following lines

`export M2_HOME=/opt/maven`

`export PATH=${M2_HOME}/bin:${PATH}`

Save and close the file, update its permissions, then load the environment variables with the following command:

`$  sudo chmod +x /etc/profile.d/mavenenv.sh`

`$  sudo source /etc/profile.d/mavenenv.sh`

Once everything has been successfully configured, check the version of the Apache Maven.

`$  mvn --version`

The output should be similar to

> Apache Maven 3.5.3 (138edd61fd100ec658bfa2d307c43b76940a5d7d; 2017-10-18T08:58:13+01:00)

> Maven home: /opt/maven

> Java version: 1.8.0_101, vendor: Oracle Corporation

> Java home: /usr/lib/jvm/java-8-oracle/jre

> Default locale: en_US, platform encoding: ANSI_X3.4-1968

> OS name: "linux", version: "3.13.0-32-generic", arch: "amd64", family: "unix"
