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

### First database using the interactive SQL command shell

`ij` is an interactive SQL scripting tool that comes with Derby. With this tool we can create databases and interact with them using SQL operations.
In this subsection we will create a database, then a table and then perform a couple of basic operations.

* First of all, navigate to the folder where the database will be created. In my case I will create it in a folder called Dat250 located in my documents directory.
* Then run `ij` to access to the tool console.
* Connect to the database. Set the property create=true so when we try to connect it will be created automatically. Run `CONNECT 'jdbc:derby:firstDAT250db;create=true';`
 
* Check that the database has been created running `show connections;`
* Create a table. In this case it will have an ID and a MESSAGE `CREATE TABLE FIRSTDAT250TABLE (ID INT PRIMARY KEY, MESSAGE VARCHAR(300));` The console should prompt "0 rows inserted/updated/deleted".
* Check that the table has been created (we will see some others that are automatically created when the database is created) `show tables;` We can see that the table has been created in the schema `APP`.
* Now we will insert a row and then display the table: `INSERT INTO FIRSTDAT250TABLE VALUES (1,'Hello DAT250');` It should prompt "1 rows inserted/updated/deleted".
* Check that the row is truly inserted by doing `SELECT * FROM FIRSTDAT250TABLE;` .
* Exit the tool running `exit`; .
 
Next picture shows the steps described. The commands have been highlighted with green lines.

![There was an error with the image](https://i.imgur.com/o6ytAC0.png "ij console")

#### Further information
- [ij Commands](http://db.apache.org/derby/docs/10.5/tools/rtoolsijcomrefshow.html).
- [Getting Started with Apache Derby (Java DB)](http://www.stuartellis.name/articles/derby-javadb/).
- [Creating a Derby database and running SQL statements](https://db.apache.org/derby/docs/10.5/getstart/twwdactivity1.html).
