# Configure Maven repository

## Change the settings.xml file in the maven conf folder to insert the repository:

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

## Create a maven project in your IDE and include the archetypes dependencies:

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
## Change or create the `archetype-catalog.xml` file located in the `../.m2/repository` folder or in the root of the `.m2` folder in some cases.

**Note.** The `.m2` folder is usually located inside the `c:/users/user_name` operating system user folder on windows for example.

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
# Create project for startup

## Open a command shell and inside your workspace folder and type:

- `mvn archetype:generate -DarchetypeCatalog=local`

![cmd](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/cmd_arc.png)

- Enter the number whose option is `org.tedros.archetype:tedros-startup-template-archetype`, in this case the number 2.

![cmd](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/cmd_arc2.png)

- Enter the groupId, artifactId, version and package for your project.

The startup project must be created in your workspace folder in case of Build Success.