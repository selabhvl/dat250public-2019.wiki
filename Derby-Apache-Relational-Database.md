Java DB is Oracle's supported distribution of the Apache Derby open source database. It supports standard ANSI/ISO SQL through the JDBC and Java EE APIs. Java DB is bundled in the db subdirectory of the Java JDK and in the javadb subdirectory of the Glassfish installation folder.

Verify that the DERBY_HOME environment variable is set and points to the root directory where the db is located.

Initially we will show how to test if Java DB is properly installed by using the installation folder in the JAVA JDK, but for the rest of the course, we will use the Java DB installation folder of Glassfish.

To check if the system is recognizing that Derby is located, we will navigate to the db folder (if the environment variable is set we can run the command directly) and run the `sysinfo` command:

`$  cd C:\Program Files\Java\jdk1.8.0_161\db\bin`

`$  sysinfo`

And the console should prompt:

![There was an error with the image](https://i.imgur.com/BlrZof1.png "Sysinfo")


For further information of Apache Derby check the [Getting Started with Apache Derby (Java DB)](http://www.stuartellis.name/articles/derby-javadb/).

To see how to create a first Database check [Creating a Derby database and running SQL statements](https://db.apache.org/derby/docs/10.5/getstart/twwdactivity1.html).
