# Prerequisites

- JRE 8.x
- [Innosetup-5.5.9](https://files.jrsoftware.org/is/5/innosetup-5.5.9.exe) or [Other Alternative](https://github.com/Tedros-Box/tedros-apps/blob/master/zips/innosetup-5.5.9.zip) installed.
- [Startup project created](https://github.com/Tedros-Box/tedros-apps/wiki/%5BEn%5D-1-%E2%80%90-Configure#create-project-for-startup)


# java packager

## Generating the executable file:

1. Open the pom.xml file of the **startup-tedros-box** project and change the declaration **mainClass** with the path of the Main.java class, in the case of our example we should change it to **com.myproject.Main**

``` xml
<artifactId>maven-assembly-plugin</artifactId>
  <configuration>
    <archive>
      <manifest>	
        <mainClass>com.myproject.Main</mainClass>
      </manifest>
    </archive>
```
2. Run the ***mvn clean package*** command on the project

3. Open the **javafxpackager.txt** file located in the **startup-tedros-box** project

In this file is the *javapackager* command, change the following properties:

- **BappVersion**, change with the desired version, in this example we will use 8.5
- **Bruntime**, change with the path to the installed JRE 8 folder.
- **srcfiles**, change with the name of the jar generated in the target folder, in our example the jar generated is **startup-tedros-box-1.0.0-jar-with-dependencies.jar**
- **appclass**, change with the Main.java class path of the project, in our example it is **com.myproject.Main**

javapackager -deploy -BsystemWide=true -BappVersion=8.5 -Bicon="tedrosico.ico" -BshortcutHint=true -BuserJvmOptions=-Xmx=512m -BuserJvmOptions=-Xms=512m -**Bruntime**="***C:\Program Files\Java\jre1.8.0_261***" -native exe -outdir packages -outfile TedrosBox -srcdir target -**srcfiles** ***startup-tedros-box-1.0.0-jar-with-dependencies.jar*** -**appclass** ***com.myproject.Main*** -name "TedrosBox" -title "TedrosBox" -vendor "Tedros"

4. Once changed, copy the command and open a command shell in the root folder of the project **startup-tedros-box\\** exactly where the file **javafxpackager.txt** is located, paste the command and execute.

5. After execution, the path where the executable file was generated will be informed, in this example it will be at: **..startup-tedros-box/packages/bundles/TedrosBox-8.5.exe**