# Configure Maven repository

- Change the ```settings.xml``` file in the maven conf folder to insert the repository:

```xml
<servers>
     <server>
<id>Tedros-Box</id>
<username>tedros-box</username>
<password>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</password>
     </server>
</servers>
...
<profiles>
     <profile>
       <id>github</id>
       <repositories>
<repository>
<id>central</id>
<url>https://repo1.maven.org/maven2</url>
<releases>
<enabled>true</enabled>
<checksumPolicy>warn</checksumPolicy>
</releases>
<snapshots>
<enabled>false</enabled>
</snapshots>
</repository>
<repository>
          <id>my-repo2</id>
          <name>mvn repo</name>
          <url>https://mvnrepository.com/repo/</url>
        </repository>
        <repository>
          <id>Tedros-Box</id>
          <url>https://maven.pkg.github.com/tedros-box/package</url>
          <snapshots>
            <enabled>false</enabled>
          </snapshots>
         </repository>
       </repositories>
     </profile>
</profiles>

<activeProfiles>
     <activeProfile>github</activeProfile>
</activeProfiles>
```
# install archetypes

1. Create a maven project in your IDE and include the archetypes dependencies:

``` xml
<packaging>jar</packaging>
...
<dependencies>
     <dependency>
       <groupId>org.tedros.archetype</groupId>
       <artifactId>tedros-startup-template-archetype</artifactId>
       <version>8-2.2.0</version>
     </dependency>
     <dependency>
       <groupId>org.tedros.archetype</groupId>
       <artifactId>app-template-archetype</artifactId>
       <version>8-2.2.0</version>
     </dependency>
</dependencies>

<repositories>
     <repository>
       <id>tedros-box</id>
       <name>Tedros</name>
       <url>https://maven.pkg.github.com/tedros-box/package</url>
     </repository>
</repositories>
```
2. Modify or create the ```archetype-catalog.xml``` file located in the ```../.m2/repository``` folder or in the root of the ```.m2``` folder in some cases .

**Note.** The ```.m2``` folder is usually located inside the operating system user's folder ```c:/users/user_name``` on windows for example.

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<archetype-catalog xsi:schemaLocation="http://maven.apache.org/plugins/maven-archetype-plugin/archetype-catalog/1.0.0 http://maven.apache.org/xsd/archetype-catalog- 1.0.0.xsd"
     xmlns="http://maven.apache.org/plugins/maven-archetype-plugin/archetype-catalog/1.0.0"
     xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
   <archetypes>
     <archetype>
       <groupId>org.tedros.archetype</groupId>
       <artifactId>app-template-archetype</artifactId>
       <version>8-2.2.0</version>
       <description>Build a tedros application with all required projects</description>
     </archetype>
     <archetype>
       <groupId>org.tedros.archetype</groupId>
       <artifactId>tedros-startup-template-archetype</artifactId>
       <version>8-2.2.0</version>
       <description>Build the required startup projects to run Tedros</description>
     </archetype>
   </archetypes>
</archetype-catalog>
```
# Create application project

An application project contains all the projects needed to develop a new application.

## Running archetype

Open a command shell and inside your workspace folder do:

1. Run: `mvn archetype:generate -DarchetypeCatalog=local`

![cmd](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/cmd_arc.png)

2. Enter the number whose option is `org.tedros.archetype:app-template-archetype`, in this case the number **1**.

3. Initially inform the groupId, artifactId, version and package with any value, ```x``` for example and when the confirmation message appears, type ```n``` and press ``` Enter``` because in this first step not all the properties we need are displayed.

![enter image description here](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/app_build_project3.png)

4. Now definitely inform the properties according to your project. Below are the values used in our example project.
- groupId: ```com.myproject```
- artifactId: ```app-myproject```
- version: ```1.0.0```
- package: ``` ``` **(Just hit Enter)**
- a1_developer_name: ```Davis Dun```
- a2_developer_email: ```tedrosbox@gmail.com```
- a3_organization_name: ```Tedros```
- b1_db_schema: ```tedros_apps```
- b2_db_table: ```Project```
- b3_jpa_entity: ```Project```
- b4_entity_constant_name: ```PROJECT```
- b5_app_mnemonic: ```MYPRJ```
- b6_persistent_unit: ```tedros_core_pu``` **(Just hit Enter)**
- b7_datasource_name: ```tedrosDataSource``` **(Just hit Enter)**
- c1_app_name: ```My First Project```
- c2_module_name: ```Projects```
- c3_module_package_alias: ```prjcts```
- c4_view_name: ```Edit Project```
- c5_resource_key_alias: ```MyPrj```
- packageName: ``` ``` **(Just hit Enter)**

![enter image description here](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/app_build_project_4.png)

5. Confirm by typing ```y``` and press ```Enter```
6. A **BUILD SUCCESS** message should appear.

![enter image description here](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/app_build_project6.png)

7. Open Eclipse and import the created projects:

![enter image description here](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/app_imp_project0.png)

8. All projects, packages and the minimum of classes to start the development of an application are ready.

![enter image description here](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/app_imp_project1.png)

# Create project for startup

A startup project contains all the projects needed to create and initialize the database, application server and Tedros system.

## Running archetype

Open a command shell and inside your workspace folder do:

1. Run: `mvn archetype:generate -DarchetypeCatalog=local`

![cmd](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/cmd_arc.png)

2. Enter the number whose option is `org.tedros.archetype:tedros-startup-template-archetype`, in this case the number **2**.

![cmd](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/cmd_arc2.png)

3. Enter the **groupId**, **artifactId**, **version** and **package** for your project.

The startup project must be created in your workspace folder in case of **BUILD SUCCESS**.