
# Configurar repositório Maven

- Altere o arquivo ```settings.xml``` na pasta conf do maven para inserir o repositório:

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

1. Crie um projeto maven no seu IDE e inclua as dependências dos archetypes:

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
2. Altere ou crie o arquivo ```archetype-catalog.xml``` localizado na pasta ```../.m2/repository``` ou na raiz da pasta ```.m2``` em alguns casos.

**Obs.** A pasta ```.m2``` geralmente situasse dentro da pasta do usuário do sistema operacional ```c:/users/user_name``` no windows por exemplo.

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
# Criar projeto de aplicação

Um projeto de aplicação contem todos os projetos necessários para o desenvolvimento de uma nova aplicação.

## Executando archetype

Abra um command shell e dentro da pasta do seu workspace faça:

1. Execute: `mvn archetype:generate -DarchetypeCatalog=local`

![cmd](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/cmd_arc.png)

2. Digite o numero cuja a opção seja `org.tedros.archetype:app-template-archetype`, neste caso o numero **1**.

3. Inicialmente informe o groupId, artifactId, version e package com qualquer valor, ```x``` por exemplo e quando aparecer a mensagem de confirmação digite ```n``` e tecle``` Enter``` pois nesta primeira etapa não são apresentadas todas as propriedades que precisamos.

![enter image description here](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/app_build_project3.png)

4. Agora, definitivamente, informe as propriedades de acordo com o seu projeto. Segue abaixo os valores usados em nosso projeto de exemplo.
- groupId: ```com.myproject```
- artifactId: ```app-myproject```
- version: ```1.0.0```
- package: ``` ```  **(Apenas tecle Enter)**
- a1_developer_name: ```Davis Dun```
- a2_developer_email: ```tedrosbox@gmail.com```
- a3_organization_name: ```Tedros```
- b1_db_schema: ```tedros_apps```
- b2_db_table: ```Project```
- b3_jpa_entity: ```Project```
- b4_entity_constant_name: ```PROJECT```
- b5_app_mnemonic: ```MYPRJ```
- b6_persistent_unit: ```tedros_core_pu``` **(Apenas tecle Enter)**
- b7_datasource_name: ```tedrosDataSource``` **(Apenas tecle Enter)**
- c1_app_name: ```My First Project```
- c2_module_name: ```Projects```
- c3_module_package_alias: ```prjcts```
- c4_view_name: ```Edit Project```
- c5_resource_key_alias: ```MyPrj```
- packageName: ``` ``` **(Apenas tecle Enter)**

![enter image description here](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/app_build_project_4.png)

5. Confirme digitando```y```  e tecle ```Enter```
6. Uma mensagem de **BUILD SUCCESS** deverá aparecer.

![enter image description here](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/app_build_project6.png)

7. Abra o Eclipse e importe os projetos criados:

![enter image description here](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/app_imp_project0.png)

8. Todos os projetos, pacotes e o minimo de classes para iniciar  o desenvolvimento de uma aplicação estão prontos.

![enter image description here](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/app_imp_project1.png)

# Criar projeto para startup 

Um projeto de startup contem todos os projetos necessários para criar e inicializar o banco de dados, o servidor de aplicações e o sistema Tedros.

## Executando archetype

Abra um command shell e dentro da pasta do seu workspace faça:

1. Execute: `mvn archetype:generate -DarchetypeCatalog=local`

![cmd](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/cmd_arc.png)

2. Digite o numero cuja a opção seja `org.tedros.archetype:tedros-startup-template-archetype`, neste caso o numero **2**.

![cmd](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/cmd_arc2.png)

3. Informe o **groupId**, **artifactId**, **version** e **package** para o seu projeto.

O projeto de startup deverá ser criado na pasta do seu workspace em caso de **BUILD SUCCESS**. 
