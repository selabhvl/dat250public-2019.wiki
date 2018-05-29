Java DB is Oracle's supported distribution of the Apache Derby open source database. It supports standard ANSI/ISO SQL through the JDBC and Java EE APIs. Java DB is bundled in the javadb subdirectory of the Glassfish installation folder.

Verify that the DERBY_HOME environment variable is set and points to the root directory where the db is located.

Press WinKey + Pause or navigate "Control Panel" > "System and Security" > "System".

Click on "Advanced system settings", "Advanced tab", "Environment Variables".

The two pictures below show how to configure it.

![There was an error with the image](https://i.imgur.com/iBhwsJ8.png "Creating Derby environment variable")

![There was an error with the image](https://i.imgur.com/ISvBC18.png "Adding to the PATH")


Initially we will show how to test if Java DB is properly installed by using the installation folder in the JAVA JDK, but for the rest of the course, we will use the Java DB installation folder of Glassfish.

To check if the system is recognizing that Derby is installed, we will navigate to the javadb folder (if the environment variable is set we can run the command directly) and run the `sysinfo` command:

`$  cd C:\glassfish4\javadb\bin`

`$  sysinfo`

And the console should prompt:

![There was an error with the image](https://i.imgur.com/BlrZof1.png "Sysinfo")


For further information of Apache Derby check the [Getting Started with Apache Derby (Java DB)](http://www.stuartellis.name/articles/derby-javadb/).

To see how to create a first database check [Creating a Derby database and running SQL statements](https://db.apache.org/derby/docs/10.5/getstart/twwdactivity1.html).
