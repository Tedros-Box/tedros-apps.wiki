# Configurar repositório Maven

## Alterar o arquivo settings.xml na pasta conf do maven para inserir o repositório:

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
# Instalar archetypes

## Criar um projeto maven no seu IDE e incluir as dependências dos archetypes:

```xml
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
## Alterar ou criar o arquivo `archetype-catalog.xml` localizado na pasta `../.m2/repository` ou na raiz da pasta `.m2` em alguns casos.

**Obs.** A pasta `.m2` geralmente situasse dentro da pasta do usuário do sistema operacional `c:/users/user_name` no windows por exemplo.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<archetype-catalog xsi:schemaLocation="http://maven.apache.org/plugins/maven-archetype-plugin/archetype-catalog/1.0.0 http://maven.apache.org/xsd/archetype-catalog-1.0.0.xsd"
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
# Criar projeto para startup 

## Abrir um command shell e dentro da pasta do seu workspace e digitar:

- `mvn archetype:generate -DarchetypeCatalog=local`

![cmd](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/cmd_arc.png)

- Digite o numero cuja a opção seja `org.tedros.archetype:tedros-startup-template-archetype`, neste caso o numero 2.

![cmd](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/cmd_arc2.png)

- Informe o groupId, artifactId, version e package para o seu projeto.

O projeto de startup deverá ser criado na pasta do seu workspace em caso de Build Success. 




