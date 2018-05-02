### Windows

To get the Java JDK version go to [official Java SE Development Kit 8 Downloads](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).
We will work with the "Java SE Development Kit 8u161" distribution. Accept the License Agreement and download it.
Follow the steps to install it. It is recommended to keep the default path suggested for the installation.

Once it is properly installed, we need to set the environment variable.

Press WinKey + Pause or navigate "Control Panel" > "System and Security" > "System".

Click on "Advanced system settings", "Advanced tab", "Environment Variables".

Create a new variable as it is described in the image below. **Be sure to put the correct url, with the installation we did previously**.

![There was an error with the image](https://i.imgur.com/Abkiv5r.png "Creating Java system variable")

Also we need to update the `PATH`, click edit and append `%JAVA_HOME\bin` to the end (see image below).

![There was an error with the image](https://i.imgur.com/HJwf6s7.png "Adding to the PATH")

Reboot and check that the installation succeded by running the next Java command with the Windows terminal:

`$  java -version`

> java version "1.8.0_161"

> Java(TM) SE Runtime Environment (build 1.8.0_161-b12)

> Java HotSpot(TM) Client VM (build 25.161-b12, mixed mode, sharing)

`$  mvn - version`

If the result is similar it means that both Java was succesfully installed.