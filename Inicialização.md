# Sobre

Em [Configuração](https://github.com/Tedros-Box/tedros-apps/wiki/Configura%C3%A7%C3%A3o) foi explicado como configurar o maven, instalar e executar o archetype para criação do projeto de startup (inicialização).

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




## Inicializar (Run)


