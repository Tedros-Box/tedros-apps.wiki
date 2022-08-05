# Configuração
v.8-3.1.2 Beta

**Pre-requisitos:**
- Java 1.8 
- Maven 3+

**Configurando o Maven:**

1. Alterar o arquivo settings.xml na pasta conf do maven para inserir o repositório:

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
**Configurar archetypes:**

2. Criar um projeto maven no seu IDE e incluir as dependencias dos archetypes:

```xml
<packaging>jar</packaging>
...
<dependencies>
    <dependency>
      <groupId>com.tedros.archetype</groupId>
      <artifactId>tedros-startup-template-archetype</artifactId>
      <version>8-0.0.0</version>
    </dependency>
    <dependency>
      <groupId>com.tedros.archetype</groupId>
      <artifactId>app-template-archetype</artifactId>
      <version>8-1.0.0</version>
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
3. Alterar ou criar o arquivo `archetype-catalog.xml` localizado na pasta `../.m2/repository` ou na raiz da pasta `.m2` em alguns casos.

**Obs.** A pasta `.m2` geralmente situasse dentro da pasta do usuario do sistema operacional `c:/users/user_name` no windows por exemplo.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<archetype-catalog xsi:schemaLocation="http://maven.apache.org/plugins/maven-archetype-plugin/archetype-catalog/1.0.0 http://maven.apache.org/xsd/archetype-catalog-1.0.0.xsd"
    xmlns="http://maven.apache.org/plugins/maven-archetype-plugin/archetype-catalog/1.0.0"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <archetypes>
    <archetype>
      <groupId>com.tedros.archetype</groupId>
      <artifactId>app-template-archetype</artifactId>
      <version>8-1.0.0</version>
      <description>Build a Tedros Box application</description>
    </archetype>
    <archetype>
      <groupId>com.tedros.archetype</groupId>
      <artifactId>tedros-startup-template-archetype</artifactId>
      <version>8-0.0.0</version>
      <description>Build the required startup projects to run the Tedros Box</description>
    </archetype>
  </archetypes>
</archetype-catalog>
```
4. Abrir um command shell e dentro da pasta do seu workspace digitar:

- `mvn archetype:generate -DarchetypeCatalog=local`

![cmd](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/cmd_arc.png)

- Digite o numero cuja a opção seja `com.tedros.archetype:tedros-startup-template-archetype`, neste caso o numero 2.

![cmd](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/cmd_arc2.png)

- Informe o groupId, artifactId, version e package para o seu projeto.

O projeto de startup devera ser criado na pasta do seu workspace em caso de Build Success. 




