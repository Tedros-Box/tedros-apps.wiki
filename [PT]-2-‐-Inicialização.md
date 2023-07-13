# Sobre

Em [Configuração](https://github.com/Tedros-Box/tedros-apps/wiki/%5BPT%5D-1-%E2%80%90-Configura%C3%A7%C3%A3o) foi explicado como configurar o maven, instalar e executar o archetype para criação do projeto de startup (inicialização).

Em nosso exemplo foi criado o projeto myproject e agora vamos iniciar o banco de dados o servidor de aplicações e o sistema Tedros Box.

# Importando o projeto na IDE.

- No eclipse: _File > Import_

![Import](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/startup_imp.png)

- Selecione os projetos gerados através do archetype, neste exemplo o myproject.

![Import](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/startup_imp2.png)

# Sobre os Projetos

![Projetos](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/startup_imp3.png)

* **myproject**, este é o parent project o agrupador com as propriedades globais.
* **server-application**, projeto maven configurado com o plugin [Cargo](https://codehaus-cargo.github.io/cargo/Home.html) para download, deploy, inicialização e parada do servidor de aplicações.
* **startup-database**, projeto com o banco de dados [H2 Java Sql Database](https://www.h2database.com/html/main.html) e os artefatos necessarios para configurar a base de dados.
* **startup-tedros-box**, projeto com a classe principal de inicialização do sistema Tedros-Box.

# Banco de dados

Por default utilizamos o banco de dados H2 por diversas características porem a principal foi o bom resultado deste database quando usado com o EcipseLink, Fonte: [JPA Performace Benchmark](https://www.jpab.org/H2.html)

## Configurando o banco de dados
- No projeto **startup-database** execute a classe `TedrosData.java` responsável em criar a estrutura de diretório onde sera gerado os arquivos do banco de dados. Por default o servidor de aplicações esta configurado para iniciar o banco de dados neste diretório.

![TedrosData](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/startup_db1.png)

![Resultado](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/startup_db2.png)

## Iniciando o banco de dados

* Abra um command shell na pasta `../startup-database/db/h2-199/bin`, no eclipse pode ser feito clicando com o botão direito do mouse sobre a pasta selecione: _Show in Local Terminal > Terminal_

![TedrosData](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/startup_db3.png)

* No terminal ou no command shell execute o arquivo h2.bat

![TedrosData](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/startup_db5.png)

* Sera aberto no browser a pagina para autenticação no console do banco de dados.
**Obs.** Os dados de conexão a base se encontra no arquivo `../server-aplication/files/tomee.xml`

![Console](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/startup_db6.png)

## Encerrando o banco de dados

* No terminal execute as teclas `Ctrl + C` digite `y` e pressione `Enter`.

# Servidor de aplicações

O servidor de aplicações escolhido para o projeto foi o [Apache TomEE](https://tomee.apache.org/tomee-7.1/docs/) versão 7.1.3

## Configuração

No projeto **server-application** encontra-se a pasta `../server-application/files` com os principais  arquivos de configuração. 

**Obs.** _**Para este exemplo não sera preciso altera-los mas há nível de informação:**_

* **Data Source**, arquivo `../server-application/files/tomee.xml`:
```xml
 <Resource id="tedrosDataSource" type="DataSource">
  JdbcDriver org.h2.Driver
  JdbcUrl jdbc:h2:tcp://localhost/~/.tedrosData/h2/db;INIT=runscript from '~/.tedrosData/init.sql';
  UserName tdrs
  Password xpto
  JtaManaged true
  PoolPreparedStatements true
  DefaultAutoCommit true
</Resource>
```
* **Deploy** a configuração dos artefatos EAR a serem executados encontra-se no arquivo `../server-application/pom.xml`, segue abaixo exemplo: 
1. Adicione a dependencia do artefato ear do seu projeto:
```xml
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
2. No plugin `cargo-maven-plugin` adicione a dependência acima para deploy:
```xml
<deployables>
    ...
    <deployable>
      <groupId>com.myapp</groupId>
      <artifactId>app-myapp-ejb-ear</artifactId>
      <type>ear</type>
    </deployable>
</deployables>
		     
```

## Inicializar (Run)

Clique com o botão direito sobre o projeto **server-application** e selecione _Run as > Maven build_, no campo _Goals_ digite **cargo:run**.

![cargo:run](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/server_run.png)

O plugin cargo ira fazer o download do apache-tomee-7.1.3-webprofile.zip para depois montar e rodar o mesmo na pasta target do projeto. 
No console devera aparecer o seguinte resultado:

![Server started](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/server_run_console.png)

## Parar (Stop)

A forma recomendada de parar o servidor é através do plugin ao invés do `Ctrl + C`
Clique com o botão direito sobre o projeto **server-application** e selecione _Run as > Maven build_, no campo _Goals_ digite **cargo:stop**.

![cargo:run](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/server_stop.png)

O plugin irá enviar um comando ao servidor mesmo que este não esteja mais visível no console.
No console devera aparecer o seguinte resultado:

![stop](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/server_stop_console.png)

E no console do servidor: 

![stop](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/server_stop_console2.png)

**Obs.** Clique no botão `Terminate` (Em vermelho) para liberar o console e memoria.

# Sistema Tedros-Box

## Iniciar

No projeto **startup-tedros-box** execute a classe Main.java

![Classe Main](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/tedros_box_main.png)

O sistema Tedros-Box sera aberto com um formulário para cadastro do usuário Master, o sistema solicita a criação deste quando não existem usuários cadastrados.

![Classe Main](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/tedros_box_first_access.png)
