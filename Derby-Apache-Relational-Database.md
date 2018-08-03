Java DB is the distribution of the Apache Derby open source database supported by Oracle. It supports standard ANSI/ISO SQL through the JDBC and Java EE APIs. Java DB is bundled in the javadb subdirectory of the GlassFish installation folder.

### installation

The `DERBY_HOME` environment variable should be set and point to the root directory where Java DB is located.

#### Windows

1. Press *WinKey + Pause* or navigate *Control Panel > System and Security > System*.
2. Click on *Advanced system settings", *Advanced tab*, *Environment Variables*.

The two figures below illustrate how to configure the environment variables `DERBY_HOME` and `PATH`

![There was an error with the image](https://i.imgur.com/iBhwsJ8.png "Creating Derby environment variable")

![There was an error with the image](https://i.imgur.com/ISvBC18.png "Adding to the PATH")

#### Linux and MacOS

Set the environment variables `DERBY_HOME` and `PATH` in `~/.profile` as explained on the earlier installation pages.

### Validation

To check if the system is recognizing that Derby is installed, navigate to the javadb folder (if the environment variable is set we can run the command directly) and run the `sysinfo` command:

`$  cd C:\glassfish4\javadb\bin`

`$  sysinfo`

And the console should look similar to

![There was an error with the image](https://i.imgur.com/BlrZof1.png "Sysinfo")

#### Further information

- [Getting Started with Apache Derby (Java DB)](http://www.stuartellis.name/articles/derby-javadb/).
- [Creating a Derby database and running SQL statements](https://db.apache.org/derby/docs/10.5/getstart/twwdactivity1.html).
