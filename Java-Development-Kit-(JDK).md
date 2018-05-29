### Windows installation

To get the Java JDK version go to the [official Java SE Development Kit 8 Downloads](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).
We will use the Java SE Development Kit 8uxxx distribution. Accept the License Agreement and download it.
Follow the steps to install it. It is recommended to keep the default path suggested for the installation.

Next step is to configure the JAVA_HOME environment variable.

Press WinKey + Pause or navigate "Control Panel" > "System and Security" > "System".

Click on "Advanced system settings", "Advanced tab", "Environment Variables".

Create a new variable as shown in the picture below. **Be sure to put the path where your previously installed the java development kit (JDK)**.

![There was an error with the image](https://i.imgur.com/Nrvn1Ra.png "Creating Java system variable")

We need also to update the `PATH` variable. Click edit and new to add `%JAVA_HOME\bin`.(see picture below).

![There was an error with the image](https://i.imgur.com/8g2wn5y.png "Adding to the PATH")

Reboot and check that the installation succeded by running the next Java command with the Windows terminal:
Open a new command promt and run the following commands:
`$  java -version`

> java version "1.8.0_161"

> Java(TM) SE Runtime Environment (build 1.8.0_161-b12)

> Java HotSpot(TM) Client VM (build 25.161-b12, mixed mode, sharing)


`$  javac -version`

> javac 1.8.0_161
 
If the result is similar it means that both Java was succesfully installed.

### Mac OS installation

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

In Mac OSX 10.5 or later, Apple recommends to set the `$JAVA_HOME` variable to `/usr/libexec/java_home`, just export `$JAVA_HOME` in file `~/. bash_profile` or `~/.profile`. To do this, run the next commands in a terminal:

`$  vim .bash_profile`

Write in the file: `export JAVA_HOME=$(/usr/libexec/java_home)`

`$ source .bash_profile`

`$ echo $JAVA_HOME`

This should prompt something similar to:

> /Library/Java/JavaVirtualMachines/1.8.0_131.jdk/Contents/Home

##### Older Mac OSX installation

For older Mac OSX, the `/usr/libexec/java_home` doesn’t exists, so, we should set `JAVA_HOME` to the fixed path:

`$  vim .bash_profile`

Write in the file: `export JAVA_HOME=/System/Library/Java/JavaVirtualMachines/1.8.0_131.jdk/Contents/Home`

`$  source .bash_profile`

`$  echo $JAVA_HOME`

The output should be similar as:

> /System/Library/Java/JavaVirtualMachines/1.8.0_131.jdk/Contents/Home

### Ubuntu installation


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
