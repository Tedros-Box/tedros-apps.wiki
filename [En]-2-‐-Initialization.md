# About

In [Configuration](https://github.com/Tedros-Box/tedros-apps/wiki/%5BEn%5D-1-%E2%80%90-Configure) it was explained how to configure maven, install and run the archetype to create the project startup (initialization).

In our example, the myproject project was created and now we are going to start the database, the application server and the Tedros Box system.

# Importing the project into the IDE.

- In eclipse: _File > Import_

![Import](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/startup_imp.png)

- Select the projects generated through the archetype, in this example myproject.

![Import](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/startup_imp2.png)

# About the Projects

![Projects](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/startup_imp3.png)

* **myproject**, this is the parent project the wrapper with the global properties.
* **server-application**, maven project configured with [Cargo](https://codehaus-cargo.github.io/cargo/Home.html) plugin to download, deploy, start and stop application server.
* **startup-database**, project with the database [H2 Java Sql Database](https://www.h2database.com/html/main.html) and the necessary artifacts to configure the database.
* **startup-tedros-box**, project with the main Tedros-Box system startup class.

# Database

By default we use the H2 database for several characteristics, but the main one was the good result of this database when used with EcipseLink, Source: [JPA Performance Benchmark](https://www.jpab.org/H2.html)

## Setting up the database
- In the **startup-database** project, run the `TedrosData.java` class responsible for creating the directory structure where the database files will be generated. By default the application server is configured to start the database in this directory.

![TedrosData](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/startup_db1.png)

![Result](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/startup_db2.png)

## Starting the database

* Open a command shell in the `../startup-database/db/h2-199/bin` folder, in eclipse this can be done by right-clicking on the folder select: _Show in Local Terminal > Terminal_

![TedrosData](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/startup_db3.png)

* In the terminal or command shell run the h2.bat file

![TedrosData](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/startup_db5.png)

* The page for authentication in the database console will be opened in the browser.
**Note.** The connection data to the base can be found in the file `../server-application/files/tomee.xml`

![Console](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/startup_db6.png)

## Closing the database

* In the terminal, press `Ctrl + C`, type `y` and press `Enter`.

# application server

The application server chosen for the project was [Apache TomEE](https://tomee.apache.org/tomee-7.1/docs/) version 7.1.3

## Settings

In the **server-application** project there is the `../server-application/files` folder with the main configuration files.

**Obs.** _**For this example it will not be necessary to change them but there is information level:**_

* **Data Source**, `../server-application/files/tomee.xml` file:
``` xml
  <Resource id="tedrosDataSource" type="DataSource">
   JdbcDriver org.h2.Driver
   JdbcUrl jdbc:h2:tcp://localhost/~/.tedrosData/h2/db;INIT=runscript from '~/.tedrosData/init.sql';
   UserName tdrs
   password xpto
   JtaManaged true
   PoolPreparedStatements true
   DefaultAutoCommit true
</Resource>
```
* **Deploy** the configuration of the EAR artifacts to be executed can be found in the `../server-application/pom.xml` file, below is an example:
1. Add the ear artifact dependency to your project:
``` xml
...
<dependencies>
     ...
     <dependency>
       <groupId>com.myapp</groupId>
       <artifactId>app-myapp-ejb-ear</artifactId>
       <type>ear</type>
       <version>8-1.0.0</version>
     </dependency>
</dependencies>
```
2. In the `cargo-maven-plugin` plugin add the above dependency to deploy:
``` xml
<deployables>
     ...
     <deployable>
       <groupId>com.myapp</groupId>
       <artifactId>app-myapp-ejb-ear</artifactId>
       <type>ear</type>
     </deployable>
</deployables>

```

## Initialize (Run)

Right-click on the **server-application** project and select _Run as > Maven build_, in the _Goals_ field type **cargo:run**.

![cargo:run](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/server_run.png)

The cargo plugin will download apache-tomee-7.1.3-webprofile.zip and then mount and run it in the target folder of the project.
The following result should appear in the console:

![Server started](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/server_run_console.png)

## Stop the server

The recommended way to stop the server is via the plugin instead of `Ctrl + C`
Right-click on the **server-application** project and select _Run as > Maven build_, in the _Goals_ field type **cargo:stop**.

![cargo:run](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/server_stop.png)

The plugin will send a command to the server even if it is no longer visible in the console.
The following result should appear in the console:

![stop](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/server_stop_console.png)

And on the server console:

![stop](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/server_stop_console2.png)

**Obs.** Click the `Terminate` button (in red) to release the console and memory.

# Tedros-Box System

## Start

In the **startup-tedros-box** project run the Main.java class

![Class Main](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/tedros_box_main.png)

The Tedros-Box system will open with a form to register the Master user, the system requests its creation when there are no registered users.

![Class Main](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/tedros_box_first_access.png)